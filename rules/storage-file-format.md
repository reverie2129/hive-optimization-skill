---
title: 使用列式存储格式 (ORC/Parquet) 而非 TextFile
impact: CRITICAL
impactDescription: "扫描数据量减少 5-10 倍，配合谓词下推可跳过整个 stripe/row group"
tags: [storage, file-format, ORC, Parquet]
---

## 使用列式存储格式 (ORC/Parquet) 而非 TextFile

**影响：CRITICAL**

TextFile / SequenceFile 是行式存储，查询任意列都要读取整行，且无法做谓词下推。ORC 与 Parquet 是列式格式，只读取查询涉及的列，内置轻量索引（min/max、bloom filter），可在 Mapper 阶段直接跳过不匹配的数据块（stripe / row group），大幅减少 I/O 和 Map 输入量。ORC 通常是 Hive 的首选。

**错误示例（默认 TextFile）：**

```sql
-- 行式存储，SELECT 单列也要读全部字段，无法跳过数据块
CREATE TABLE events (
    user_id BIGINT,
    event_type STRING,
    payload STRING,
    ts TIMESTAMP
)
STORED AS TEXTFILE;
```

**正确示例（ORC + 压缩）：**

```sql
CREATE TABLE events (
    user_id BIGINT,
    event_type STRING,
    payload STRING,
    ts TIMESTAMP
)
STORED AS ORC
TBLPROPERTIES (
    "orc.compress"="SNAPPY",
    "orc.create.index"="true",
    "orc.bloom.filter.columns"="user_id"   -- 对高频等值过滤列建 bloom filter
);
```

**格式选型参考：**

| 格式 | 适用 | 说明 |
|------|------|------|
| ORC | Hive 首选 | 压缩比高，内置索引/统计，谓词下推与矢量化支持最好 |
| Parquet | 跨引擎 (Spark/Impala/Presto) | 生态通用，列式 |
| TextFile | 仅外部导入/调试 | 行式，无索引，禁止用于大表落地 |
| SequenceFile | 遗留场景 | 行式二进制 |

**迁移已有 TextFile 大表：**

```sql
-- 通过 INSERT ... SELECT 转换为 ORC
INSERT OVERWRITE TABLE events_orc SELECT * FROM events_text;
```

参考：[LanguageManual ORC](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+ORC)
