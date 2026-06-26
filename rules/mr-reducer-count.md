---
title: 合理设置 Reducer 数量
impact: HIGH
impactDescription: "Reducer 过少成瓶颈，过多产生小文件；按数据量设定"
tags: [mr, reducer, bytes-per-reducer]
---

## 合理设置 Reducer 数量

**影响：HIGH**

Reducer 数量直接影响 Shuffle 后的并行度与输出文件数。过少：单个 Reducer 处理过多数据成为瓶颈；过多：每个 Reducer 输出一个文件，产生大量小文件并增加调度开销。Hive 默认按"每个 Reducer 处理的字节数"自动估算，应优先调这个参数而非写死 Reducer 个数。

**错误示例（写死 Reducer 数或放任默认）：**

```sql
-- 写死过大值：海量小文件
SET mapreduce.job.reduces=2000;
INSERT OVERWRITE TABLE result SELECT user_id, sum(amount) FROM orders GROUP BY user_id;

-- 写死过小值：单 reducer 处理 TB 级数据，长尾
SET mapreduce.job.reduces=1;
```

**正确示例（按每 Reducer 字节数自动估算）：**

```sql
-- 让 Hive 按数据量动态决定 reducer 数（推荐）
SET hive.exec.reducers.bytes.per.reducer=268435456;   -- 每 reducer 处理 256MB
SET hive.exec.reducers.max=1009;                       -- reducer 数量上限

INSERT OVERWRITE TABLE result
SELECT user_id, sum(amount) FROM orders GROUP BY user_id;
-- reducer 数 ≈ 输入数据量 / bytes.per.reducer，自动适配数据规模
```

**调优准则：**

| 现象 | 调整 |
|------|------|
| Reduce 阶段长尾/慢 | 调小 `bytes.per.reducer`（增加 reducer 数） |
| 输出小文件过多 | 调大 `bytes.per.reducer`（减少 reducer 数）或开启输出合并 |
| 强制固定数量 | `SET mapreduce.job.reduces=N`（仅在明确知道时用） |

**注意：** `ORDER BY`、无 GROUP BY 的全局聚合、`COUNT(DISTINCT)` 会强制为单 Reducer，此时调参无效，需改写 SQL（见 `query-order-by`、`query-count-distinct`）。

参考：[Configuration Properties - reducers](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
