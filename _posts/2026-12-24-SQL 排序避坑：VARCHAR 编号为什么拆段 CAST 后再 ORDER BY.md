---
layout: post
title:  "MySQL优化之CAST排序（实战篇）：复合编号拆段、分页兜底与动态白名单"
date:   2026-12-24 10:00:00 +0800
categories: 数据库
tags: [MySQL, CAST, ORDER BY, 分页, SQL注入, MyBatis]
seo_description: 《MySQL优化之CAST排序》实战篇：以 DOC-10~2 复合编号为场景，讲解多段 VARCHAR 编号拆段 CAST 排序，以及脏数据、分页排序键不唯一、动态排序白名单等工程避坑点。
---

配套的[原理篇《MySQL优化之CAST排序（原理篇）：索引失效与执行计划》](/数据库/2026/12/23/MySQL优化之CAST排序.html)讲了 `CAST` 为什么会破坏索引、以及生成列与函数索引等优化路径。本文是**实战篇**，聚焦更复杂的真实业务编号：形如 `DOC-10~2` 的多段字符串。

它不只是"把一列转成数字"，还牵扯三件更容易在上线后出事的事：**拆段解析、分页排序键唯一性、动态排序参数的安全边界**。

## 1. 场景复现：复合编号不是单个数字

给文档、工单、图纸设计人类可读的编号，几乎是所有业务系统都会做的事。形如 `DOC-2~1`、`DOC-10~2` 的字符串，人看着清楚，可一旦列表按编号排序，就很容易遇到两件怪事：一是 `DOC-10` 排在 `DOC-2` 前面；二是翻到第二页，第一页见过的某行又出现了。

用一个可以直接跑的例子复现：

{% highlight sql %}
CREATE TABLE demo_doc (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  doc_code VARCHAR(64) NOT NULL,
  title VARCHAR(128),
  deleted TINYINT NOT NULL DEFAULT 0,
  gmt_create DATETIME
);

INSERT INTO demo_doc (id, doc_code, title) VALUES
  (1, 'DOC-2~1',   '地基说明'),
  (2, 'DOC-10~2',  '楼板配筋'),
  (3, 'DOC-2~10',  '梁详图'),
  (4, 'DOC-100~1', '总说明'),
  (5, 'DOC-10~10', '柱配筋'),
  (6, 'DOC-2~2',   '基础详图');

SELECT id, doc_code FROM demo_doc ORDER BY doc_code DESC;
{% endhighlight %}

实际结果会是这样：

| 按数字大小直觉的降序 | `ORDER BY doc_code DESC` 的实际结果 |
| --- | --- |
| DOC-100~1 | DOC-2~2 |
| DOC-10~10 | DOC-2~10 |
| DOC-10~2 | DOC-2~1 |
| DOC-2~10 | DOC-100~1 |
| DOC-2~2 | DOC-10~10 |
| DOC-2~1 | DOC-10~2 |

字典序为什么会出现这种结果，原理篇已经展开过，这里不重复。本篇要解决的问题是：**编号里不止一段数字，而且整串还带着前缀和分隔符**。

## 2. 正确思路：先拆段，再转数字

这类编号通常有层级语义：`项目前缀 - 主号 ~ 分号`。排序语义也相应是「先比主号，主号相同再比分号」。

所以不能把整串 `DOC-10~2` 直接 `CAST` 成数字（前缀和分隔符会让它变成 0），而是先拆出各段：

{% highlight sql %}
SELECT
  id,
  doc_code,
  CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', 1) AS UNSIGNED) AS main_no,
  CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', -1) AS UNSIGNED) AS sub_no
FROM demo_doc
ORDER BY main_no DESC, sub_no DESC, doc_code DESC, id DESC;
{% endhighlight %}

三步拆解：

1. `SUBSTRING_INDEX(doc_code, '-', -1)` 取最后一个 `-` 后面的内容，去掉前缀：`DOC-10~2` → `10~2`；
2. 再套一层 `SUBSTRING_INDEX(..., '~', 1)` 和 `(..., '~', -1)`，分别拿到主号 `10`、分号 `2`；
3. `CAST(... AS UNSIGNED)` 把两段转成无符号整数，再按「主号、分号」依次排序。

结果才是 `DOC-100~1 → DOC-10~10 → DOC-10~2 → DOC-2~10 → DOC-2~2 → DOC-2~1`。

## 3. 坑 1：脏编号不会报错，只会静默排错

`CAST('abc' AS UNSIGNED)` 在 MySQL 里返回 `0` 并给出 Warning 1292（`Truncated incorrect INTEGER value`），**不是报错**。如果库里混进了一条 `DOC-ABC~1`，升序时它会排到最前面，接口却一切正常，排查起来很隐蔽。

还有一个更隐蔽的细节：`SUBSTRING_INDEX(str, delim, -1)` 在分隔符不存在时返回整串。如果 `DOC-2` 和 `DOC-2~1` 共存，那么 `DOC-2` 解析出的主号和分号都是 `2`，会被当作「分号等于主号」参与排序，未必符合预期。

可以在解析前先判断格式，把不合法的编号排到末尾：

