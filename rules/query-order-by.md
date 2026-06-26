---
title: 慎用 ORDER BY，按需选择 SORT BY / DISTRIBUTE BY / CLUSTER BY
impact: MEDIUM
impactDescription: "ORDER BY 强制单 Reducer 全局排序；多数场景应用局部排序替代"
tags: [query, order-by, sort-by, reducer]
---

## 慎用 ORDER BY，按需选择 SORT BY / DISTRIBUTE BY / CLUSTER BY

**影响：MEDIUM**

`ORDER BY` 做全局排序，Hive 会强制使用**单个 Reducer** 处理所有数据，大数据量下是致命瓶颈。多数场景并不需要严格全局有序：

- **SORT BY**：每个 Reducer 内部有序，可多 Reducer 并行（局部有序）。
- **DISTRIBUTE BY**：控制行按某列分发到哪个 Reducer（不排序），常用于保证同 key 进同一文件。
- **CLUSTER BY** = DISTRIBUTE BY + SORT BY（同一列）。

只有最终结果确需全局有序且数据量小（如已聚合的 Top 维度）时才用 ORDER BY，并务必带 LIMIT。

**错误示例（全量数据全局排序）：**

```sql
-- 全表数据汇聚到单 reducer 排序，极慢甚至 OOM
SELECT user_id, amount FROM orders WHERE dt='2026-01-01'
ORDER BY amount DESC;
```

**正确示例（按需选择）：**

```sql
-- 1) 只要每个 reducer 内有序：用 SORT BY，多 reducer 并行
SELECT user_id, amount FROM orders WHERE dt='2026-01-01'
SORT BY amount DESC;

-- 2) 同一 user_id 的数据进同一 reducer 并在其中排序：CLUSTER BY
SELECT user_id, ts FROM events WHERE dt='2026-01-01'
DISTRIBUTE BY user_id SORT BY user_id, ts;

-- 3) 确需全局 Top N：先局部裁剪，再小数据量全局排序
SELECT user_id, amount FROM (
    SELECT user_id, amount FROM orders WHERE dt='2026-01-01'
    SORT BY amount DESC LIMIT 100
) t
ORDER BY amount DESC LIMIT 100;
```

**对照表：**

| 语法 | 排序范围 | Reducer 数 | 典型用途 |
|------|----------|-----------|----------|
| ORDER BY | 全局有序 | 1（瓶颈） | 小结果集最终排序，必带 LIMIT |
| SORT BY | 每 Reducer 内有序 | 多 | 局部有序即可的导出 |
| DISTRIBUTE BY | 不排序，仅分发 | 多 | 控制同 key 落同一 reducer/文件 |
| CLUSTER BY | 分发 + 内部有序 | 多 | 同列的 distribute+sort |

参考：[LanguageManual SortBy](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+SortBy)
