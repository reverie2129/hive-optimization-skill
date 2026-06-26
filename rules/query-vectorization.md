---
title: 开启矢量化执行
impact: HIGH
impactDescription: "按 1024 行批量处理，CPU 效率提升 3-5 倍"
tags: [query, vectorization, ORC, performance]
---

## 开启矢量化执行

**影响：HIGH**

默认情况下 Hive 逐行处理数据，函数调用与类型解析开销大。矢量化执行（Vectorization）一次处理一批 1024 行的列向量，大幅减少虚函数调用、提升 CPU 缓存利用率，对扫描、过滤、聚合、JOIN 都有效。要求表为 ORC（Parquet 部分支持）格式。这是低成本高收益的开关，应默认开启。

**错误示例（逐行处理）：**

```sql
-- 未开启矢量化，大规模聚合逐行计算，CPU 成为瓶颈
SELECT event_type, count(*), sum(amount)
FROM events WHERE dt='2026-01-01'
GROUP BY event_type;
```

**正确示例（开启矢量化）：**

```sql
SET hive.vectorized.execution.enabled=true;
SET hive.vectorized.execution.reduce.enabled=true;       -- Reduce 端也矢量化
SET hive.vectorized.execution.reduce.groupby.enabled=true;

SELECT event_type, count(*), sum(amount)
FROM events WHERE dt='2026-01-01'
GROUP BY event_type;
```

**前提与校验：**

| 前提 | 说明 |
|------|------|
| 存储格式 | 表需为 ORC（Parquet 支持有限） |
| 数据类型 | 部分复杂类型/UDF 不支持矢量化，会自动回退逐行 |
| 校验 | `EXPLAIN VECTORIZATION` 查看哪些算子被矢量化 |

```sql
-- 查看矢量化覆盖情况
EXPLAIN VECTORIZATION
SELECT event_type, count(*) FROM events WHERE dt='2026-01-01' GROUP BY event_type;
```

参考：[Vectorized Query Execution](https://cwiki.apache.org/confluence/display/Hive/Vectorized+Query+Execution)