{% highlight sql %}
SELECT id, doc_code,
  CASE
    WHEN SUBSTRING_INDEX(doc_code, '-', -1) REGEXP '^[0-9]+~[0-9]+$'
      THEN CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', 1) AS UNSIGNED)
    ELSE 999999999
  END AS main_no
FROM demo_doc
ORDER BY main_no DESC, id DESC;
{% endhighlight %}

关于脏数据清洗的必要性与 `CAST` 的告警行为，原理篇「常见注意事项」里也有说明；这里补充的是**复合编号解析特有**的缺分隔符问题。

## 4. 坑 2：排序键不唯一，翻页就会重复或漏行

假设允许同一编号存在多条记录（不同版本、不同分册），再插入一条：

{% highlight sql %}
INSERT INTO demo_doc (id, doc_code, title) VALUES (7, 'DOC-2~10', '梁详图-修订');
{% endhighlight %}

此时 `DOC-2~10` 对应 `id=3` 和 `id=7`，两者的 `(main_no, sub_no)` 完全相同。如果 `ORDER BY` 只写到 `sub_no DESC`，数据库对这两条谁先谁后**没有承诺**。而 `LIMIT 10 OFFSET 0` 和 `LIMIT 10 OFFSET 10` 是两次独立查询，只要两次返回的顺序有波动，同一行就可能在两页各出现一次，或者凭空消失一行。

修复成本几乎为零：每个排序分支末尾都追加唯一列兜底。

{% highlight sql %}
ORDER BY main_no DESC, sub_no DESC, doc_code DESC, id DESC
{% endhighlight %}

先按业务语义排，再用原编号和主键把并列值彻底定死。这也是前面示例里除了两段数字，还带着 `doc_code DESC, id DESC` 的原因。

## 5. 工程落地：动态排序参数走白名单，不走字符串拼接

很多接口会接收前端传来的排序列和排序方向，顺手写成像 `ORDER BY ${column} ${direction}` 这样的拼接。两个问题：

- **安全**：列名和方向未经约束就进入 SQL 文本，是典型的 SQL 注入入口；
- **体验**：即使做了转义，传一个不存在的列名也可能导致查询直接失败。

稳妥做法是两道闸门：第一道在业务代码里抹掉非法列，第二道在 SQL 层用固定分支枚举所有允许的组合，任何未命中的输入都回退到主键倒序。

第一道闸门（Java）：

{% highlight java %}
private static final String ALLOWED_CODE = "docCode";

if (!ALLOWED_CODE.equals(request.getSortColumn())) {
    request.setSortColumn(null); // 非法列直接抹掉，不传给 SQL 层
}
{% endhighlight %}

第二道闸门（MyBatis 的 `<choose>` 相当于「多选一」，只命中第一个满足条件的分支，都不满足走 `<otherwise>`）：

{% highlight xml %}
<!-- 可复用的排序片段：每个分支都以唯一列 id DESC 兜底 -->
<sql id="docOrderBy">
  <choose>
    <!-- 表头按编号排序：升序、降序各一支，CAST 拆段 -->
    <when test="sortColumn == 'docCode' and sortOrder == 'descend'">
      ORDER BY
        CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', 1) AS UNSIGNED) DESC,
        CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', -1) AS UNSIGNED) DESC,
        doc_code DESC, id DESC
    </when>
    <when test="sortColumn == 'docCode' and sortOrder == 'ascend'">
      ORDER BY
        CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', 1) AS UNSIGNED) ASC,
        CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', -1) AS UNSIGNED) ASC,
        doc_code ASC, id DESC
    </when>

    <!-- 表头未指定时，回退到预置排序选项 -->
    <when test="sortColumn == null or sortColumn == ''">
      <choose>
        <when test="sortType == 0">ORDER BY gmt_create DESC, id DESC</when>
        <when test="sortType == 1">ORDER BY gmt_create ASC,  id DESC</when>
        <when test="sortType == 2">ORDER BY CAST(weight AS DECIMAL(10,4)) DESC, id DESC</when>
        <otherwise>ORDER BY id DESC</otherwise>
      </choose>
    </when>

    <!-- 其余任何组合 -->
    <otherwise>ORDER BY id DESC</otherwise>
  </choose>
</sql>
{% endhighlight %}

查询里用 `<include refid="docOrderBy"/>` 引入即可。这个写法有四个好处：

1. 没有一处字符串拼接：`sortColumn`、`sortOrder`、`sortType` 只用来做条件判断，永远不会变成 SQL 文本的一部分；
2. 每列能写自己的表达式：编号要拆段 `CAST`，时间直接排，小数权重用 `DECIMAL`，不用为了统一而牺牲语义；
3. 顺手处理边界：比如希望空值始终垫底，可以在对应分支写 `ORDER BY (weight IS NULL) ASC, CAST(weight AS DECIMAL(10,4)) DESC, id DESC`，而不必在调用方到处补逻辑；
4. 改动范围可控：如果某天某种排序需要多关联一张表，也能只在对应分支里加，不影响其他排序路径。

