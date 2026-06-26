---
title: 处理 GROUP BY 数据倾斜
impact: HIGH
impactDescription: "倾斜的分组键集中到单 Reducer；开启负载均衡两阶段聚合可消除长尾"
tags: [skew, group-by, map-aggr, two-stage]
---

## 处理 GROUP BY 数据倾斜

**影响：HIGH**

GROUP BY 在 Reduce 端按分组键聚合，相同 key 进同一 Reducer。当某些分组键的数据量远超其他（如按 city 分组而某超大城市占大头），对应 Reducer 长尾。两个手段：(1) 开启 **Map 端聚合**（`hive.map.aggr`）在 Map 阶段先做局部预聚合，减少进入 Reduce 的数据量；(2) 开启 **倾斜负载均衡**（`hive.groupby.skewindata`），Hive 自动生成两个 MR 阶段——第一阶段随机打散预聚合、第二阶段最终聚合。

**错误示例（倾斜分组键拖垮 Reducer）：**

```sql
-- 若某些 city 数据量极大，对应 reducer 长尾
SELECT city, count(*), sum(amount)
FROM orders WHERE dt='2026-01-01'
GROUP BY city;
```

**正确示例（Map 端聚合 + 倾斜负载均衡）：**

```sql
-- 1) Map 端预聚合，减少 shuffle 数据
SET hive.map.aggr=true;
SET hive.groupby.mapaggr.checkinterval=100000;
SET hive.map.aggr.hash.min.reduction=0.5;

-- 2) 倾斜负载均衡：自动拆成两个 MR 阶段，第一阶段随机分发打散热点
SET hive.groupby.skewindata=true;

SELECT city, count(*), sum(amount)
FROM orders WHERE dt='2026-01-01'
GROUP BY city;
```

**两种手段对比：**

| 手段 | 机制 | 适用 |
|------|------|------|
| `hive.map.aggr` | Map 端 hash 预聚合 | 几乎所有 GROUP BY，应默认开启 |
| `hive.groupby.skewindata` | 两阶段 MR，第一阶段随机打散 | 确实存在严重倾斜时（会多一个 MR 阶段，无倾斜时反而变慢） |

**注意：** `hive.groupby.skewindata=true` 会强制增加一个 MR 阶段，仅在确认倾斜时开启；无倾斜场景保持关闭。另外，开启该参数时**不支持在同一查询中对多个不同列做 distinct**（会报错 "DISTINCT on different columns not supported with skew in data"），此类场景需先按 `query-count-distinct` 改写。

参考：[Configuration Properties - hive.groupby.skewindata](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
