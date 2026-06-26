---
title: 利用谓词下推 (PPD) 在读取层过滤
impact: HIGH
impactDescription: "ORC/Parquet 谓词下推可跳过整个 stripe/row group，减少读入行数"
tags: [query, predicate-pushdown, PPD, ORC]
---

## 利用谓词下推 (PPD) 在读取层过滤

**影响：HIGH**

谓词下推（Predicate Push Down）把 WHERE 过滤条件下推到存储读取层。配合 ORC/Parquet 内置的 min/max 索引与 bloom filter，可在读取阶段直接跳过不可能匹配的 stripe / row group，减少进入 Mapper 的行数。Hive 默认开启 PPD（`hive.optimize.ppd=true`），但写法不当（如在 JOIN 的 ON 中放过滤、用 OR 跨列、对列套函数）会让 PPD 失效。

**错误示例（阻断谓词下推）：**

```sql
-- 对列套函数，无法利用 ORC 索引下推
SELECT * FROM orders WHERE cast(amount AS STRING) LIKE '99%';

-- 外连接时把右表过滤写在 WHERE，语义/下推都受影响
SELECT * FROM orders o LEFT JOIN users u ON o.user_id=u.user_id
WHERE u.country = 'CN';     -- 实际把 LEFT JOIN 退化成 INNER，且阻断对 u 的下推
```

**正确示例（保留谓词下推）：**

```sql
-- 确认 PPD 开启
SET hive.optimize.ppd=true;
SET hive.optimize.ppd.storage=true;    -- 下推到存储层
SET hive.optimize.index.filter=true;   -- 使用 ORC/Parquet 索引过滤

-- 直接对原始列做可下推的比较
SELECT user_id, amount FROM orders WHERE amount >= 99 AND amount < 100;

-- 外连接的过滤条件放到 ON 中，保持语义并允许下推
SELECT o.order_id, u.name
FROM orders o
LEFT JOIN users u ON o.user_id = u.user_id AND u.country = 'CN';
```

**配合 ORC bloom filter 提升点查：**

```sql
-- 建表时对高频等值过滤列建 bloom filter
CREATE TABLE orders (...)
STORED AS ORC
TBLPROPERTIES ("orc.bloom.filter.columns"="user_id,order_id");
```

参考：[Configuration Properties - hive.optimize.ppd](https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties)
