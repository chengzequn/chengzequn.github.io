---
layout: post
title:  "深入理解MySQL的ONLY_FULL_GROUP_BY"
date:   2026-12-20 10:00:00 +0800
categories: 数据库
tags: [MySQL, ONLY_FULL_GROUP_BY, GROUP BY, SQL]
seo_description: 深入解析 MySQL 的 ONLY_FULL_GROUP_BY SQL 模式，说明报错原因、函数依赖规则以及 ANY_VALUE、窗口函数、聚合查询等常见修复方案。
---

`ONLY_FULL_GROUP_BY` 是 MySQL 的一个 `sql_mode`，从 MySQL 5.7.5 开始默认开启。它要求 `SELECT`、`HAVING`、`ORDER BY` 中出现的列必须满足以下之一：

- 出现在 `GROUP BY` 子句中；
- 被聚合函数包裹，例如 `SUM()`、`MAX()`、`COUNT()`；
- 与 `GROUP BY` 中的列存在函数依赖（Functionally Dependent）。

这个模式让 MySQL 的分组查询更符合 SQL 标准，避免返回"看起来合理、实则不确定"的结果。

## 1. 为什么会出现报错

假设有一张订单表：

{% highlight sql %}
CREATE TABLE orders (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  status VARCHAR(20) NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  created_at DATETIME NOT NULL,
  INDEX idx_user_created (user_id, created_at)
);
{% endhighlight %}

执行下面这条 SQL：

{% highlight sql %}
SELECT user_id, status, SUM(amount)
FROM orders
GROUP BY user_id;
{% endhighlight %}

在开启 `ONLY_FULL_GROUP_BY` 时，MySQL 会报错：

{% highlight text %}
Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column
'orders.status' which is not functionally dependent on columns in GROUP BY clause;
this is incompatible with sql_mode=only_full_group_by
{% endhighlight %}

原因很直接：一个用户可能有多笔订单，每笔订单的 `status` 可能不同。按 `user_id` 分组后，一组里对应多行，`status` 到底该取哪一行的值？MySQL 无法替你决定，于是拒绝执行。

如果关闭该模式，MySQL 会任意挑一行返回 `status`。这类查询在测试数据量小时往往"看起来正常"，但一旦执行计划变化或数据分布改变，结果就可能悄悄变化，排查成本非常高。

## 2. 函数依赖：为什么 grouping by 主键可以通过

函数依赖指的是：一组列的值能够唯一决定另一组列的值。

例如 `id` 是 `orders` 的主键，知道 `id` 就能唯一确定 `user_id`、`status`、`amount`、`created_at`，因此下面这条查询是合法的：

{% highlight sql %}
SELECT id, user_id, status, amount
FROM orders
GROUP BY id;
{% endhighlight %}

同理，如果某列上有 `UNIQUE` 且 `NOT NULL` 约束，MySQL 也能识别这种依赖关系；但如果唯一索引允许 `NULL`，因为可能存在多个 `NULL` 值，就无法构成函数依赖。

需要注意：按主键分组通常没有实际业务意义，大多数场景应该直接用 `WHERE id = ?` 查询单行。

## 3. 常见修复方案

### 3.1 把所有非聚合列加入 GROUP BY

如果业务上确实要按"用户 + 状态"统计，就把 `status` 一起放进分组：

{% highlight sql %}
SELECT user_id, status, SUM(amount) AS total_amount
FROM orders
GROUP BY user_id, status;
{% endhighlight %}

注意这会改变结果粒度：原来每个用户一行，现在每个「用户 + 状态」一行。是否适用取决于业务需求。

### 3.2 用聚合函数明确取值规则

如果只需要每组的一个代表性值，可以用聚合函数把不确定性显式化：

{% highlight sql %}
SELECT
  user_id,
  MAX(created_at) AS latest_order_time,
  SUM(amount) AS total_amount
FROM orders
GROUP BY user_id;
{% endhighlight %}

不过要小心：`MAX(status)` 取的是字典序最大值，不等于"最新订单的状态"。如果需要"最近一笔订单的完整信息"，请看 3.4。

### 3.3 使用 ANY_VALUE() 表示"不在意取哪一行"

MySQL 5.7+ 提供了 `ANY_VALUE()`，用于告诉优化器：这一列的值我不关心，任意取一组中的某个值即可：

