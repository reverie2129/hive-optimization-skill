---
title: 查询必须命中分区裁剪
impact: CRITICAL
impactDescription: "命中分区过滤可减少 90%+ 的 Mapper 输入；否则退化为全表扫描"
tags: [query, partition, pruning]
---

## 查询必须命中分区裁剪

**影响：CRITICAL**

即使表分区设计正确，查询也必须在 WHERE 中对分区列加过滤条件才能享受裁剪。常见反模式：对分区列套用函数、用非分区列过滤、JOIN 时把分区过滤写在 ON 之后导致无法下推。一旦无法裁剪，作业退化为全表扫描，Mapper 数量与读入数据量成倍上升。

**错误示例（无法裁剪分区）：**

```sql
-- 对分区列 dt 套函数，分区裁剪失效，全表扫描
SELECT * FROM events WHERE substr(dt,1,7) = '2026-01';

-- 完全不过滤分区
SELECT count(*) FROM events WHERE event_type = 'click';

-- 用字符串/数字隐式转换导致裁剪失效
SELECT * FROM events WHERE dt = 20260101;   -- dt 是 STRING
```

**正确示例（命中分区裁剪）：**

```sql
-- 直接对分区列做等值/范围过滤
SELECT * FROM events WHERE dt = '2026-01-01';

-- 范围扫描多天
SELECT * FROM events WHERE dt >= '2026-01-01' AND dt <= '2026-01-07';

-- 多分区用 IN
SELECT * FROM events WHERE dt IN ('2026-01-01','2026-01-02');

-- 月份过滤改为范围，而不是对 dt 套函数
SELECT * FROM events WHERE dt >= '2026-01-01' AND dt < '2026-02-01';
```

**校验是否命中裁剪：**

```sql
-- EXPLAIN 查看 Map Operator 的 partition 数量
EXPLAIN
SELECT count(*) FROM events WHERE dt = '2026-01-01';
-- 关注 "Partition Description" / 实际扫描的分区数应远小于总分区数
```

**可选：严格模式强制分区过滤**

```sql
-- 禁止对分区表做无分区过滤的全表扫描
SET hive.mapred.mode=strict;             -- 或 hive.strict.checks.no.partition.filter=true
```

参考：[Configuration Properties - hive.mapred.mode](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
