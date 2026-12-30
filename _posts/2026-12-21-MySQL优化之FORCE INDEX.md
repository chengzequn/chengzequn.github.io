---
layout: post
title:  "MySQL优化器提示：表顺序与索引选择（FORCE INDEX 与 STRAIGHT_JOIN）"
date:   2026-12-21 10:00:00 +0800
categories: 数据库
tags: [MySQL, FORCE INDEX, STRAIGHT_JOIN, 执行计划, SQL优化]
seo_description: 合并讲解 MySQL 两类常用优化器提示：用 STRAIGHT_JOIN 控制多表连接顺序，用 FORCE INDEX 干预索引选择，并给出排查顺序、8.0 提示替代方案与使用风险。
---

多表查询的成本由两件事共同决定：**先读哪张表**（连接顺序）和**每张表怎么读**（访问路径）。MySQL 优化器通常能自动选对，但当统计信息偏差或数据分布特殊时，也会选错。

`STRAIGHT_JOIN` 与 `FORCE INDEX` 分别对应这两个维度：前者管表顺序，后者管索引选择。本文把两者放在一起讲，便于对照选型，避免同时滥用。

## 1. 两个维度，两类提示

| 维度 | 提示 | 约束对象 | 典型症状 |
| --- | --- | --- | --- |
| 表顺序 | `STRAIGHT_JOIN` | 哪张表当驱动表、连接先后 | 优化器从大表驱动，外层迭代过多 |
| 访问路径 | `FORCE INDEX` | 单张表使用哪些索引 | 该走的索引不走，出现全表扫描或 `filesort` |

两者的结果集都与不加提示时一致（内连接语义），改变的只是执行计划。因此它们不是「修复 SQL 正确性」的手段，而是「纠正成本估算」的临时工具。

## 2. 优化器为什么会选错

MySQL 依赖索引基数（cardinality）等统计信息估算行数，常见失准原因包括：

- 大量写入后未及时执行 `ANALYZE TABLE`，统计信息过期；
- 列上数据倾斜严重，平均值掩盖了具体条件的低选择性；
- 多列条件之间存在相关性，单列统计无法反映联合过滤后的真实行数；
- 多表连接组合较多，优化器在有限搜索深度内选到了局部较优解。

理解这一点很重要：提示只是绕过估算，并没有修复估算本身。数据分布一变，原先正确的提示也可能变成负优化。

### 2.1 典型例子：EXISTS 被改写成物化半连接

假设 `demo_user` 中某部门只有几百人，`demo_access_log` 有上千万条日志，并建有 `(user_code, deleted, access_date)` 索引：

{% highlight sql %}
CREATE TABLE demo_user (
  user_code VARCHAR(32) PRIMARY KEY,
  dept_id INT NOT NULL,
  deleted TINYINT NOT NULL DEFAULT 0
);

