---
title: 优化 COUNT(DISTINCT) 避免单 Reducer 瓶颈
impact: MEDIUM
impactDescription: "改写后可并行，避免全量数据汇聚到单个 Reducer"
tags: [query, count-distinct, reducer, skew]
---

## 优化 COUNT(DISTINCT) 避免单 Reducer 瓶颈

**影响：MEDIUM**

`COUNT(DISTINCT col)` 需要全局去重，Hive 会把所有数据汇聚到**单个 Reducer** 完成去重计数，数据量大时该 Reducer 成为严重瓶颈，整个作业卡在它身上。可通过"先按 distinct 列分组去重、再外层聚合"的两阶段写法，把去重打散到多个 Reducer 并行执行。

**错误示例（单 Reducer 全局去重）：**

```sql
-- 全部数据进单个 reducer 做 distinct，海量数据时极慢
SELECT count(DISTINCT user_id) FROM events WHERE dt='2026-01-01';

-- 同时多个 count(distinct) 更糟
SELECT count(DISTINCT user_id), count(DISTINCT session_id)
FROM events WHERE dt='2026-01-01';
```

**正确示例（两阶段聚合并行去重）：**

```sql
-- 先用 GROUP BY 把去重分散到多个 reducer，再外层求和
SELECT count(1) AS uv
FROM (
    SELECT user_id
    FROM events
    WHERE dt='2026-01-01'
    GROUP BY user_id
) t;
```

**多个 distinct 拆分后再合并：**

```sql
SELECT
    sum(if(typ='u',1,0)) AS uv,
    sum(if(typ='s',1,0)) AS sessions
FROM (
    SELECT 'u' AS typ, user_id AS k FROM events WHERE dt='2026-01-01' GROUP BY user_id
    UNION ALL
    SELECT 's' AS typ, session_id AS k FROM events WHERE dt='2026-01-01' GROUP BY session_id
) t;
```

**关于自动改写参数（注意 MR 引擎下基本不生效）：**

```sql
-- 这两个参数可让优化器自动把 (count) distinct 改写为多阶段：
SET hive.optimize.countdistinct=true;     -- Hive 3.0+，针对 count distinct
SET hive.optimize.distinct.rewrite=true;  -- Hive 1.2+，针对一般 distinct 聚合
```

**重要：** 上述两个自动改写按源码逻辑**仅在 Tez 执行引擎下由 CBO 触发，在 MapReduce 引擎下不会自动启用**（MR 上多一个 MR 阶段未必划算，Hive 未对 MR 启用）。因此在 Hive on MR 场景，**不要依赖这两个参数，应坚持上面的手动两阶段改写**。若可接受误差（如 UV 估算），也可考虑近似去重以进一步提速。

参考：[LanguageManual - GroupBy](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+GroupBy)
