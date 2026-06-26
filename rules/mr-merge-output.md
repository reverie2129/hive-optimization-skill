---
title: 合并作业输出文件
impact: HIGH
impactDescription: "作业结束自动合并小文件，避免污染下游与 NameNode"
tags: [mr, merge, output, small-files]
---

## 合并作业输出文件

**影响：HIGH**

作业的输出文件数等于最后阶段的 task 数（Map-only 作业为 Mapper 数，Map-Reduce 作业为 Reducer 数）。Reducer 多或动态分区写入时，会在每个分区下产出大量小文件，直接污染下游查询（下游 Mapper 数暴涨）并加重 NameNode。开启输出合并后，Hive 会在作业末尾追加一个轻量合并阶段，把小文件合并到目标大小。这是 `storage-small-files` 在写入侧的具体落地。

**错误示例（不合并输出）：**

```sql
-- 动态分区 + 多 reducer，每分区产生若干小文件且不合并
INSERT OVERWRITE TABLE target PARTITION(dt)
SELECT user_id, amount, dt FROM source WHERE dt >= '2026-01-01';
```

**正确示例（开启输出合并）：**

```sql
SET hive.merge.mapfiles=true;           -- Map-only 作业输出合并
SET hive.merge.mapredfiles=true;        -- Map-Reduce 作业输出合并
SET hive.merge.size.per.task=268435456;         -- 合并后目标文件大小 256MB
SET hive.merge.smallfiles.avgsize=134217728;    -- 输出平均 <128MB 时触发合并
SET hive.merge.orcfile.stripe.level=true;       -- ORC 按 stripe 级别快速合并

INSERT OVERWRITE TABLE target PARTITION(dt)
SELECT user_id, amount, dt FROM source WHERE dt >= '2026-01-01';
```

**配合 DISTRIBUTE BY 进一步减少文件数：**

```sql
-- 让同一分区的数据汇聚到同一 reducer，每分区只产出少量文件
INSERT OVERWRITE TABLE target PARTITION(dt)
SELECT user_id, amount, dt FROM source WHERE dt >= '2026-01-01'
DISTRIBUTE BY dt;
```

**参数说明：**

| 参数 | 作用 |
|------|------|
| `hive.merge.mapfiles` | 合并 Map-only 作业输出（默认 true） |
| `hive.merge.mapredfiles` | 合并 Map-Reduce 作业输出（默认 false，需手动开） |
| `hive.merge.size.per.task` | 合并目标大小 |
| `hive.merge.smallfiles.avgsize` | 触发合并的平均大小阈值 |

参考：[Configuration Properties - merge](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
