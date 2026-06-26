---
title: 并行执行无依赖的 MR 阶段
impact: MEDIUM
impactDescription: "无依赖的 stage 并行跑，缩短复杂查询总时长"
tags: [mr, parallel, stage, exec]
---

## 并行执行无依赖的 MR 阶段

**影响：MEDIUM**

一条复杂 HQL 常被拆成多个 Stage（多个 MR 作业）。默认 Hive **串行**执行这些 Stage。但许多 Stage 之间没有依赖关系（如 UNION ALL 的各分支、多个独立子查询），可以并行执行。开启 `hive.exec.parallel` 后，无依赖的 Stage 会并发提交，缩短总执行时间。代价是同时占用更多集群资源，需结合队列容量。

**错误示例（串行执行独立分支）：**

```sql
-- 两个独立子查询 + UNION ALL，默认串行，总时长 = 各分支之和
SELECT 'a' AS src, count(*) c FROM table_a WHERE dt='2026-01-01'
UNION ALL
SELECT 'b' AS src, count(*) c FROM table_b WHERE dt='2026-01-01';
```

**正确示例（开启并行执行）：**

```sql
SET hive.exec.parallel=true;
SET hive.exec.parallel.thread.number=8;   -- 最大并行 stage 数

SELECT 'a' AS src, count(*) c FROM table_a WHERE dt='2026-01-01'
UNION ALL
SELECT 'b' AS src, count(*) c FROM table_b WHERE dt='2026-01-01';
-- 两个分支的 MR 作业并行提交
```

**注意：**

| 要点 | 说明 |
|------|------|
| 仅无依赖 Stage | 有依赖的 Stage 仍按顺序执行 |
| 资源占用 | 并行会同时申请更多 container，注意队列资源上限 |
| 线程数 | `parallel.thread.number` 控制并发上限，按集群容量设置 |

参考：[Configuration Properties - hive.exec.parallel](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
