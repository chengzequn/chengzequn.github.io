---
layout: post
title:  "MySQL优化之CAST排序（原理篇）：索引失效与执行计划"
date:   2026-12-23 10:00:00 +0800
categories: 数据库
tags: [MySQL, CAST, ORDER BY, 索引, 执行计划, SQL优化]
seo_description: 《MySQL优化之CAST排序》原理篇：解析 ORDER BY CAST 导致 Using filesort 与索引失效的原因，结合 EXPLAIN 对比生成列、函数索引、字段类型修正等执行计划优化方案。
---

在 MySQL 调优中，经常会遇到这样的需求：某个字段为了兼容历史格式或保留前导零，被设计成了 `VARCHAR`，但业务却要按**数值大小**排序。于是 SQL 里出现了 `ORDER BY CAST(col AS UNSIGNED)`，功能对了，查询却慢了下来。

本文是**原理篇**，聚焦 `CAST` 排序为什么会破坏索引、如何结合 `EXPLAIN` 判断，以及生成列、函数索引等优化路径。如果你面对的是 `DOC-10~2` 这类多段复合编号，或还遇到分页重复、动态排序参数白名单等工程问题，请继续看配套的实战篇：[《MySQL优化之CAST排序（实战篇）：复合编号拆段、分页兜底与动态白名单》](/数据库/2026/12/24/SQL-排序避坑-VARCHAR-编号为什么拆段-CAST-后再-ORDER-BY.html)。

## 1. 问题从哪来：字典序不等于数值序

假设有商品表，`sku` 用字符串保存数字编码：

{% highlight sql %}
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  sku VARCHAR(20) NOT NULL,
  name VARCHAR(100) NOT NULL,
  created_at DATETIME NOT NULL,
  INDEX idx_sku (sku)
);

INSERT INTO products (id, sku, name, created_at) VALUES
  (1, '2',    '商品A', '2026-01-01 10:00:00'),
  (2, '10',   '商品B', '2026-01-02 10:00:00'),
  (3, '100',  '商品C', '2026-01-03 10:00:00');
{% endhighlight %}

直接按字符串排序：

{% highlight sql %}
SELECT id, sku FROM products ORDER BY sku;
{% endhighlight %}

得到的是字典序：`'10' < '100' < '2'`，并不是业务想要的数值序。于是很自然会写成：

{% highlight sql %}
SELECT id, sku, name
FROM products
ORDER BY CAST(sku AS UNSIGNED)
LIMIT 20;
{% endhighlight %}

结果正确了，但 `EXPLAIN` 通常会看到：

{% highlight text %}
table     type   key    rows        Extra
products  ALL    NULL   ~1000000    Using filesort
{% endhighlight %}

> 本文及本系列中的 `EXPLAIN` 表格均为**结构示意**，行数为说明原理而设，不代表任何具体环境的实测数字；请以自己环境跑出的 `EXPLAIN ANALYZE` 为准。

即使 `sku` 上已经有 `idx_sku`，排序也用不上它，还要做一次额外的 `filesort`。

## 2. 为什么 CAST 会让索引失效

B+Tree 索引是按**原始列值的排序规则**组织的。`idx_sku` 里存的是字符串的字典序（`'10'`、`'100'`、`'2'`），而 `CAST(sku AS UNSIGNED)` 产生的是另一套键（数字 `2`、`10`、`100`）。

优化器无法从"按字符串排好序的索引"直接推导出"按转换后的数值排好序"，所以只能：

1. 扫描表或扫描可用的过滤索引；
2. 逐行计算 `CAST(sku AS UNSIGNED)`；
3. 把结果放进排序缓冲区做 `filesort`；
4. 取前 20 条返回。

同样的道理也适用于 `WHERE` 条件：

{% highlight sql %}
-- 用不上 idx_sku 的范围定位
SELECT * FROM products WHERE CAST(sku AS UNSIGNED) = 100;
{% endhighlight %}

对索引列做 `CAST`、函数运算或隐式转换，本质上都破坏了索引列与查询条件/排序键的直接对应关系。

> 补充一点：MySQL 8.0 对 `ORDER BY ... LIMIT N` 会使用优先队列（top-N 堆）来避免全量排序，但**仍然要扫描并计算每一行的 CAST**。数据量大时，瓶颈依旧明显。

## 3. 先避坑：别用 `+ 0` 代替 CAST

有人会用隐式转换简写：

