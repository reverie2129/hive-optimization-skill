---
title: 通过 split 大小控制 Mapper 数量
impact: HIGH
impactDescription: "Mapper 过多则调度开销大，过少则并行度不足；合理切分提升吞吐"
tags: [mr, mapper, split, CombineHiveInputFormat]
---

## 通过 split 大小控制 Mapper 数量

**影响：HIGH**

Mapper 数量由输入切片（split）数决定，而非直接设置。Mapper 过多（常因小文件）会让调度/启动开销超过计算本身；过少则集群资源闲置、并行度不足。通过调整 split 的最大/最小字节数来间接控制 Mapper 数量，并用 `CombineHiveInputFormat` 把小文件合并切片。

**错误示例（放任 Mapper 数量）：**

```sql
-- 大量小文件 -> 每文件一个 Mapper -> 上万个 Mapper，调度开销巨大
SELECT count(*) FROM events WHERE dt='2026-01-01';
```

**正确示例（调 split 大小控制 Mapper）：**

```sql
-- 合并小文件输入，按 256MB 切片，减少 Mapper 数量
SET hive.input.format=org.apache.hadoop.hive.ql.io.CombineHiveInputFormat;
SET mapreduce.input.fileinputformat.split.maxsize=268435456;   -- 256MB，调大→Mapper 变少
SET mapreduce.input.fileinputformat.split.minsize=134217728;   -- 128MB

-- 若单个大文件需要更多并行：调小 maxsize → Mapper 变多
-- SET mapreduce.input.fileinputformat.split.maxsize=67108864;  -- 64MB

SELECT count(*) FROM events WHERE dt='2026-01-01';
```

**控制逻辑：**

| 目标 | 操作 |
|------|------|
| Mapper 太多（小文件） | 用 CombineHiveInputFormat + 调大 split.maxsize |
| Mapper 太少（大文件少） | 调小 split.maxsize 提高并行度 |
| 估算公式 | Mapper 数 ≈ 总输入字节 / split.maxsize（受块大小与文件数影响） |

**注意：** Mapper 数量无法用 `mapreduce.job.maps` 强制指定（它只是建议值），必须通过 split 大小与输入格式控制。

参考：[Configuration Properties - InputFormat](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
