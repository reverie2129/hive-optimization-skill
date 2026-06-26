---
title: 启用压缩降低 I/O 与 Shuffle 开销
impact: HIGH
impactDescription: "中间结果与输出压缩可减少 50-70% 的磁盘和网络 I/O"
tags: [storage, compression, snappy, shuffle]
---

## 启用压缩降低 I/O 与 Shuffle 开销

**影响：HIGH**

MapReduce 作业有三处可压缩：最终输出、Map 到 Reduce 之间的中间结果（Shuffle）、以及表存储本身。Shuffle 阶段通过网络传输大量数据，压缩中间结果能显著降低网络与磁盘 I/O，缩短作业时间。选择压缩算法要在压缩比与 CPU 开销之间权衡：Snappy/LZO 快但压缩比一般（适合中间结果与热数据），Gzip/Zlib 压缩比高但慢（适合冷数据归档）。

**错误示例（不开压缩）：**

```sql
-- 中间结果与输出均不压缩，Shuffle 传输大量原始数据
INSERT OVERWRITE TABLE result
SELECT user_id, count(*) FROM events GROUP BY user_id;
```

**正确示例（开启中间与输出压缩）：**

```sql
-- Map 输出（Shuffle 中间结果）压缩：用快的算法
SET hive.exec.compress.intermediate=true;
SET mapreduce.map.output.compress=true;
SET mapreduce.map.output.compress.codec=org.apache.hadoop.io.compress.SnappyCodec;

-- 最终输出压缩
SET hive.exec.compress.output=true;
SET mapreduce.output.fileoutputformat.compress=true;
SET mapreduce.output.fileoutputformat.compress.codec=org.apache.hadoop.io.compress.SnappyCodec;

INSERT OVERWRITE TABLE result
SELECT user_id, count(*) FROM events GROUP BY user_id;
```

**压缩算法选型：**

| 算法 | 速度 | 压缩比 | 可切分 | 适用 |
|------|------|--------|--------|------|
| Snappy | 快 | 中 | 否* | 中间结果、热数据（推荐默认） |
| LZO | 快 | 中 | 是(需建索引) | 大文本文件需切分时 |
| Gzip/Zlib | 慢 | 高 | 否 | 冷数据、归档 |
| Bzip2 | 很慢 | 很高 | 是 | 极少用 |

*注：在 ORC/Parquet 内部按 block 压缩，文件整体仍可被切分并行处理，因此列式格式 + Snappy 是最常见组合。

参考：[CompressedStorage](https://cwiki.apache.org/confluence/display/Hive/CompressedStorage)
