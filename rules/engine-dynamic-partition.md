---
title: 正确配置动态分区写入
impact: MEDIUM
impactDescription: "动态分区配置不当会产生海量小文件或写入失败"
tags: [engine, dynamic-partition, insert]
---

## 正确配置动态分区写入

**影响：MEDIUM**

动态分区让 `INSERT` 根据数据中分区列的值自动创建分区，无需逐分区写。但配置不当有两个典型问题：(1) 默认 `strict` 模式要求至少一个静态分区，纯动态会报错；(2) 每个 Reducer 为每个分区各产出一个文件，分区数 × Reducer 数会爆出海量小文件。需正确放开限制并配合 `DISTRIBUTE BY` 与输出合并控制文件数。

**错误示例（裸用动态分区）：**

```sql
-- 未开启动态分区配置，或不控制文件数，导致报错/海量小文件
INSERT OVERWRITE TABLE target PARTITION(dt)
SELECT user_id, amount, dt FROM source;
```

**正确示例（完整动态分区配置）：**

```sql
-- 开启动态分区并允许全动态
SET hive.exec.dynamic.partition=true;
SET hive.exec.dynamic.partition.mode=nonstrict;
-- 分区数量上限保护
SET hive.exec.max.dynamic.partitions=2000;
SET hive.exec.max.dynamic.partitions.pernode=500;
-- 控制小文件：同分区进同一 reducer + 输出合并
SET hive.merge.mapredfiles=true;
SET hive.merge.size.per.task=268435456;

INSERT OVERWRITE TABLE target PARTITION(dt)
SELECT user_id, amount, dt
FROM source
DISTRIBUTE BY dt;     -- 关键：同一 dt 的数据汇聚到同一 reducer，减少文件数
```

**要点：**

| 要点 | 说明 |
|------|------|
| `dynamic.partition.mode` | 纯动态分区需设 `nonstrict` |
| 分区上限 | `max.dynamic.partitions(.pernode)` 防止误写海量分区 |
| `DISTRIBUTE BY 分区列` | 控制每分区文件数的关键手段 |
| 分区列位置 | SELECT 中分区列必须放在最后，按顺序对应 PARTITION 子句 |

参考：[Dynamic Partitions](https://cwiki.apache.org/confluence/display/Hive/DynamicPartitions)
