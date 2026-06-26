---
title: 小表 JOIN 用 Map Join 消除 Reduce Shuffle
impact: CRITICAL
impactDescription: "小表广播到 Map 端内存，跳过 Reduce 阶段，JOIN 提速数倍"
tags: [join, map-join, mapjoin, broadcast]
---

## 小表 JOIN 用 Map Join 消除 Reduce Shuffle

**影响：CRITICAL**

普通 JOIN（Common Join）在 Reduce 端完成，需要把两张表按 JOIN key Shuffle 全量数据，开销巨大。当其中一张表足够小（能放进内存）时，Map Join 把小表加载到每个 Mapper 的内存哈希表中，在 Map 端直接完成关联，**完全跳过 Reduce 阶段和 Shuffle**。这是最重要的 JOIN 优化。Hive 可根据统计信息自动转换。

**错误示例（小表也走 Common Join）：**

```sql
-- 未开启自动 Map Join，大事实表与小维表都走 reduce 端 shuffle
SET hive.auto.convert.join=false;
SELECT f.order_id, d.name
FROM fact_orders f JOIN dim_user d ON f.user_id = d.user_id;
```

**正确示例（自动 Map Join）：**

```sql
-- 开启自动转换：小于阈值的表自动广播为 Map Join
SET hive.auto.convert.join=true;
SET hive.auto.convert.join.noconditionaltask=true;
-- 小表合计大小阈值（默认约 10MB，可按集群内存调大）
SET hive.auto.convert.join.noconditionaltask.size=209715200;  -- 200MB

SELECT f.order_id, d.name
FROM fact_orders f JOIN dim_user d ON f.user_id = d.user_id;
-- 优化器自动把 dim_user 作为小表广播
```

**要点：**

| 要点 | 说明 |
|------|------|
| 自动判定 | 依赖统计信息，务必先 ANALYZE 收集表大小 |
| 阈值调优 | `noconditionaltask.size` 按 Mapper 可用内存设置，过大会 OOM |
| 大表位置 | 大表应为 JOIN 的驱动表，小表被广播 |
| 多表 JOIN | 多个小表可同时广播；只要小表合计 < 阈值 |
| LEFT/RIGHT | 仅能广播 JOIN 的非保留侧（如 LEFT JOIN 只能广播右表） |

**手动提示（旧版本或需强制时）：**

```sql
SELECT /*+ MAPJOIN(d) */ f.order_id, d.name
FROM fact_orders f JOIN dim_user d ON f.user_id = d.user_id;
```

参考：[LanguageManual JoinOptimization](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+JoinOptimization)
