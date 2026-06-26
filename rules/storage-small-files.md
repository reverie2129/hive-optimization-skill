---
title: 避免小文件问题
impact: HIGH
impactDescription: "小文件使 Mapper 数量暴涨、作业启动开销剧增，并拖垮 NameNode"
tags: [storage, small-files, merge, mapper]
---

## 避免小文件问题

**影响：HIGH**

HDFS 上每个文件至少占用一个 Map split，过多小文件会导致：Mapper 数量暴涨（每个文件一个 Mapper，启动/调度开销远超实际计算）、NameNode 内存压力（每个文件约占用 150 字节元数据）、下游作业读取变慢。小文件常由动态分区写入、reducer 过多、频繁追加 INSERT 产生。需要在写入端控制并在读取端合并。

**错误示例（产生大量小文件）：**

```sql
-- 动态分区 + 大量 reducer，每个分区每个 reducer 产出一个小文件
SET mapreduce.job.reduces=500;
INSERT OVERWRITE TABLE target PARTITION(dt)
SELECT user_id, event_type, dt FROM source;   -- 可能产生 分区数 x 500 个小文件
```

**正确示例（开启输出合并 + 合并输入）：**

```sql
-- 1) 作业结束后自动合并输出小文件
SET hive.merge.mapfiles=true;          -- 合并 map-only 作业输出
SET hive.merge.mapredfiles=true;       -- 合并 map-reduce 作业输出
SET hive.merge.size.per.task=268435456;        -- 合并目标 256MB
SET hive.merge.smallfiles.avgsize=134217728;    -- 平均 <128MB 时触发合并

-- 2) 读取端用 CombineHiveInputFormat 把多个小文件合并给一个 Mapper
SET hive.input.format=org.apache.hadoop.hive.ql.io.CombineHiveInputFormat;
SET mapreduce.input.fileinputformat.split.maxsize=268435456;

INSERT OVERWRITE TABLE target PARTITION(dt)
SELECT user_id, event_type, dt FROM source;
```

**治理手段：**

| 场景 | 手段 |
|------|------|
| 写入时合并 | `hive.merge.*` 系列参数 |
| 读取时合并 | `CombineHiveInputFormat` |
| 已有小文件表 | `INSERT OVERWRITE ... SELECT` 重写（配合控制 reducer 数） |
| 动态分区 | 用 `DISTRIBUTE BY dt` 让同分区数据进同一 reducer，减少文件数 |
| 并发 INSERT | 定期 `ALTER TABLE ... CONCATENATE`（ORC）合并 |

```sql
-- ORC 表按分区合并文件
ALTER TABLE events PARTITION (dt='2026-01-01') CONCATENATE;
```

参考：[Hive Configuration - merge](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
