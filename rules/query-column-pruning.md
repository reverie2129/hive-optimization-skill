---
title: 只取需要的列，避免 SELECT *
impact: HIGH
impactDescription: "列式存储下只读必要列，I/O 可减少数倍"
tags: [query, column-pruning, ORC, projection]
---

## 只取需要的列，避免 SELECT *

**影响：HIGH**

在 ORC/Parquet 列式存储上，只读取查询引用的列。`SELECT *` 会读取所有列，放弃列式存储的最大优势，使 Mapper 读入数据量成倍增加，并增大 Shuffle 体积。列裁剪（Column Pruning，由内置的 ColumnPruner 优化器完成）始终自动生效、无需配置开关（旧参数 `hive.optimize.cp` 已在 Hive 0.13.0 移除），但前提是 SQL 只引用必要列——`SELECT *` 会让裁剪无从发挥。

**错误示例（读全部列）：**

```sql
-- 读取所有列，包括巨大的 payload 字段
SELECT * FROM events WHERE dt = '2026-01-01' AND event_type = 'click';

-- 子查询里 SELECT * 再到外层只用两列
SELECT user_id, ts FROM (SELECT * FROM events WHERE dt='2026-01-01') t;
```

**正确示例（只取必要列）：**

```sql
-- 明确列出需要的列
SELECT user_id, ts
FROM events
WHERE dt = '2026-01-01' AND event_type = 'click';

-- 子查询同样只投影需要的列
SELECT user_id, ts
FROM (SELECT user_id, ts FROM events WHERE dt='2026-01-01') t;
```

**校验只读了必要列：**

```sql
-- EXPLAIN 查看 TableScan 的 Output（应只含引用列，而非全部列）
EXPLAIN
SELECT user_id, ts FROM events WHERE dt = '2026-01-01';
```

参考：[LanguageManual - Column Pruning](https://cwiki.apache.org/confluence/display/Hive/LanguageManual)
