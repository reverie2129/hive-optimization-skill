---
title: 按查询过滤维度合理分区
impact: CRITICAL
impactDescription: "分区裁剪让 Mapper 只读相关分区，避免全表扫描，常带来 10-100 倍提升"
tags: [storage, partition, pruning]
---

## 按查询过滤维度合理分区

**影响：CRITICAL**

分区把表数据按分区列的值拆分到不同 HDFS 目录。查询带分区过滤条件时，Hive 只读取相关分区目录，跳过其余数据（分区裁剪），直接减少 Mapper 数量与输入量。绝大多数数仓表应按时间（dt/日期）分区。关键原则：选择**低基数、且高频出现在 WHERE 中**的列作为分区键；切忌用高基数列（如 user_id）分区，否则会产生海量小分区，拖垮 NameNode。

**错误示例（不分区 / 高基数分区）：**

```sql
-- 不分区：任何查询都全表扫描
CREATE TABLE events (user_id BIGINT, event_type STRING, ts TIMESTAMP)
STORED AS ORC;

-- 用高基数列分区：百万级分区目录，元数据爆炸
CREATE TABLE events (...)
PARTITIONED BY (user_id BIGINT)   -- 错误！
STORED AS ORC;
```

**正确示例（按日期等低基数维度分区）：**

```sql
CREATE TABLE events (
    user_id BIGINT,
    event_type STRING,
    ts TIMESTAMP
)
PARTITIONED BY (dt STRING)         -- 按天分区，基数可控
STORED AS ORC;

-- 查询带分区过滤 -> 只扫描 1 天的数据
SELECT count(*) FROM events WHERE dt = '2026-01-01';
```

**分区设计准则：**

| 准则 | 说明 |
|------|------|
| 低基数 | 单表分区数量建议控制在数千~数万以内 |
| 高频过滤 | 选 WHERE 中最常出现的维度（通常是 dt） |
| 二级分区慎用 | dt + hour 等多级分区会成倍放大分区数 |
| 避免高基数 | 禁止用 user_id、订单号等做分区键 |
| 数据量 | 单分区数据量适中（如 ≥128MB），过小会产生小文件 |

**校验分区健康度：**

```sql
SHOW PARTITIONS events;                 -- 查看分区数量
SELECT dt, count(*) FROM events GROUP BY dt ORDER BY dt;  -- 查看分区数据分布
```

参考：[LanguageManual DDL - Partitioned Tables](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL#LanguageManualDDL-PartitionedTables)