{% highlight sql %}
SELECT
  user_id,
  ANY_VALUE(status) AS sample_status,
  SUM(amount) AS total_amount
FROM orders
GROUP BY user_id;
{% endhighlight %}

`ANY_VALUE()` 的价值在于**显式声明**这种不确定性，而不是靠关闭 `ONLY_FULL_GROUP_BY` 让所有查询都放宽检查。只有在确实不关心具体取值时才应使用，且不要依赖它返回"第一行"或"最新一行"。

### 3.4 取每组最新记录：窗口函数或子查询

"每个用户最近一笔订单"是很典型的场景，下面这种写法是错误的：

{% highlight sql %}
-- 错误：id、amount 既不在 GROUP BY 中，也没有被聚合
SELECT user_id, id, amount, MAX(created_at)
FROM orders
GROUP BY user_id;
{% endhighlight %}

MySQL 8.0 推荐使用窗口函数，语义最清晰，也能处理同一用户多笔订单时间相同的情况：

{% highlight sql %}
SELECT user_id, id, amount, created_at
FROM (
  SELECT
    user_id,
    id,
    amount,
    created_at,
    ROW_NUMBER() OVER (
      PARTITION BY user_id
      ORDER BY created_at DESC, id DESC
    ) AS rn
  FROM orders
) AS ranked
WHERE rn = 1;
{% endhighlight %}

如果还在 MySQL 5.7，可以先查出每组的最大时间，再回表关联：

{% highlight sql %}
SELECT o.user_id, o.id, o.amount, o.created_at
FROM orders AS o
JOIN (
  SELECT user_id, MAX(created_at) AS max_created_at
  FROM orders
  GROUP BY user_id
) AS latest
  ON latest.user_id = o.user_id
 AND latest.max_created_at = o.created_at;
{% endhighlight %}

这种写法在 `created_at` 完全相同时可能返回多行，需要额外的 tie-breaker（例如再按 `id` 取最大）才能保证每个用户恰好一行。

## 4. HAVING 和 ORDER BY 同样受约束

`ONLY_FULL_GROUP_BY` 不只检查 `SELECT` 列表，`HAVING` 和 `ORDER BY` 里的非聚合列同样需要满足规则：

{% highlight sql %}
-- 合法：ORDER BY 使用聚合表达式
SELECT user_id, COUNT(*) AS order_count
FROM orders
GROUP BY user_id
ORDER BY MAX(created_at) DESC;

-- 非法：created_at 既未分组也未聚合
SELECT user_id, COUNT(*) AS order_count
FROM orders
GROUP BY user_id
ORDER BY created_at DESC;
{% endhighlight %}

## 5. 查看与调整 sql_mode

查看当前生效的 SQL 模式：

{% highlight sql %}
SELECT @@GLOBAL.sql_mode, @@SESSION.sql_mode;
{% endhighlight %}

如果只是临时排查问题，可以只针对当前会话去掉 `ONLY_FULL_GROUP_BY`：

{% highlight sql %}
SET SESSION sql_mode = sys.list_drop(@@SESSION.sql_mode, 'ONLY_FULL_GROUP_BY');
{% endhighlight %}

若要永久调整，可修改配置文件（例如 `my.cnf` 或 `my.ini`），重启后生效：

{% highlight ini %}
[mysqld]
sql_mode = STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
{% endhighlight %}

**不建议**为了绕过报错而长期关闭该模式。它保护的是查询结果的确定性；遇到报错时，优先按上面的方案改写 SQL，让"取哪一行"这件事由业务规则决定，而不是交给 MySQL 随机选择。

## 6. 小结

- `ONLY_FULL_GROUP_BY` 自 MySQL 5.7.5 起默认开启，目的是让分组结果确定、可复现；
- `SELECT` / `HAVING` / `ORDER BY` 中的列必须出现在 `GROUP BY`、被聚合，或与分组列存在函数依赖；
- 按主键或 `NOT NULL` 唯一键分组时，MySQL 可以识别函数依赖；
- 修复优先级：补全 `GROUP BY` 或使用聚合函数 > 窗口函数 / 子查询取组内特定行 > 确实不在意取值时用 `ANY_VALUE()` > 最后才考虑调整 `sql_mode`。
