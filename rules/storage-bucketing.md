---
title: 对 JOIN/聚合键分桶以支撑 Map 端 JOIN 与采样
impact: HIGH
impactDescription: "分桶表可启用 Bucket Map Join / SMB Join，消除 Reduce 端 Shuffle"
tags: [storage, bucketing, CLUSTERED BY, SMB]
---

## 对 JOIN/聚合键分桶以支撑 Map 端 JOIN 与采样

**影响：HIGH**

分桶（CLUSTERED BY）按列的哈希值把分区内数据进一步拆成固定数量的文件（bucket）。相同 key 落入相同编号的 bucket。这带来三个收益：(1) 两张按相同列、相同桶数分桶的表可做 **Bucket Map Join / SMB（Sort-Merge-Bucket）Join**，无需 Reduce 端全量 Shuffle；(2) 高效的 TABLESAMPLE 采样；(3) 分桶 + 排序后聚合更高效。与分区互补：分区用于裁剪，分桶用于把数据均匀打散并对齐 JOIN 键。

**错误示例（大表 JOIN 但未分桶）：**

```sql
-- 两张大表 JOIN，只能走 Common Join，在 Reduce 端 Shuffle 全量数据
CREATE TABLE orders (order_id BIGINT, user_id BIGINT, amount DECIMAL(10,2))
STORED AS ORC;

CREATE TABLE users (user_id BIGINT, name STRING)
STORED AS ORC;
```

**正确示例（按 JOIN 键分桶并排序）：**

```sql
-- 两表按相同列、相同桶数分桶，并按 JOIN 键排序
CREATE TABLE orders (order_id BIGINT, user_id BIGINT, amount DECIMAL(10,2))
CLUSTERED BY (user_id) SORTED BY (user_id) INTO 256 BUCKETS
STORED AS ORC;

CREATE TABLE users (user_id BIGINT, name STRING)
CLUSTERED BY (user_id) SORTED BY (user_id) INTO 256 BUCKETS
STORED AS ORC;

-- 启用 SMB Join，Map 端按桶归并，无 Reduce Shuffle
SET hive.optimize.bucketmapjoin=true;
SET hive.optimize.bucketmapjoin.sortedmerge=true;
SET hive.auto.convert.sortmerge.join=true;

SELECT o.order_id, u.name
FROM orders o JOIN users u ON o.user_id = u.user_id;
```

**分桶要点：**

| 要点 | 说明 |
|------|------|
| 桶数对齐 | Bucket Map Join 要求两表桶数相同或成整数倍 |
| 写入需开关 | 旧版本需 `SET hive.enforce.bucketing=true`（2.x 后默认处理） |
| 桶数选择 | 使单桶数据量适中（如几百 MB），通常 2 的幂次 |
| SORTED BY | SMB Join 额外要求按 JOIN 键排序 |

参考：[LanguageManual DDL - Bucketed Tables](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL+BucketedTables)