{% highlight sql %}
SELECT id, sku FROM products ORDER BY sku + 0;
{% endhighlight %}

它和 `CAST` 一样无法使用 `idx_sku`，而且语义更模糊。`sku + 0` 在遇到小数或超大整数时可能转成浮点数，带来精度风险；金额、长编号等场景尤其要小心。

相比之下，`CAST` 能明确目标类型：

{% highlight sql %}
CAST(sku AS UNSIGNED)            -- 无符号整数
CAST(sku AS SIGNED)              -- 有符号整数
CAST(sku AS DECIMAL(20, 2))      -- 定点小数，适合金额
CAST(date_str AS DATE)           -- 日期
{% endhighlight %}

注意 `CAST(... AS UNSIGNED)` 对负数或非法字符串会产生截断与告警，例如 `CAST('-1' AS UNSIGNED)` 会得到很大的无符号值。存在负数时应使用 `SIGNED`，金额类应使用 `DECIMAL` 而不是 `DOUBLE` 或 `UNSIGNED`。

## 4. 优化方案

### 4.1 最根本：让列类型回归本义

如果业务本质上就是数字编码，最干净的做法是把 `sku` 改成数值类型：

{% highlight sql %}
ALTER TABLE products MODIFY COLUMN sku BIGINT UNSIGNED NOT NULL;
{% endhighlight %}

之后直接 `ORDER BY sku` 就能走索引，也没有 `CAST` 开销。

不过改列类型通常牵涉面较广：历史脏数据（前导零、非数字字符、带单位）、ORM 映射、接口返回类型、导出格式都可能需要调整。上线前建议先做数据清洗，并通过"新增数值列 → 双写 → 回填 → 灰度切换 → 下线旧列"的方式平滑迁移。

如果业务**确实需要保留前导零**（如 `'000123'`），可以保留原 `sku`，再额外维护一个数值列用于排序，见 4.3。

### 4.2 生成列 + 索引（推荐）

MySQL 5.7 起支持生成列（Generated Column），可以让数据库自动维护一个由表达式计算出来的列，并给它建索引：

{% highlight sql %}
ALTER TABLE products
  ADD COLUMN sku_num BIGINT UNSIGNED
    GENERATED ALWAYS AS (CAST(sku AS UNSIGNED)) VIRTUAL,
  ADD INDEX idx_sku_num (sku_num);
{% endhighlight %}

`VIRTUAL` 不占实际存储空间，读取时计算；`STORED` 会把结果落盘，占用空间但读取更直接。两者都可以建二级索引，具体选择建议结合写入量与查询性能实测。

此时查询改为按生成列排序：

{% highlight sql %}
SELECT id, sku, name
FROM products
ORDER BY sku_num
LIMIT 20;
{% endhighlight %}

执行计划变为：

{% highlight text %}
table     type   key          rows    Extra
products  index  idx_sku_num  20      NULL
{% endhighlight %}

`Using filesort` 消失，MySQL 直接按 `idx_sku_num` 的顺序读取前 20 行即可返回。

### 4.3 MySQL 8.0 函数索引

MySQL 8.0.13 引入了函数索引（Functional Index），允许直接对表达式建索引：

{% highlight sql %}
CREATE INDEX idx_sku_cast ON products ((CAST(sku AS UNSIGNED)));
{% endhighlight %}

注意表达式要套在额外的括号内。建好后，原 SQL 不必改写，只要 `ORDER BY` 中的表达式与索引定义**完全一致**，就能命中：

{% highlight sql %}
EXPLAIN
SELECT id, sku, name
FROM products
ORDER BY CAST(sku AS UNSIGNED)
LIMIT 20;
{% endhighlight %}

函数索引底层其实也是隐式创建的虚拟生成列，因此同样会增加写入开销。它的好处是不用改业务 SQL 的排序写法，适合存量系统改造。

需要特别留意表达式一致性：`CAST(sku AS UNSIGNED)` 与 `CAST(sku AS SIGNED)`、`sku + 0` 都被视为不同表达式，无法互相命中；`CAST` 的目标类型长度不同也可能导致不匹配。

### 4.4 应用层预计算排序列

如果生成列或函数索引受版本限制，或者转换逻辑比较复杂（例如剥离单位、按规则补零、多字段拼接排序键），可以在应用层写入时维护一个普通列：

{% highlight sql %}
ALTER TABLE products ADD COLUMN sku_num BIGINT UNSIGNED NOT NULL DEFAULT 0;
CREATE INDEX idx_sku_num ON products (sku_num);