CREATE TABLE demo_access_log (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_code VARCHAR(32) NOT NULL,
  access_date DATE NOT NULL,
  deleted TINYINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_log_user_date ON demo_access_log (user_code, deleted, access_date);

SELECT COUNT(*) AS logged_users
FROM demo_user u
WHERE u.deleted = 0
  AND u.dept_id = 10
  AND EXISTS (
    SELECT 1
    FROM demo_access_log a
    WHERE a.user_code = u.user_code
      AND a.deleted = 0
      AND a.access_date >= '2026-12-01'
  );
{% endhighlight %}

按直觉，这条 SQL 应该「先筛出几百个部门用户，再逐个按索引点查日志」。但 MySQL 8.0 可能把 `EXISTS` 去关联化（decorrelation），改写成半连接（semi-join）并选择物化策略：先扫描访问日志，把符合条件的用户去重物化成临时表，再与用户表匹配。执行计划里就会出现对日志表的大范围 `index` 扫描和 `Using temporary`，耗时随日志总量增长。

用 `EXPLAIN`（或 MySQL 8.0.18+ 的 `EXPLAIN FORMAT=TREE`）确认驱动表、访问类型、预估扫描行数与 `Using temporary`；先试着把「小结果集先确定」显式写进 SQL（例如用 CTE 限定部门用户），仍选不对才考虑后文的提示。

## 3. STRAIGHT_JOIN：控制表顺序

`STRAIGHT_JOIN` 告诉优化器「先读左表，再读右表」，有两种写法。

### 3.1 作为连接运算符

{% highlight sql %}
SELECT o.id, o.amount, u.name
FROM users AS u
STRAIGHT_JOIN orders AS o ON o.user_id = u.id
WHERE u.status = 'VIP';
{% endhighlight %}

结果与 `INNER JOIN` 完全相同，区别是执行时一定由 `u` 驱动、`o` 被驱动。这种形式只约束相邻两张表，粒度更细。

### 3.2 作为 SELECT 修饰符

{% highlight sql %}
SELECT STRAIGHT_JOIN o.id, o.amount, u.name
FROM users AS u
JOIN orders AS o ON o.user_id = u.id
JOIN payments AS p ON p.order_id = o.id
WHERE u.status = 'VIP';
{% endhighlight %}

写在 `SELECT` 后时，整个 `FROM` 列表严格按书写顺序连接。调整表的位置就会改变执行计划，维护时要格外留意。

> `STRAIGHT_JOIN` 是内连接语义；`LEFT JOIN` / `RIGHT JOIN` 本身已有顺序约束，通常不需要它。

### 3.3 典型场景（执行计划示意）

假设 `orders` 上千万行、`users` 几十万行，`orders.user_id` 有索引 `idx_user_id`。查 VIP 用户的订单时，若优化器误判 `u.status = 'VIP'` 命中很多行，可能从 `orders` 驱动：

{% highlight text %}
table   type    key           rows       Extra
o       ALL     NULL          ~10000000  Using where
u       eq_ref  PRIMARY       1          Using where
{% endhighlight %}

> 上述执行计划为**结构示意**，行数为说明原理而设，并非某次实测输出；请以自己环境 `EXPLAIN ANALYZE` 的实际结果为准。

换成 `STRAIGHT_JOIN` 强制先过滤 `users` 后，变为 `u` 驱动、`o` 走 `idx_user_id`：

{% highlight text %}
table   type    key           rows      Extra
u       ref     idx_status    ~500      Using index condition
o       ref     idx_user_id   ~20       NULL
{% endhighlight %}

外层迭代从千万级降到几百次，每次通过索引定位，代价显著下降。

## 4. FORCE INDEX：控制索引选择

即使表顺序对了，单张表仍可能在「走索引」和「全表扫描」之间选错。

### 4.1 语义与三种索引提示

`FORCE INDEX` 写在表名后：

{% highlight sql %}
SELECT o.id, o.amount
FROM orders AS o FORCE INDEX (idx_user_created)
WHERE o.user_id = 1001
  AND o.created_at >= '2026-01-01'
ORDER BY o.created_at DESC
LIMIT 20;
{% endhighlight %}

它只让优化器考虑括号中列出的索引，并把全表扫描的成本估得非常高；若列出的索引对当前条件完全不可用，仍会退化为全表扫描。它不是能强行让任意索引生效的魔法开关。

| 提示 | 作用 |
| --- | --- |
| `USE INDEX (...)` | 只考虑列出的索引，但仍按成本在索引与全表扫描间选择 |
| `FORCE INDEX (...)` | 只考虑列出的索引，且认为全表扫描很昂贵，优先走索引 |
| `IGNORE INDEX (...)` | 排除列出的索引，让优化器不要考虑它们 |

有时优化器只是偏爱某个坏索引，用 `IGNORE INDEX` 把它排除掉，比 `FORCE INDEX` 指定唯一索引更稳妥。

### 4.2 按用途限定作用范围

{% highlight sql %}
-- 仅用于 JOIN 查找匹配行
SELECT *
FROM orders AS o FORCE INDEX FOR JOIN (idx_user_id)
JOIN users AS u ON u.id = o.user_id;

-- 仅用于 ORDER BY
SELECT *
FROM orders FORCE INDEX FOR ORDER BY (idx_created_at)
ORDER BY created_at DESC
LIMIT 20;

-- 同时限定 ORDER BY 与 GROUP BY
SELECT user_id, COUNT(*)
FROM orders FORCE INDEX FOR ORDER BY FOR GROUP BY (idx_user_created)
GROUP BY user_id
ORDER BY user_id;
{% endhighlight %}

可选范围为 `FOR JOIN`、`FOR ORDER BY`、`FOR GROUP BY`；不写范围时对该表所有访问路径生效。例如只想让排序走 `idx_created_at`、不影响 `WHERE` 的索引选择，就适合加范围。

### 4.3 典型场景（执行计划示意）

`orders` 建有联合索引 `idx_user_created (user_id, created_at)` 和 `idx_status (status)`。若统计信息过期，优化器可能选 `idx_status` 并额外做 `filesort`：

{% highlight text %}
table   type   key          rows       Extra
orders  ref    idx_status   ~500000    Using where; Using filesort
{% endhighlight %}

> 上述执行计划为**结构示意**，行数为说明原理而设，并非某次实测输出。

理想路径是按 `user_id` 定位后利用 `created_at` 的索引有序性直接倒序取 20 条：

{% highlight text %}
table   type   key               rows    Extra
orders  range  idx_user_created  ~120    Using index condition
{% endhighlight %}

加 `FORCE INDEX (idx_user_created)` 可把优化器拉回这条路径；但更根本的做法是先刷新统计信息，或把索引设计成更贴合查询的覆盖索引。

## 5. 用提示之前，先按这个顺序排查

两类提示都应该放在排查流程的末尾，而不是第一反应：

1. **刷新统计信息**：`ANALYZE TABLE users, orders;` 很多「优化器突然变笨」到这一步就恢复了；
2. **确认条件本身能走索引**：对索引列用函数（`DATE(created_at) = ...`）、不满足联合索引最左前缀、或把 VARCHAR 索引列与数字比较（`WHERE doc_code = 1001`，列被隐式转成数值），都会让索引失效，加提示也救不回来。注意反方向——`BIGINT` 列传 `'1001'` 通常仍可用索引，但建议保持类型一致；
3. **检查索引设计**：被驱动表连接列、驱动表过滤列、排序字段是否有合适索引，必要时补覆盖索引；
4. **用 `EXPLAIN ANALYZE` 对比真实开销**：看实际耗时、实际扫描行数，以及 `Using temporary` / `Using filesort` 是否消失；
5. **再考虑提示**：仅在实测确认收益后，选择最小范围的提示（加 `FOR ...` 范围、或优先 `IGNORE INDEX` / `USE INDEX`）。

### 更温和的替代方案

MySQL 8.0 的优化器提示粒度更细，可与「表级提示」二选一，不建议混用：

{% highlight sql %}
-- 控制多表连接顺序，对应 STRAIGHT_JOIN 的局部替代
SELECT /*+ JOIN_ORDER(u, o) */ o.id, o.amount, u.name
FROM users AS u
JOIN orders AS o ON o.user_id = u.id
WHERE u.status = 'VIP';

-- 控制排序可用索引，对应 FORCE INDEX FOR ORDER BY
SELECT /*+ ORDER_INDEX(o idx_created_at) */
  o.id, o.created_at
FROM orders AS o
ORDER BY o.created_at DESC
LIMIT 20;
{% endhighlight %}

其中 `JOIN_INDEX`、`GROUP_INDEX`、`ORDER_INDEX` 分别对应 `FORCE INDEX FOR JOIN` / `FOR GROUP BY` / `FOR ORDER BY`，`INDEX` / `NO_INDEX` 对应 `USE INDEX` / `IGNORE INDEX`。

## 6. 使用风险

- **数据分布变化后失效**：今天 VIP 用户少，明天做活动变成几百万，硬编码的顺序或索引会瞬间变成负优化；
- **掩盖根因**：统计信息过期、索引缺失、条件写法破坏索引等问题被提示临时盖住，后续更容易复发；
- **与 DDL 强耦合**：索引提示写死了索引名，删改索引会直接报错 `Key 'xxx' doesn't exist in table 'xxx'`；`SELECT STRAIGHT_JOIN` 写死后，调整 `FROM` 中表的位置也会无意改变计划；
- **叠加更难预测**：一个管访问路径、一个管表顺序，两者同时使用会让执行计划更难维护，每次变更都应重新 `EXPLAIN ANALYZE`；
- **升级版本后需复评**：新版本成本模型改进后，硬编码提示可能已无必要。

建议在 SQL 注释里写明加提示的原因、验证日期和对照数据，便于日后复盘与移除。

## 7. 小结

- 表顺序用 `STRAIGHT_JOIN`，索引选择用 `FORCE INDEX`，二者语义等价、只改执行计划，不改结果；
- `STRAIGHT_JOIN` 作连接运算符只约束一对表，作 `SELECT` 修饰符约束整个 `FROM` 列表；
- `FORCE INDEX` 与 `USE INDEX` 的差别在于对全表扫描成本的惩罚，`FOR JOIN` / `FOR ORDER BY` / `FOR GROUP BY` 可缩小作用范围；
- 排查顺序：统计信息 → 条件可索引性 → 索引设计 → `EXPLAIN ANALYZE` → 最小范围提示；
- 提示是纠偏手段而非优化银弹，随数据量与分布变化要定期复盘；`ORDER BY CAST` 类排序优化见 [《MySQL优化之CAST排序（原理篇）：索引失效与执行计划》](/数据库/2026/12/23/MySQL优化之CAST排序.html)。
