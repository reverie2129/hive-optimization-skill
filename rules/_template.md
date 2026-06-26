---
title: 规则标题
impact: CRITICAL | HIGH | MEDIUM | LOW
impactDescription: "量化收益（例如：JOIN 阶段从数小时降到数分钟）"
tags: [tag1, tag2]
---

## 规则标题

**影响：CRITICAL**（可选的一句话说明）

简要说明该规则的内容以及为什么重要，重点解释对 MapReduce 作业性能（Mapper/Reducer 数量、Shuffle 数据量、是否触发额外 MR 阶段、数据倾斜）的影响。

**错误示例（说明问题）：**

```sql
-- Bad: 描述
SELECT * FROM huge_table;
```

**正确示例（说明改进）：**

```sql
-- Good: 描述
SET hive.some.param = true;
SELECT col1, col2 FROM huge_table WHERE dt = '2026-01-01';
```

参考：[Apache Hive 官方文档](https://cwiki.apache.org/confluence/display/Hive/...)
