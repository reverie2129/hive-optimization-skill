---
title: 开启 CBO 并收集统计信息
impact: HIGH
impactDescription: "基于代价的优化能选对 JOIN 顺序与算法，避免人工调优"
tags: [query, CBO, statistics, analyze]
---

## 开启 CBO 并收集统计信息

**影响：HIGH**

Hive 的 CBO（基于代价的优化器，基于 Apache Calcite）依赖表与列的统计信息来决定 JOIN 顺序、JOIN 算法、是否自动转 Map Join 等。没有统计信息时，优化器只能凭规则猜测，常选出糟糕的执行计划（如把大表当小表广播、JOIN 顺序错误）。应开启 CBO 并定期 `ANALYZE` 收集统计信息。

**错误示例（无统计、CBO 关闭）：**

```sql
-- 优化器不知道表大小，可能选错 JOIN 顺序和算法
SELECT ... FROM fact f JOIN dim1 d1 ON ... JOIN dim2 d2 ON ...;
```

**正确示例（开启 CBO + 收集统计）：**

```sql
-- 开启 CBO 及相关统计读取
SET hive.cbo.enable=true;
SET hive.compute.query.using.stats=true;
SET hive.stats.fetch.column.stats=true;
SET hive.stats.fetch.partition.stats=true;

-- 收集表/分区级统计
ANALYZE TABLE orders PARTITION(dt) COMPUTE STATISTICS;

-- 收集列级统计（CBO 估算选择率需要）
ANALYZE TABLE orders PARTITION(dt='2026-01-01')
COMPUTE STATISTICS FOR COLUMNS user_id, amount;

-- 之后的多表 JOIN 由 CBO 自动选择最优顺序与算法
SELECT ... FROM fact f JOIN dim1 d1 ON ... JOIN dim2 d2 ON ...;
```

**让写入自动收集统计：**

```sql
-- 写入时自动收集基础统计，省去手动 ANALYZE
SET hive.stats.autogather=true;          -- 默认 true，收集行数/大小
SET hive.stats.column.autogather=true;   -- 自动收集列统计
```

**校验统计是否存在：**

```sql
DESCRIBE FORMATTED orders PARTITION(dt='2026-01-01');
-- 查看 numRows / rawDataSize 是否为真实值而非 -1
```

参考：[Statistics in Hive](https://cwiki.apache.org/confluence/display/Hive/StatsDev)
