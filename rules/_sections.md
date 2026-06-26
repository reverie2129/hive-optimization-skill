# Sections

本文件定义所有分类、排序、影响等级与说明。
括号中的分类 ID 即规则文件名的前缀，用于对规则分组。

---

## 1. 存储与表设计 (storage)

**Impact:** CRITICAL

**Description:** 存储格式与表结构是 Hive MapReduce 性能的地基。列式格式（ORC/Parquet）配合压缩可将扫描的数据量减少数倍；合理的分区裁掉无关数据、分桶支撑 Map Join 与采样；小文件会使 Mapper 数量暴涨、拖垮 NameNode 与作业启动开销。这些选择往往在建表时就决定了后续所有查询的性能上限。

## 2. 查询优化 (query)

**Impact:** CRITICAL

**Description:** 查询写法直接决定 MapReduce 阶段数量与每个阶段处理的数据量。分区裁剪、列裁剪、谓词下推让 Mapper 只读必要数据；CBO 与统计信息让优化器选对 JOIN 顺序与算法；矢量化批量处理行；count(distinct)、ORDER BY 等写法不当会强制单 Reducer，成为致命瓶颈。

## 3. JOIN 优化 (join)

**Impact:** CRITICAL

**Description:** JOIN 是 MapReduce 作业中最常见、最昂贵的操作。Common Join 需要在 Reduce 端 Shuffle 全量数据；Map Join 将小表广播到内存避免 Shuffle；Bucket Map Join 与 SMB Join 在分桶表上进一步消除 Reduce 阶段。JOIN 顺序与倾斜处理决定了作业是分钟级还是小时级。

## 4. 数据倾斜 (skew)

**Impact:** CRITICAL

**Description:** 数据倾斜是 Hive MapReduce 最典型的"长尾"问题：个别 key（尤其是 NULL、热点值）集中到单个 Reducer，导致 99% 的 Reducer 早已完成、整个作业却卡在最后 1% 上。针对 GROUP BY 倾斜、JOIN 倾斜、NULL 倾斜有专门的处理手段。

## 5. MapReduce 参数调优 (mr)

**Impact:** HIGH

**Description:** 在不改 SQL 的前提下，通过控制 Mapper/Reducer 数量、开启 Map 端聚合、并行执行无依赖阶段、合理使用推测执行、合并输出小文件等参数，可以显著提升 MR 作业的吞吐与稳定性，并避免下游小文件问题。

## 6. 引擎与高级特性 (engine)

**Impact:** MEDIUM

**Description:** 动态分区写入、严格模式等高级特性的正确配置能避免常见的全表扫描与海量分区事故；在 MapReduce 已成瓶颈且环境允许时，评估切换到 Tez/Spark 执行引擎可获得数量级的提升。
