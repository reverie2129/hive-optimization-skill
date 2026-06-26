---
title: 合理安排 JOIN 顺序，先过滤后关联、大表放最后
impact: MEDIUM
impactDescription: "正确的 JOIN 顺序与提前过滤减少中间结果，降低 Shuffle 量"
tags: [join, join-order, filter, intermediate]
---

## 合理安排 JOIN 顺序，先过滤后关联、大表放最后

**影响：MEDIUM**

多表 JOIN 时，中间结果的大小由 JOIN 顺序决定。两条经验法则：(1) **尽早过滤**——在进入 JOIN 之前用 WHERE/子查询把每张表裁到最小；(2) **大表放最后**——Hive 在 Common Join 中默认会缓存 JOIN 左侧的表、流式读取最后一张表，因此把最大的表放在 JOIN 序列最后，可减少内存中缓存的数据量。开启 CBO 后优化器会自动选择 JOIN 顺序（见 `query-cbo-stats`），但显式过滤仍然必要。

**错误示例（先关联后过滤、大表在前）：**

```sql
-- 先 JOIN 全量再过滤，中间结果巨大
SELECT f.order_id, u.name, p.title
FROM fact_orders f                 -- 最大的表放在最前
JOIN dim_user u ON f.user_id = u.user_id
JOIN dim_product p ON f.product_id = p.product_id
WHERE f.dt = '2026-01-01' AND u.country = 'CN';
```

**正确示例（先过滤、大表放最后）：**

```sql
-- 各表先裁剪，再关联；事实表放最后流式处理
SELECT f.order_id, u.name, p.title
FROM (SELECT user_id, name FROM dim_user WHERE country='CN') u
JOIN (SELECT product_id, title FROM dim_product) p
JOIN (SELECT order_id, user_id, product_id FROM fact_orders WHERE dt='2026-01-01') f
  ON f.user_id = u.user_id AND f.product_id = p.product_id;
```

**要点：**

| 要点 | 说明 |
|------|------|
| 提前过滤 | 分区过滤、列裁剪在子查询里先做 |
| 大表最后 | Common Join 缓存前面的表、流式最后一张 |
| 启用 CBO | 让优化器基于统计自动重排 JOIN（`hive.cbo.enable=true`） |
| STREAMTABLE 提示 | `/*+ STREAMTABLE(f) */` 显式指定流式表 |
| 相同 key 连续 JOIN | 同一 JOIN key 的多表 JOIN 会合并成一个 MR 作业 |

参考：[LanguageManual Joins](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Joins)
