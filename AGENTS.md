# Hive 最佳实践（面向 MapReduce 任务优化）

**版本 0.1.0**
hive-optimization-skill
2026 年 6 月
适用 Apache Hive 2.x / 3.x on MapReduce

> **说明：**
> 本文档主要供 Agent 与 LLM 在设计、优化、维护 Hive on MapReduce 任务时遵循。
> 人类也可参考，但内容针对 AI 辅助工作流的自动化与一致性做了优化。

---

## 摘要

面向 Hive on MapReduce 的完整优化最佳实践。覆盖存储与表设计、查询优化、JOIN 优化、数据倾斜治理、MapReduce 参数调优与执行引擎选择。每条规则包含说明、正反 SQL/参数对照示例及对作业性能的具体影响，用于指导建表与查询优化。核心矛盾始终围绕 MapReduce 的执行机制：减少扫描数据量、减少 Shuffle、避免单 Reducer 瓶颈、消除数据倾斜长尾、控制小文件。

---

## 目录

1. [存储与表设计](#1-存储与表设计) — **CRITICAL**
   - 1.1 [使用列式存储格式 (ORC/Parquet)](#11-使用列式存储格式-orcparquet)
   - 1.2 [启用压缩](#12-启用压缩)
   - 1.3 [按查询过滤维度合理分区](#13-按查询过滤维度合理分区)
   - 1.4 [对 JOIN 键分桶](#14-对-join-键分桶)
   - 1.5 [避免小文件问题](#15-避免小文件问题)
2. [查询优化](#2-查询优化) — **CRITICAL**
   - 2.1 [查询必须命中分区裁剪](#21-查询必须命中分区裁剪)
   - 2.2 [只取需要的列](#22-只取需要的列)
   - 2.3 [利用谓词下推](#23-利用谓词下推)
   - 2.4 [开启 CBO 并收集统计](#24-开启-cbo-并收集统计)
   - 2.5 [开启矢量化执行](#25-开启矢量化执行)
   - 2.6 [优化 COUNT(DISTINCT)](#26-优化-countdistinct)
   - 2.7 [慎用 ORDER BY](#27-慎用-order-by)
3. [JOIN 优化](#3-join-优化) — **CRITICAL**
   - 3.1 [小表用 Map Join](#31-小表用-map-join)
   - 3.2 [大表用 Bucket Map / SMB Join](#32-大表用-bucket-map--smb-join)
   - 3.3 [合理安排 JOIN 顺序](#33-合理安排-join-顺序)
   - 3.4 [处理 JOIN 数据倾斜](#34-处理-join-数据倾斜)
4. [数据倾斜](#4-数据倾斜) — **CRITICAL**
   - 4.1 [处理 GROUP BY 倾斜](#41-处理-group-by-倾斜)
   - 4.2 [处理 NULL 关联键倾斜](#42-处理-null-关联键倾斜)
5. [MapReduce 参数调优](#5-mapreduce-参数调优) — **HIGH**
   - 5.1 [控制 Mapper 数量](#51-控制-mapper-数量)
   - 5.2 [合理设置 Reducer 数量](#52-合理设置-reducer-数量)
   - 5.3 [开启 Map 端聚合](#53-开启-map-端聚合)
   - 5.4 [并行执行无依赖阶段](#54-并行执行无依赖阶段)
   - 5.5 [按场景管理推测执行](#55-按场景管理推测执行)
   - 5.6 [合并作业输出文件](#56-合并作业输出文件)
6. [引擎与高级特性](#6-引擎与高级特性) — **MEDIUM**
   - 6.1 [正确配置动态分区](#61-正确配置动态分区)
   - 6.2 [评估切换 Tez/Spark](#62-评估切换-tezspark)

---

## 1. 存储与表设计

**影响：CRITICAL**

存储格式与表结构是 Hive MapReduce 性能的地基，在建表时就决定了后续所有查询的性能上限。

### 1.1 使用列式存储格式 (ORC/Parquet)

**影响：CRITICAL（扫描数据量减少 5-10 倍）**

TextFile 行式存储查询任意列都要读整行且无法谓词下推。ORC/Parquet 列式存储只读涉及的列，内置 min/max 与 bloom filter 索引，可跳过整个 stripe/row group。ORC 是 Hive 首选。

```sql
-- Bad: 行式 TextFile
CREATE TABLE events (user_id BIGINT, payload STRING) STORED AS TEXTFILE;

-- Good: ORC + Snappy + bloom filter
CREATE TABLE events (user_id BIGINT, payload STRING)
STORED AS ORC
TBLPROPERTIES ("orc.compress"="SNAPPY","orc.bloom.filter.columns"="user_id");
```

| 格式 | 适用 |
|------|------|
| ORC | Hive 首选，压缩+索引+矢量化最佳 |
| Parquet | 跨引擎通用 |
| TextFile | 仅导入/调试，禁止大表落地 |

参考：[LanguageManual ORC](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+ORC)

### 1.2 启用压缩

**影响：HIGH（中间结果与输出压缩减少 50-70% I/O）**

MR 作业三处可压缩：最终输出、Map→Reduce 中间结果（Shuffle）、表存储。Shuffle 走网络，压缩中间结果收益最大。Snappy 快、压缩比中（推荐默认）；Gzip 压缩比高但慢（适合冷数据）。

```sql
-- 中间结果（Shuffle）压缩
SET hive.exec.compress.intermediate=true;
SET mapreduce.map.output.compress=true;
SET mapreduce.map.output.compress.codec=org.apache.hadoop.io.compress.SnappyCodec;
-- 输出压缩
SET hive.exec.compress.output=true;
SET mapreduce.output.fileoutputformat.compress.codec=org.apache.hadoop.io.compress.SnappyCodec;
```

| 算法 | 速度 | 压缩比 | 适用 |
|------|------|--------|------|
| Snappy | 快 | 中 | 中间结果、热数据（默认） |
| Gzip/Zlib | 慢 | 高 | 冷数据归档 |

参考：[CompressedStorage](https://cwiki.apache.org/confluence/display/Hive/CompressedStorage)

### 1.3 按查询过滤维度合理分区

**影响：CRITICAL（分区裁剪常带来 10-100 倍提升）**

分区按列值把数据拆到不同 HDFS 目录，带分区过滤的查询只读相关目录。选择**低基数、高频出现在 WHERE 中**的列（通常是 dt）。禁止用高基数列（user_id）分区，否则海量小分区拖垮 NameNode。

```sql
-- Bad: 高基数分区
PARTITIONED BY (user_id BIGINT)
-- Good: 按天分区
CREATE TABLE events (user_id BIGINT, ts TIMESTAMP)
PARTITIONED BY (dt STRING) STORED AS ORC;
SELECT count(*) FROM events WHERE dt='2026-01-01';
```

参考：[Partitioned Tables](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL)

### 1.4 对 JOIN 键分桶

**影响：HIGH（启用 Bucket Map / SMB Join，消除 Reduce Shuffle）**

CLUSTERED BY 按哈希把分区内数据拆成固定数量 bucket，相同 key 落同一桶。两表按相同列、相同桶数分桶（且 SORTED BY）可做 SMB Join，无需 Reduce 全量 Shuffle。

```sql
CREATE TABLE orders (order_id BIGINT, user_id BIGINT)
CLUSTERED BY (user_id) SORTED BY (user_id) INTO 256 BUCKETS STORED AS ORC;
SET hive.optimize.bucketmapjoin=true;
SET hive.auto.convert.sortmerge.join=true;
```

参考：[Bucketed Tables](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL+BucketedTables)

### 1.5 避免小文件问题

**影响：HIGH（小文件使 Mapper 暴涨、拖垮 NameNode）**

小文件导致 Mapper 数量暴涨（每文件一个）、NameNode 内存压力、下游读取慢。写入端开 `hive.merge.*` 合并输出，读取端用 CombineHiveInputFormat 合并切片。

```sql
SET hive.merge.mapfiles=true;
SET hive.merge.mapredfiles=true;
SET hive.merge.size.per.task=268435456;
SET hive.input.format=org.apache.hadoop.hive.ql.io.CombineHiveInputFormat;
-- ORC 表合并已有小文件
ALTER TABLE events PARTITION (dt='2026-01-01') CONCATENATE;
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

---

## 2. 查询优化

**影响：CRITICAL**

查询写法决定 MR 阶段数量与每阶段处理的数据量。

### 2.1 查询必须命中分区裁剪

**影响：CRITICAL（否则退化为全表扫描）**

即使分区设计正确，也必须在 WHERE 对分区列加过滤才裁剪。反模式：对分区列套函数、隐式类型转换、完全不过滤。

```sql
-- Bad: 对分区列套函数，裁剪失效
SELECT * FROM events WHERE substr(dt,1,7)='2026-01';
-- Good: 直接范围过滤
SELECT * FROM events WHERE dt>='2026-01-01' AND dt<'2026-02-01';
-- 严格模式强制分区过滤
SET hive.mapred.mode=strict;
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 2.2 只取需要的列

**影响：HIGH（列式存储下 I/O 减少数倍）**

`SELECT *` 放弃列式存储优势。列裁剪由内置 ColumnPruner 自动完成、无需开关（旧参数 `hive.optimize.cp` 已在 Hive 0.13.0 移除），但前提是 SQL 只引用必要列。

```sql
-- Bad: SELECT * FROM events WHERE dt='2026-01-01';
-- Good:
SELECT user_id, ts FROM events WHERE dt='2026-01-01';
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 2.3 利用谓词下推

**影响：HIGH（跳过整个 stripe/row group）**

PPD 把 WHERE 下推到读取层，配合 ORC 索引跳过数据块。对列套函数、外连接过滤放 WHERE 会失效。

```sql
SET hive.optimize.ppd=true;
SET hive.optimize.index.filter=true;
-- 外连接过滤放 ON
SELECT o.order_id, u.name FROM orders o
LEFT JOIN users u ON o.user_id=u.user_id AND u.country='CN';
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 2.4 开启 CBO 并收集统计

**影响：HIGH（选对 JOIN 顺序与算法）**

CBO 依赖统计信息决定 JOIN 顺序/算法/是否转 Map Join。无统计则凭规则猜测。

```sql
SET hive.cbo.enable=true;
SET hive.stats.fetch.column.stats=true;
ANALYZE TABLE orders PARTITION(dt) COMPUTE STATISTICS;
ANALYZE TABLE orders PARTITION(dt='2026-01-01') COMPUTE STATISTICS FOR COLUMNS user_id, amount;
```

参考：[StatsDev](https://cwiki.apache.org/confluence/display/Hive/StatsDev)

### 2.5 开启矢量化执行

**影响：HIGH（按 1024 行批处理，CPU 提升 3-5 倍）**

矢量化一次处理一批 1024 行列向量，减少虚函数调用。要求 ORC 格式。

```sql
SET hive.vectorized.execution.enabled=true;
SET hive.vectorized.execution.reduce.enabled=true;
-- 查看覆盖：EXPLAIN VECTORIZATION ...
```

参考：[Vectorized Query Execution](https://cwiki.apache.org/confluence/display/Hive/Vectorized+Query+Execution)

### 2.6 优化 COUNT(DISTINCT)

**影响：MEDIUM（避免单 Reducer 全局去重）**

`COUNT(DISTINCT)` 把全量数据汇聚单 Reducer 去重，是瓶颈。用两阶段改写。

```sql
-- Bad: SELECT count(DISTINCT user_id) FROM events WHERE dt='2026-01-01';
-- Good:
SELECT count(1) FROM (SELECT user_id FROM events WHERE dt='2026-01-01' GROUP BY user_id) t;
```

参考：[LanguageManual GroupBy](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+GroupBy)

### 2.7 慎用 ORDER BY

**影响：MEDIUM（ORDER BY 强制单 Reducer 全局排序）**

ORDER BY 单 Reducer 全局排序。多数场景用 SORT BY（局部有序，多 Reducer）/ DISTRIBUTE BY（分发）/ CLUSTER BY。确需全局排序务必带 LIMIT。

```sql
-- Bad: SELECT ... ORDER BY amount DESC;   -- 单 reducer
-- Good: 局部有序
SELECT ... SORT BY amount DESC;
-- Top N: 先局部裁剪再全局
SELECT * FROM (SELECT ... SORT BY amount DESC LIMIT 100) t ORDER BY amount DESC LIMIT 100;
```

| 语法 | 排序范围 | Reducer |
|------|----------|---------|
| ORDER BY | 全局 | 1（瓶颈） |
| SORT BY | 每 Reducer 内 | 多 |
| CLUSTER BY | 分发+内部有序 | 多 |

参考：[LanguageManual SortBy](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+SortBy)

---

## 3. JOIN 优化

**影响：CRITICAL**

JOIN 是 MR 作业中最昂贵的操作。

### 3.1 小表用 Map Join

**影响：CRITICAL（小表广播到 Map 端，跳过 Reduce）**

Common Join 在 Reduce 端 Shuffle 全量数据。小表能入内存时，Map Join 把它广播到每个 Mapper 哈希表，Map 端完成关联，跳过 Reduce。

```sql
SET hive.auto.convert.join=true;
SET hive.auto.convert.join.noconditionaltask.size=209715200;  -- 200MB
SELECT f.order_id, d.name FROM fact_orders f JOIN dim_user d ON f.user_id=d.user_id;
-- 手动: SELECT /*+ MAPJOIN(d) */ ...
```

参考：[JoinOptimization](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+JoinOptimization)

### 3.2 大表用 Bucket Map / SMB Join

**影响：HIGH（按桶关联，避免全量 Shuffle）**

两大表无法广播时，若按相同 JOIN 列+桶数分桶：Bucket Map Join 只把单个桶入内存；SMB Join 桶内有序则归并关联，内存极低，是大表 JOIN 大表最优解。

```sql
SET hive.optimize.bucketmapjoin=true;
SET hive.optimize.bucketmapjoin.sortedmerge=true;
SET hive.auto.convert.sortmerge.join=true;
SET hive.input.format=org.apache.hadoop.hive.ql.io.BucketizedHiveInputFormat;
```

| JOIN | 前提 | Reduce |
|------|------|--------|
| Map Join | 一表小 | 无 |
| SMB Join | 同列分桶且有序 | 无（最优） |
| Common Join | 无 | 有（应避免） |

参考：[JoinOptimization](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+JoinOptimization)

### 3.3 合理安排 JOIN 顺序

**影响：MEDIUM（减少中间结果与 Shuffle）**

尽早过滤（进 JOIN 前裁到最小）；大表放最后（Common Join 缓存前表、流式最后一张）。开 CBO 自动重排。

```sql
SELECT f.order_id, u.name FROM
(SELECT user_id, name FROM dim_user WHERE country='CN') u
JOIN (SELECT order_id, user_id FROM fact_orders WHERE dt='2026-01-01') f
ON f.user_id=u.user_id;
-- 提示: /*+ STREAMTABLE(f) */
```

参考：[LanguageManual Joins](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Joins)

### 3.4 处理 JOIN 数据倾斜

**影响：CRITICAL（热点 key 单 Reducer 长尾）**

热点 key 进同一 Reducer 形成长尾。开自动 skew join，或对已知热点 key 加盐打散。

```sql
SET hive.optimize.skewjoin=true;
SET hive.skewjoin.key=100000;
-- 手动加盐：大表 JOIN 键加随机后缀(0~9)打散热点，小表膨胀 10 份保证匹配
SELECT a.user_id, a.amount, b.score
FROM (
  SELECT user_id, amount, concat(cast(user_id AS STRING),'_',cast(floor(rand()*10) AS INT)) AS join_key
  FROM big_orders
) a
JOIN (
  SELECT user_id, score, concat(cast(user_id AS STRING),'_',salt) AS join_key
  FROM big_user LATERAL VIEW explode(array(0,1,2,3,4,5,6,7,8,9)) tmp AS salt
) b ON a.join_key = b.join_key;
```

参考：[Skewed Join Optimization](https://cwiki.apache.org/confluence/display/Hive/Skewed+Join+Optimization)

---

## 4. 数据倾斜

**影响：CRITICAL**

倾斜是 MR 最典型的长尾问题：个别 key 集中到单 Reducer，作业卡在最后 1%。

### 4.1 处理 GROUP BY 倾斜

**影响：HIGH（倾斜分组键集中单 Reducer）**

开 Map 端聚合预聚合；确实倾斜时开 `groupby.skewindata` 两阶段（第一阶段随机打散）。无倾斜时勿开 skewindata（多一个 MR 阶段反而慢）。

```sql
SET hive.map.aggr=true;
SET hive.groupby.skewindata=true;   -- 仅在确认倾斜时
SELECT city, count(*) FROM orders WHERE dt='2026-01-01' GROUP BY city;
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 4.2 处理 NULL 关联键倾斜

**影响：MEDIUM（海量 NULL 进同一 Reducer）**

JOIN 键大量 NULL 全部哈希到同一 Reducer。INNER JOIN 提前过滤 NULL；LEFT JOIN 需保留时给 NULL 加随机盐。

```sql
-- INNER: 提前过滤
SELECT a.*, b.name FROM (SELECT * FROM logs WHERE user_id IS NOT NULL) a JOIN users b ON a.user_id=b.user_id;
-- LEFT: NULL 加盐
... ON CASE WHEN a.user_id IS NULL THEN concat('null_',cast(rand()*1000 AS INT)) ELSE cast(a.user_id AS STRING) END = cast(b.user_id AS STRING);
```

参考：[Skewed Join Optimization](https://cwiki.apache.org/confluence/display/Hive/Skewed+Join+Optimization)

---

## 5. MapReduce 参数调优

**影响：HIGH**

不改 SQL，通过参数控制 Mapper/Reducer 数量、Map 聚合、并行、推测执行、输出合并提升吞吐与稳定性。

### 5.1 控制 Mapper 数量

**影响：HIGH（过多调度开销大，过少并行不足）**

Mapper 数由 split 数决定（非直接设置）。用 split 大小 + CombineHiveInputFormat 控制。

```sql
SET hive.input.format=org.apache.hadoop.hive.ql.io.CombineHiveInputFormat;
SET mapreduce.input.fileinputformat.split.maxsize=268435456;   -- 调大→Mapper 变少
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 5.2 合理设置 Reducer 数量

**影响：HIGH（过少瓶颈，过多小文件）**

优先按"每 Reducer 字节数"自动估算，勿盲目写死。

```sql
SET hive.exec.reducers.bytes.per.reducer=268435456;  -- 每 reducer 256MB
SET hive.exec.reducers.max=1009;
```

注意：ORDER BY / 全局聚合 / COUNT(DISTINCT) 强制单 Reducer，调参无效，需改写 SQL。

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 5.3 开启 Map 端聚合

**影响：HIGH（把进 Reduce 的数据减少一个数量级）**

`hive.map.aggr=true`（类 Combiner）在 Map 端局部预聚合，减少 Shuffle。分组键基数低时收益最大。

```sql
SET hive.map.aggr=true;
SET hive.map.aggr.hash.min.reduction=0.5;
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 5.4 并行执行无依赖阶段

**影响：MEDIUM（无依赖 stage 并行，缩短总时长）**

默认串行执行多个 Stage。开启后无依赖 Stage（如 UNION ALL 分支）并发。注意资源占用。

```sql
SET hive.exec.parallel=true;
SET hive.exec.parallel.thread.number=8;
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 5.5 按场景管理推测执行

**影响：MEDIUM（救慢节点，但对倾斜/写外部表浪费资源）**

同质集群、无倾斜可开；数据倾斜或写外部表应关闭（推测副本同样慢/重复写）。

```sql
-- 倾斜或写外部表时关闭
SET mapreduce.map.speculative=false;
SET mapreduce.reduce.speculative=false;
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

### 5.6 合并作业输出文件

**影响：HIGH（作业末尾合并小文件，避免污染下游）**

输出文件数=末阶段 task 数。开输出合并 + DISTRIBUTE BY 分区列控文件数。

```sql
SET hive.merge.mapredfiles=true;
SET hive.merge.size.per.task=268435456;
INSERT OVERWRITE TABLE target PARTITION(dt) SELECT ... DISTRIBUTE BY dt;
```

参考：[Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)

---

## 6. 引擎与高级特性

**影响：MEDIUM**

### 6.1 正确配置动态分区

**影响：MEDIUM（配置不当产生海量小文件或失败）**

纯动态分区需 `nonstrict`；配 DISTRIBUTE BY 分区列与输出合并控文件数；设分区上限防误写。

```sql
SET hive.exec.dynamic.partition=true;
SET hive.exec.dynamic.partition.mode=nonstrict;
SET hive.exec.max.dynamic.partitions.pernode=500;
INSERT OVERWRITE TABLE target PARTITION(dt) SELECT user_id, amount, dt FROM source DISTRIBUTE BY dt;
```

参考：[Dynamic Partitions](https://cwiki.apache.org/confluence/display/Hive/DynamicPartitions)

### 6.2 评估切换 Tez/Spark

**影响：MEDIUM（DAG 与容器复用避免多次落盘，数倍提升）**

MR 每作业中间结果落 HDFS、反复启 JVM。Tez/Spark 用 DAG 把多阶段串成一个应用，中间结果留内存/本地、容器复用。MR 调优到极限仍慢时评估切换。

```sql
SET hive.execution.engine=tez;
SET hive.tez.auto.reducer.parallelism=true;
```

注意：本文档其余规则（存储、分区、JOIN、倾斜）对三种引擎同样适用，应先做好再考虑换引擎。

参考：[Hive on Tez](https://cwiki.apache.org/confluence/display/Hive/Hive+on+Tez)

---

## 参考

1. [Apache Hive Wiki](https://cwiki.apache.org/confluence/display/Hive)
2. [Configuration Properties](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
3. [LanguageManual](https://cwiki.apache.org/confluence/display/Hive/LanguageManual)
