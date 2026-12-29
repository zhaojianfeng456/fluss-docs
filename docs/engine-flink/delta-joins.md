<!-- Source: https://fluss.apache.org/docs/engine-flink/delta-joins/ -->

# Flink Delta Join

从 **Apache Flink 2.1** 开始，引入了一个名为 [Delta Join](https://cwiki.apache.org/confluence/display/FLINK/FLIP-486%3A+Introduce+A+New+DeltaJoin) 的新算子。与传统的流式 Join 相比，Delta Join 算子显著减少了执行期间需要维护的状态量。这一改进有助于缓解与大状态相关的多个常见问题，包括：

- 过高的计算资源与存储消耗
- 较长的 Checkpoint 耗时
- 故障或重启后的恢复时间过长
- 变更作业逻辑后沉重的状态冷启动（bootstrap）开销

从 **Apache Fluss 0.8** 开始，运行在 **Flink 2.1 或更高版本** 上的流式 Join 作业在适用情况下将自动优化为 **Delta Join**。该优化在查询规划阶段透明进行，无需手动配置。

## Delta Join 的工作原理

Flink 中的传统流式 Join 需要将两个输入侧的数据完全保存在状态中，以跨流匹配记录。相比之下，Delta Join 使用**索引键查找机制（index-key lookup mechanism）**，将从状态中查询数据的行为转化为直接从 Fluss 源表查询数据，从而避免了在 Fluss 源表和状态中重复存储相同的数据。这大幅缩小了状态规模，并提升了许多流式分析和数据补全工作负载的性能。![Delta Join](https://fluss.apache.org/assets/images/delta_join_light-37603b72e19f10ad7d733d585c26dc2b.png)![Delta Join](https://fluss.apache.org/assets/images/delta_join-f26e077eb2ffc71ae71a3962586a1710.png)

## 示例：Flink 2.1 中的 Delta Join

以下示例演示了 Flink 2.1 支持的一个 Delta Join 查询。

#### 创建源表和结果表

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

**Flink SQL**

```sql
CREATE DATABASE my_db;
```

**Flink SQL**

```sql
USE my_db;
```

#### 创建左源表

**Flink SQL**

```sql
CREATE TABLE `fluss_catalog`.`my_db`.`left_src` (
  `city_id` INT NOT NULL,
  `order_id` INT NOT NULL,
  `content` VARCHAR NOT NULL,
  PRIMARY KEY (city_id, order_id) NOT ENFORCED
) WITH (
    -- 前缀键
    'bucket.key' = 'city_id',
    -- 在 Flink 2.1 中，Delta Join 仅支持 append-only 源表
    'table.merge-engine' = 'first_row'
);
```

#### 创建右源表

**Flink SQL**

```sql
CREATE TABLE `fluss_catalog`.`my_db`.`right_src` (
  `city_id` INT NOT NULL,
  `city_name` VARCHAR NOT NULL,
  PRIMARY KEY (city_id) NOT ENFORCED
) WITH (
    -- 在 Flink 2.1 中，Delta Join 仅支持 append-only 源表
    'table.merge-engine' = 'first_row'
);
```

#### 创建结果表

**Flink SQL**

```sql
CREATE TABLE `fluss_catalog`.`my_db`.`snk` (
    `city_id` INT NOT NULL,
    `order_id` INT NOT NULL,
    `content` VARCHAR NOT NULL,
    `city_name` VARCHAR NOT NULL,
    PRIMARY KEY (city_id, order_id) NOT ENFORCED
);
```

#### 查看 Join 查询的执行计划（EXPLAIN）

**Flink SQL**

```sql
EXPLAIN 
INSERT INTO `fluss_catalog`.`my_db`.`snk`
SELECT T1.`city_id`, T1.`order_id`, T1.`content`, T2.`city_name` 
FROM `fluss_catalog`.`my_db`.`left_src` T1
Join `fluss_catalog`.`my_db`.`right_src` T2
ON T1.`city_id` = T2.`city_id`;
```

如果打印的执行计划包含如下所示的 `DeltaJoin`，则表明优化器已成功将传统的流式 Join 转换为 Delta Join。

```title="flink
== Abstract Syntax Tree ==
LogicalSink(table=[fluss_catalog.my_db.snk], fields=[city_id, order_id, content, city_name])
+- LogicalProject(city_id=[$0], order_id=[$1], content=[$2], city_name=[$4])
   +- LogicalJoin(condition=[=($0, $3)], joinType=[inner])
      :- LogicalTableScan(table=[[fluss_catalog, my_db, left_src]])
      +- LogicalTableScan(table=[[fluss_catalog, my_db, right_src]])

== Optimized Physical Plan ==
Sink(table=[fluss_catalog.my_db.snk], fields=[city_id, order_id, content, city_name])
+- Calc(select=[city_id, order_id, content, city_name])
   +- DeltaJoin(joinType=[InnerJoin], where=[=(city_id, city_id0)], select=[city_id, order_id, content, city_id0, city_name])
      :- Exchange(distribution=[hash[city_id]])
      :  +- TableSourceScan(table=[[fluss_catalog, my_db, left_src]], fields=[city_id, order_id, content])
      +- Exchange(distribution=[hash[city_id]])
         +- TableSourceScan(table=[[fluss_catalog, my_db, right_src]], fields=[city_id, city_name])

== Optimized Execution Plan ==
Sink(table=[fluss_catalog.my_db.snk], fields=[city_id, order_id, content, city_name])
+- Calc(select=[city_id, order_id, content, city_name])
   +- DeltaJoin(joinType=[InnerJoin], where=[(city_id = city_id0)], select=[city_id, order_id, content, city_id0, city_name])
      :- Exchange(distribution=[hash[city_id]])
      :  +- TableSourceScan(table=[[fluss_catalog, my_db, left_src]], fields=[city_id, order_id, content])
      +- Exchange(distribution=[hash[city_id]])
         +- TableSourceScan(table=[[fluss_catalog, my_db, right_src]], fields=[city_id, city_name])
```

## 理解索引键（Index Keys）

Delta Join 依赖于按关联键（例如上述示例中的 `city_id`）对 Fluss 源表执行查找。这要求 Fluss 源表在关联键上定义了合适的索引，以实现高效查找。

目前，Fluss 每张表仅支持定义一个索引键，也称为**前缀键（prefix key）**。允许在任意字段上定义多个索引的通用二级索引计划在不久的将来版本中提供支持。

前缀键定义了表主键中可用于高效按键查找或索引裁剪的部分。

在 Fluss 中，选项 `'bucket.key' = 'city_id'` 指定数据按 `city_id` 进行组织（或分桶）。在执行 Delta Join 时，这使得 Flink 能够快速定位并仅读取与特定前缀键值对应的记录子集，而无需扫描或缓存整张表的状态。

例如：

- 完整主键：`(city_id, order_id)`
- 分桶键：`city_id`

这会在前缀键 `city_id` 上形成一个**索引**，使你能够按 `city_id` 执行 [前缀键查找（Prefix Key Lookup）](https://fluss.apache.org/docs/engine-flink/lookups/#prefix-lookup)。

在此配置下：

- Delta Join 算子使用前缀键（`city_id`）仅检索与每条左侧事件匹配的相关右侧记录。
- 这消除了在 Flink 状态中保存所有城市全部记录的需要，从而显著减少了状态大小。

因此，前缀键构成了 Delta Join 中高效查找的基础，使 Flink 即使在高吞吐量下也能高效扩展 Join 工作负载。

## Flink 版本支持

Delta Join 特性自 Flink 2.1 起引入并仍在持续演进，其优化能力因 Flink 版本而异。

有关最新信息，请参阅 [Delta Join Issue](https://issues.apache.org/jira/browse/FLINK-37836)。

> [!WARNING]
>
> 在 Flink ≤ 2.1.1 中存在一个已知问题（[FLINK-38399](https://issues.apache.org/jira/browse/FLINK-38399)），会导致某些查询无法被转换为 Delta Join。该问题已在 Flink 2.1.2 和 Flink 2.2 中修复。

### Flink 2.1

#### 支持的特性

- 支持将简单模式 `insert only source -> join -> upsert sink` 的双流 Join 优化为 Delta Join。

#### 限制

- 表的主键或前缀键必须包含在 Join 的等值条件中。
- Join 必须是 INNER JOIN。
- Join 的下游节点必须支持幂等更新，通常是一个 upsert sink，且其前面不应存在 `SinkUpsertMaterializer` 节点。
  - 当 sink 的主键未能完全覆盖上游的更新键（update key）时，Flink 规划器会自动插入一个 `SinkUpsertMaterializer`。
  - 你可以阅读这篇 [博客](https://www.ververica.com/blog/flink-sql-secrets-mastering-the-art-of-changelog-events) 了解有关 `SinkUpsertMaterializer` 的更多详情。
- 所有 Join 输入必须是 INSERT-ONLY 流。
  - 这也是为什么在源表 DDL 中添加了 `'table.merge-engine' = 'first_row'` 选项。
- Join 的所有上游节点都必须是 `TableSourceScan` 或 `Exchange`。

### Flink 2.2

#### 支持的特性

- Delta Join 现已支持 CDC 源表，前提是它们不产生 DELETE 消息。
  - 在源表上设置 `'table.delete.behavior' = 'IGNORE'` 或 `'DISABLE'` 以抑制删除操作。
  - 不再需要 `'table.merge-engine' = 'first_row'` 选项。
- 现已支持在源表与 Delta Join 之间进行投影（Projection）和过滤（Filter）操作。
- Delta Join 现已支持查找缓存（Lookup cache）。

#### 限制

- 表的主键或前缀键必须包含在 Join 的等值条件中。
- Join 必须是 INNER JOIN。不支持 LEFT JOIN、RIGHT JOIN 和 FULL OUTER JOIN。
- 不支持级联 Join（例如 `A JOIN B JOIN C`）。每个 Join 输入必须直接来自表源（table source）。
- Join 的下游节点必须支持幂等更新，通常是一个 upsert sink，且其前面不应存在 `SinkUpsertMaterializer` 节点。
  - 当 sink 的主键未能完全覆盖上游的更新键（update key）时，Flink 规划器会自动插入一个 `SinkUpsertMaterializer`。
  - 你可以阅读这篇 [博客](https://www.ververica.com/blog/flink-sql-secrets-mastering-the-art-of-changelog-events) 了解有关 `SinkUpsertMaterializer` 的更多详情。
- 由于 Delta Join 不支持处理 update-before 消息，因此必须确保整个流水线可以安全地丢弃 update-before 消息。这意味着在消费 CDC 流时：
  - Delta Join 中使用的关联键必须是主键的一部分。
  - Sink 的主键必须与上游的更新键相同。
  - 所有过滤条件（包括非等值 Join 条件）必须作用在 upsert key 上。
- 过滤条件、投影以及非等值 Join 条件不得包含非确定性函数（non-deterministic functions）。

### Flink 2.3

#### 支持的特性

- 现已支持级联 Delta Join（Cascaded delta joins）。查询中符合条件的 Join 节点会按照从源表到结果表的顺序依次转换为 Delta Join 节点（例如 `A JOIN B JOIN C`，链条中适用的 Join 会被一并优化）。
- 现已支持在 Delta Join 之后接 Lookup Join，允许通过维表对 Delta Join 的结果进行进一步补全。
- 现已允许在 Delta Join 与其下游算子（例如 sink）之间的投影和过滤中使用非确定性函数。

#### 限制

- 表的主键或前缀键必须包含在 Join 的等值条件中。
- Join 必须是 INNER JOIN。不支持 LEFT JOIN、RIGHT JOIN 和 FULL OUTER JOIN。
- Join 的下游节点必须支持幂等更新，通常是一个 upsert sink，且其前面不应存在 `SinkUpsertMaterializer` 节点。
  - 当 sink 的主键未能完全覆盖上游的更新键（update key）时，Flink 规划器会自动插入一个 `SinkUpsertMaterializer`。
  - 你可以阅读这篇 [博客](https://www.ververica.com/blog/flink-sql-secrets-mastering-the-art-of-changelog-events) 了解有关 `SinkUpsertMaterializer` 的更多详情。
- 由于 Delta Join 不支持处理 update-before 消息，因此必须确保整个流水线可以安全地丢弃 update-before 消息。这意味着在消费 CDC 流时：
  - Delta Join 中使用的关联键必须是 upsert key 的一部分。
  - Sink 的主键必须与上游的更新键相同。
  - 所有过滤条件（包括非等值 Join 条件）必须作用在 upsert key 上。
- 源表与 Delta Join 之间的投影或过滤中不允许使用非确定性函数。

> [!NOTE]
>
> 从 Flink 2.3 开始，“关联键必须是主键的一部分”这一要求已放宽为“关联键必须是 upsert key 的一部分”。这为在 Fluss 中定义表级 **不可变列（immutable columns）** 约束铺平了道路，未来的版本将允许通过额外列来丰富 upsert key，从而在更多场景下启用 Delta Join 优化。

## 未来规划

Fluss 和 Flink 社区正在积极合作，持续增强 Delta Join。计划中的改进包括：

- 支持更多 Join 类型，例如 LEFT JOIN 和 FULL OUTER JOIN。
- 在 Flink 2.3 引入的级联 Delta Join 之外，支持**真正的多路 Join（true multi-way joins）**。虽然 Flink 2.3 已经可以通过依次串联 Delta Join 来优化 `A JOIN B JOIN C` 模式，但真正的多路 Join 优化（即单个 Join 可以同时针对多个二级索引进行求值）仍需要 Fluss 支持在单张表上定义多个二级索引键。
- 支持更复杂的查询模式，以优化更广泛的 Join 场景。

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速开始](https://fluss.apache.org/docs/quickstart/flink/)
- [路线图](https://fluss.apache.org/roadmap/)
- [下载](https://fluss.apache.org/downloads/)
- [博客](https://fluss.apache.org/blog/)

社区

- [用户案例](https://fluss.apache.org/user-stories/)
- [GitHub](https://github.com/apache/fluss)
- [Slack](https://join.slack.com/t/apache-fluss/shared_invite/zt-473vgmvjr-cmIma~_iAA4cN02o5u2pDQ)
- [欢迎](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)

资源

- [演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [发布版本](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称以及羽毛徽标均为 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。提及的所有其他标志可能是其各自所有者的商标或注册商标。
