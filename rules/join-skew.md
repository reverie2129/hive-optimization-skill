---
title: 处理 JOIN 数据倾斜
impact: CRITICAL
impactDescription: "热点 key 单 Reducer 长尾可让作业卡在最后 1%；开启 skew join 可数倍加速"
tags: [join, skew, hot-key, reducer]
---

## 处理 JOIN 数据倾斜

**影响：CRITICAL**

JOIN 倾斜指某些 key 对应的数据量远超其他 key（如某个大客户的订单占全表 30%）。Common Join 中相同 key 进同一个 Reducer，热点 key 的 Reducer 处理远超平均的数据量，形成长尾——其余 Reducer 早已完成，作业却卡在这一个上。处理手段：开启 Hive 自动 skew join，或对已知热点 key 手动加盐（salting）打散。

**错误示例（倾斜 key 拖垮单 Reducer）：**

```sql
-- 若 big_orders 中少数热点 user_id（如大客户）占据大量订单，
-- 这些 key 全进同一 reducer，造成严重长尾
SELECT a.user_id, a.amount, b.score
FROM big_orders a JOIN big_user b ON a.user_id = b.user_id;
```

**正确示例 1（开启自动 skew join）：**

```sql
-- Hive 自动识别超过阈值的热点 key，单独用 Map Join 处理
SET hive.optimize.skewjoin=true;
SET hive.skewjoin.key=100000;                  -- 单 key 行数超过此值视为倾斜
SET hive.skewjoin.mapjoin.map.tasks=10000;
SET hive.skewjoin.mapjoin.min.split=33554432;

SELECT a.user_id, a.amount, b.score
FROM big_orders a JOIN big_user b ON a.user_id = b.user_id;
```

**正确示例 2（建表声明倾斜）：**

```sql
-- 已知热点 key 时，建表声明 skew，存储层单独优化
CREATE TABLE big_orders (...)
SKEWED BY (user_id) ON (10001, 10002) STORED AS DIRECTORIES;
```

**正确示例 3（手动加盐：大表加随机后缀打散，小表膨胀以保证匹配）：**

```sql
-- 核心思路：给倾斜表的 JOIN 键加随机后缀（0~N-1）把热点 key 散到 N 个 reducer，
-- 另一侧表对每行膨胀成 N 份（分别带 0~N-1 后缀）以保证仍能匹配上。
SELECT a.user_id, a.amount, b.score
FROM (
    -- 大表（倾斜侧）：热点 key 被随机打散到 0~9 共 10 份
    SELECT user_id, amount,
           concat(cast(user_id AS STRING), '_', cast(floor(rand()*10) AS INT)) AS join_key
    FROM big_orders
) a
JOIN (
    -- 小表：每行膨胀成 10 份，分别对应 0~9 后缀
    SELECT user_id, score,
           concat(cast(user_id AS STRING), '_', salt) AS join_key
    FROM big_user
    LATERAL VIEW explode(array(0,1,2,3,4,5,6,7,8,9)) tmp AS salt
) b
ON a.join_key = b.join_key;
-- 热点 key 的数据被分摊到 10 个 reducer，消除单点长尾
-- 注：为减少膨胀，可只对已知热点 key 加盐、非热点 key 正常 JOIN，再 UNION ALL 合并
```

**判断是否倾斜：**

```sql
-- 查看 key 分布，是否存在远超平均的热点
SELECT user_id, count(*) c FROM big_orders
GROUP BY user_id ORDER BY c DESC LIMIT 20;
```

参考：[Skewed Join Optimization](https://cwiki.apache.org/confluence/display/Hive/Skewed+Join+Optimization)
