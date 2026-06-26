---
title: 开启 Map 端聚合减少 Shuffle 数据量
impact: HIGH
impactDescription: "Map 端预聚合可把进入 Reduce 的数据减少一个数量级"
tags: [mr, map-aggr, combiner, group-by]
---

## 开启 Map 端聚合减少 Shuffle 数据量

**影响：HIGH**

对于 GROUP BY 聚合，默认所有原始行都要 Shuffle 到 Reduce 端再聚合。开启 Map 端聚合（`hive.map.aggr=true`，类似 MapReduce 的 Combiner）后，每个 Mapper 先在内存里对本地数据做局部预聚合，只把局部结果发往 Reduce，Shuffle 数据量大幅下降，网络与 Reduce 压力同步减小。该参数默认开启，但需确认未被关闭，并可调整触发参数。

**错误示例（关闭 Map 端聚合）：**

```sql
-- 关闭后全部原始行 Shuffle 到 reduce，网络与 reduce 压力大
SET hive.map.aggr=false;
SELECT event_type, count(*) FROM events WHERE dt='2026-01-01' GROUP BY event_type;
```

**正确示例（开启并调优 Map 端聚合）：**

```sql
SET hive.map.aggr=true;                          -- 开启 Map 端聚合（默认 true）
SET hive.groupby.mapaggr.checkinterval=100000;   -- 每处理 N 行检查一次聚合效果
SET hive.map.aggr.hash.min.reduction=0.5;        -- 聚合压缩率不足则放弃（避免无效 hash）
SET hive.map.aggr.hash.percentmemory=0.5;        -- Map 聚合 hash 表可用内存比例

SELECT event_type, count(*) FROM events WHERE dt='2026-01-01' GROUP BY event_type;
```

**适用与注意：**

| 情况 | 说明 |
|------|------|
| 分组键基数低 | 收益最大（如 event_type 只有几十种） |
| 分组键基数极高 | 局部聚合压缩率低，Hive 会自动放弃（受 min.reduction 控制） |
| 内存 | hash 表占 Map 内存，OOM 时调小 `hash.percentmemory` |

参考：[Configuration Properties - hive.map.aggr](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
