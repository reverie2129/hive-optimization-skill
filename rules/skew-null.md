---
title: 处理 NULL/默认值导致的 JOIN 倾斜
impact: MEDIUM
impactDescription: "海量 NULL 关联键全部进同一 Reducer；过滤或打散可消除长尾"
tags: [skew, null, join, salting]
---

## 处理 NULL/默认值导致的 JOIN 倾斜

**影响：MEDIUM**

JOIN 时关联键存在大量 NULL（或 0、-1、'' 等默认占位值）是最隐蔽的倾斜来源：所有 NULL 会被哈希到同一个 Reducer，即使每个真实 key 分布均匀，NULL 也会把单个 Reducer 撑爆。由于 NULL 在 JOIN 中本就无法匹配，可以提前过滤掉，或把 NULL 替换为随机值打散。

**错误示例（大量 NULL 关联键涌入单 Reducer）：**

```sql
-- log 表中 user_id 大量为 NULL（未登录），全部进同一 reducer
SELECT a.*, b.name
FROM logs a LEFT JOIN users b ON a.user_id = b.user_id;
```

**正确示例 1（INNER JOIN 场景：提前过滤 NULL）：**

```sql
-- NULL 本就无法匹配，直接过滤掉再 JOIN
SELECT a.*, b.name
FROM (SELECT * FROM logs WHERE user_id IS NOT NULL) a
JOIN users b ON a.user_id = b.user_id;
```

**正确示例 2（需保留 NULL 行的 LEFT JOIN：给 NULL 加随机盐）：**

```sql
-- 把 NULL 替换为不会命中的随机负值，打散到不同 reducer
SELECT a.col1, a.col2, b.name
FROM logs a
LEFT JOIN users b
  ON CASE WHEN a.user_id IS NULL
          THEN concat('null_', cast(rand()*1000 AS INT))
          ELSE cast(a.user_id AS STRING)
     END = cast(b.user_id AS STRING);
-- NULL 行被随机散列，匹配不到 users 仍返回（保留 LEFT 语义），但不再集中
```

**排查 NULL 倾斜：**

```sql
SELECT
    sum(if(user_id IS NULL,1,0)) AS null_cnt,
    count(*) AS total
FROM logs WHERE dt='2026-01-01';
-- null_cnt 占比高即为潜在倾斜源
```

参考：[Skewed Join Optimization](https://cwiki.apache.org/confluence/display/Hive/Skewed+Join+Optimization)
