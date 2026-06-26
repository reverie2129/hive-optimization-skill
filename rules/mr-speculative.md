---
title: 按场景管理推测执行
impact: MEDIUM
impactDescription: "推测执行可救慢节点长尾，但对倾斜/写外部表可能浪费资源"
tags: [mr, speculative-execution, straggler]
---

## 按场景管理推测执行

**影响：MEDIUM**

推测执行（Speculative Execution）指：当某个 task 明显慢于同批其他 task 时，框架在另一节点启动一个副本，谁先完成用谁的结果，用于缓解"慢节点"（straggler）拖累。它对硬件不均的集群有益，但有两个反作用：(1) **数据倾斜**场景下慢是因为数据多而非节点慢，推测副本同样慢且白白占资源；(2) 写外部存储/有副作用的任务可能产生重复写。需按场景开关。

**默认开启，适合同质集群、无倾斜：**

```sql
SET mapreduce.map.speculative=true;
SET mapreduce.reduce.speculative=true;
SET hive.mapred.reduce.tasks.speculative.execution=true;
```

**倾斜场景或写外部表时应关闭：**

```sql
-- 数据倾斜时关闭，避免为"数据多导致的慢"启动无用副本浪费资源
SET mapreduce.map.speculative=false;
SET mapreduce.reduce.speculative=false;
SET hive.mapred.reduce.tasks.speculative.execution=false;
```

**决策表：**

| 场景 | 推测执行 |
|------|----------|
| 集群硬件不均、偶发慢节点 | 开启 |
| 已知数据倾斜（长尾因数据多） | 关闭（先解决倾斜，见 skew 规则） |
| 写外部表/HBase 等有副作用 | 关闭（避免重复写） |
| 资源紧张的队列 | 关闭（推测副本翻倍占资源） |

参考：[Configuration Properties - speculative](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