代价是新增排序列要改代码、走发布，不像动态拼接那样「加个字段就生效」。但对后台列表来说，这个代价通常值得：排序是高频且直接暴露给用户的入口，宁可少一点灵活，也不要把 SQL 结构交给请求参数决定。

不用 MyBatis 也完全一样：后端维护一张 `Map<String, String>`，把白名单列映射到写死的 `ORDER BY` 片段，输入只用来查这张表，查不到就用默认片段。核心从来不是标签语法，而是**用户输入只做选择，不参与构造**。

还有一个联调时常见的困惑：加了白名单后，前端点白名单外的表头会静默回到 `id DESC`，不报错。把前后端允许的排序列列成同一份清单，能省掉很多「排序没生效」的沟通成本。

## 6. 目标类型要跟字段语义匹配

拆段 `CAST` 用 `UNSIGNED`，是因为主号、分号都是非负整数。换成别的字段就不能照抄。

比如权重、比例、金额这类列，历史系统里也常常用 `VARCHAR` 存，值可能是 `'10.5'`、`'0.125'`。若写成 `CAST(weight AS UNSIGNED)`，小数部分会被取整，`10.5` 和 `10.4` 会塌缩成同一个整数，小于 1 的比例甚至可能全变成 0 或 1。正确写法是转成定点小数：

{% highlight sql %}
ORDER BY CAST(weight AS DECIMAL(10, 4)) DESC, id DESC;
{% endhighlight %}

精度要按业务选：只保留两位小数用 `DECIMAL(10,2)`，允许三位小数就用 `DECIMAL(10,4)`，别让 `CAST` 再舍入一次。空值也要想清楚：MySQL 在 `DESC` 中把 `NULL` 排在最后、`ASC` 中排在最前；若希望空权重等同 0，用 `COALESCE(CAST(weight AS DECIMAL(10,4)), 0)`，并继续用 `id` 兜底并列值。

| 字段语义 | 示例值 | 裸 `ORDER BY` 的问题 | 建议目标类型 |
| --- | --- | --- | --- |
| 整数型复合编号 | DOC-10~2 | `'2' > '10'` | `UNSIGNED` |
| 小数型权重、比例 | 10.5、0.125 | `'9' > '10.5'`；`UNSIGNED` 丢小数 | `DECIMAL(10,4)` 等 |
| 带单位的字符串 | `'10%'` | 转换时从 `%` 处截断并告警 | 先清洗，或入库只存数字 |

## 7. 数据量大时怎么办

在 `ORDER BY` 里对列做 `CAST`、`SUBSTRING_INDEX` 这类运算，通常没法直接利用原列索引产出有序结果，数据量一大就会出现 `filesort`。索引失效原理、`EXPLAIN ANALYZE` 验证方法以及函数索引等方案，见原理篇；这里只给复合编号最常见的落地写法。

按改造成本从低到高：

1. **先收窄再排序**：按项目、状态、时间等条件过滤后只剩几千行时，`filesort` 往往可以接受；
2. **生成列 + 索引**：把解析结果作为生成列落下来，写入时算一次，查询时直接走索引顺序；
3. **写入时拆成独立数值列**：编号生成时顺手把主号、分号写进 `main_no`、`sub_no` 两列，最彻底，但要处理存量数据回填。

方案二的配置示例：

{% highlight sql %}
ALTER TABLE demo_doc
  ADD COLUMN main_no INT GENERATED ALWAYS AS (
    CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', 1) AS UNSIGNED)
  ) STORED,
  ADD COLUMN sub_no INT GENERATED ALWAYS AS (
    CAST(SUBSTRING_INDEX(SUBSTRING_INDEX(doc_code, '-', -1), '~', -1) AS UNSIGNED)
  ) STORED,
  ADD INDEX idx_doc_sort (deleted, main_no, sub_no, id);
{% endhighlight %}

从根上说，如果排序、范围筛选、求和都依赖编号里的数字段，把编号拆成「人类可读的字符串 + 参与计算的数值列」同时存，通常比在每条查询里反复解析字符串更省心。

## 8. 可以贴进 Code Review 的清单

- 这一列按什么语义排？字符串字典序是否符合业务预期？
- 如果编号是多段结构，是否拆段后各自转成合适的数值类型？
- 目标类型选对了吗？整数用 `UNSIGNED`，小数用 `DECIMAL`，别一概而论；
- 所有 `ORDER BY` 分支末尾是否都有唯一列（如 `id`）兜底？
- 动态排序列是否有白名单，方向是否只接受固定枚举？
- 编号缺分隔符、含非数字字符、为 `NULL` 时，排序结果是否仍可接受？
- 结果集变大后，是否需要生成列或独立数值列来避免每次查询都重新解析？

## 写在最后

排序看着只是 `ORDER BY` 后面的一行字，真正要命的是三件事：把字符串当数字比、把不唯一的排序键用于分页、把用户输入直接拼进 SQL。拆段 `CAST` 只解决了第一件，另外两件要靠唯一列兜底和白名单一起兜住。

记住一条主线就够了：先确认每一列按什么语义排，再确认排序结果是否唯一确定，最后确认动态排序是否有边界。这三条不只适用于编号，适用于几乎所有「排序 + 分页」的列表查询。
