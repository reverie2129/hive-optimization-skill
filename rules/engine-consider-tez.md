---
title: MapReduce 成瓶颈时评估切换 Tez/Spark 引擎
impact: MEDIUM
impactDescription: "Tez/Spark 用 DAG 与容器复用避免多次落盘，常带来数倍提升"
tags: [engine, tez, spark, execution-engine]
---

## MapReduce 成瓶颈时评估切换 Tez/Spark 引擎

**影响：MEDIUM**

Hive on MapReduce 的根本开销在于：每条复杂 HQL 拆成多个 MR 作业，**每个作业的中间结果都要落 HDFS**，作业间反复读写磁盘、反复启动 JVM。Tez 与 Spark 用 DAG（有向无环图）把多个阶段串成一个应用，中间结果尽量留在内存/本地、容器可复用，省去大量落盘与启动开销。当 MR 调优已到极限、查询仍慢时，应评估切换引擎——这通常是收益最大的一步。

**MapReduce（多作业反复落盘）：**

```sql
SET hive.execution.engine=mr;
-- 复杂多 JOIN/多 GROUP BY 查询会拆成多个 MR 作业，中间结果反复落 HDFS
```

**切换到 Tez（DAG，中间结果不落盘）：**

```sql
SET hive.execution.engine=tez;
SET hive.tez.container.size=4096;
SET hive.tez.auto.reducer.parallelism=true;   -- 运行时动态调整 reducer 并行度
-- 同一查询在一个 DAG 内完成，省去作业间落盘与 JVM 启动
```

**切换到 Spark：**

```sql
SET hive.execution.engine=spark;
-- 需集群部署 Hive on Spark；利用内存计算与 RDD 缓存
```

**引擎对比：**

| 引擎 | 中间结果 | 启动开销 | 适用 |
|------|----------|----------|------|
| MapReduce | 每作业落 HDFS | 高（每作业起 JVM） | 超大批量、稳定性优先、遗留环境 |
| Tez | DAG，内存/本地为主 | 低（容器复用） | 交互式与复杂 ETL，Hive 首选升级路径 |
| Spark | 内存 + RDD | 低 | 已有 Spark 生态、迭代计算 |

**注意：** 切换引擎需集群已部署对应运行时，并重新评估内存/并行度参数；本 skill 其余规则（存储格式、分区、JOIN、倾斜处理）对三种引擎**同样适用**，应先做好这些再考虑换引擎。

参考：[Hive on Tez](https://cwiki.apache.org/confluence/display/Hive/Hive+on+Tez)