UPDATE products SET sku_num = CAST(sku AS UNSIGNED);
{% endhighlight %}

写入链路保证 `sku` 与 `sku_num` 同步更新，查询直接 `ORDER BY sku_num`。这种方式可控性最高，但把一致性责任交给了业务代码，需要配合双写和校验任务。

### 4.5 先缩小参与排序的数据集

如果受控数据本身不大，或者 `WHERE` 条件已经把候选行降到几千条，`filesort` 的成本可能完全可接受，不必为了消除它大动表结构。

此时候先优化过滤条件下的索引，让排序只处理必要的行：

{% highlight sql %}
SELECT id, sku, name
FROM products
WHERE created_at >= '2026-01-01'
ORDER BY CAST(sku AS UNSIGNED)
LIMIT 20;
{% endhighlight %}

给 `created_at` 建索引，减少进入排序阶段的行数，往往比硬上函数索引更简单。

## 5. 用 EXPLAIN ANALYZE 验证效果

不要只看 `Extra` 里有没有 `Using filesort`，还要对比真实耗时与实际扫描行数：

{% highlight sql %}
EXPLAIN ANALYZE
SELECT id, sku, name
FROM products
ORDER BY sku_num
LIMIT 20;
{% endhighlight %}

重点观察：

- `key` 是否命中预期索引；
- 实际扫描行数是否从全表降到接近 `LIMIT` 的数量；
- 是否仍存在 `Sort` / `Using filesort` 步骤；
- 写入侧是否因为新增索引出现明显延迟。

### 可复现的验证步骤

本文不贴伪造的实测耗时。按下面步骤在任意 MySQL 8.0 测试实例上跑一遍，就能得到你自己环境中的真实执行计划与耗时对比：

{% highlight sql %}
-- 1. 建表并造 10 万行测试数据（复用第 1 节的 products 表结构）
SET SESSION cte_max_recursion_depth = 100001;

INSERT INTO products (sku, name, created_at)
WITH RECURSIVE seq AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM seq WHERE n < 100000
)
SELECT CAST(n AS CHAR), CONCAT('商品', n), NOW() FROM seq;

ANALYZE TABLE products;

-- 2. 优化前：CAST 排序
EXPLAIN ANALYZE
SELECT id, sku, name FROM products ORDER BY CAST(sku AS UNSIGNED) LIMIT 20;

-- 3. 加生成列与索引后刷新统计信息
ALTER TABLE products
  ADD COLUMN sku_num BIGINT UNSIGNED
    GENERATED ALWAYS AS (CAST(sku AS UNSIGNED)) VIRTUAL,
  ADD INDEX idx_sku_num (sku_num);

ANALYZE TABLE products;

-- 4. 优化后：按生成列排序
EXPLAIN ANALYZE
SELECT id, sku, name FROM products ORDER BY sku_num LIMIT 20;
{% endhighlight %}

对比两次 `EXPLAIN ANALYZE` 输出中的 `actual time`、`rows` 与是否仍有 `Sort` 节点，比任何手写示意都更有说服力。

## 6. 常见注意事项

- **先清洗脏数据**：空字符串、非数字字符、带单位的值会让 `CAST` 结果为 0 或触发告警，建议在加生成列/函数索引前统一处理；
- **表达式必须一致**：函数索引和生成列匹配的是表达式本身，查询写法稍有不同就退化回 `filesort`；
- **评估写放大**：新增索引会降低插入、更新吞吐，并占用磁盘空间；
- **别把字典序问题误当数值序**：如果业务本来就要按字符串规则排序，就不要画蛇添足加 `CAST`；
- **排序规则的影响**：字符串排序还受 collation 影响，必要时可考虑 `BINARY` 或合适的大小写敏感排序规则，但这与数值排序是两回事。

## 7. 小结

- `ORDER BY CAST(col AS ...)` 会改变排序键，无法利用原列索引，通常会触发 `Using filesort`；
- `col + 0` 同样破坏索引，且存在隐式类型转换与精度风险，不如 `CAST` 语义明确；
- 优化优先级：修正列类型 > 生成列 + 索引 / 函数索引 > 应用层预计算列 > 先用过滤索引缩小排序范围；
- 完成后用 `EXPLAIN ANALYZE` 对比实际耗时和扫描行数，确认收益，并同步评估写入成本与历史数据清洗。
