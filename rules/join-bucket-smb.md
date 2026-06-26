---
title: 大表 JOIN 大表用 Bucket Map Join / SMB Join
impact: HIGH
impactDescription: "分桶表上按桶关联，避免大表全量 Shuffle，内存占用可控"
tags: [join, bucket-map-join, SMB, sort-merge-bucket]
---

## 大表 JOIN 大表用 Bucket Map Join / SMB Join

**影响：HIGH**

当两张表都很大、无法用 Map Join 广播时，普通 JOIN 的 Reduce 端全量 Shuffle 成本极高。若两表按相同 JOIN 列、相同（或成倍）桶数分桶，可启用：

- **Bucket Map Join**：只把小表对应桶加载到内存，按桶逐一关联，内存占用从"整张表"降到"单个桶"。
- **SMB（Sort-Merge-Bucket）Join**：两表桶内还按 JOIN 列排序，则可做归并关联，无需把任何桶整体放内存，是大表 JOIN 大表的最优解。

**前提：** 见 `storage-bucketing` 规则，建表时即需 `CLUSTERED BY ... SORTED BY ... INTO N BUCKETS`。

**错误示例（两大表 Common Join）：**

```sql
-- 两张数十亿行的表直接 JOIN，reduce 端 shuffle 全量数据，慢且易 OOM
SELECT a.user_id, a.amount, b.score
FROM big_orders a JOIN big_scores b ON a.user_id = b.user_id;
```

**正确示例（SMB Join）：**

```sql
-- 前提：两表均 CLUSTERED BY(user_id) SORTED BY(user_id) INTO 256 BUCKETS

SET hive.optimize.bucketmapjoin=true;
SET hive.optimize.bucketmapjoin.sortedmerge=true;
SET hive.auto.convert.sortmerge.join=true;
SET hive.auto.convert.sortmerge.join.noconditionaltask=true;
SET hive.input.format=org.apache.hadoop.hive.ql.io.BucketizedHiveInputFormat;

SELECT a.user_id, a.amount, b.score
FROM big_orders a JOIN big_scores b ON a.user_id = b.user_id;
```

**三种 JOIN 对比：**

| JOIN 类型 | 前提 | 内存 | Reduce | 适用 |
|-----------|------|------|--------|------|
| Map Join | 一张表很小 | 小表全量入内存 | 无 | 大表 JOIN 小表 |
| Bucket Map Join | 两表同列分桶 | 单个桶入内存 | 无 | 中-大表，桶数对齐 |
| SMB Join | 同列分桶且桶内有序 | 极低（归并） | 无 | 大表 JOIN 大表（最优） |
| Common Join | 无 | 高 | 有（全量 Shuffle） | 兜底，应尽量避免 |

参考：[LanguageManual JoinOptimization](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+JoinOptimization)
