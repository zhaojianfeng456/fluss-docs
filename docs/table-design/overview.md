<!-- Source: https://fluss.apache.org/docs/table-design/overview/ -->

# 表概览

Fluss 表将强类型 Schema 与行的存储、分布、更新和保留规则结合在一起。这些选择决定了应用程序如何写入数据、读取端如何访问数据，以及工作负载如何使用集群资源。

本概览介绍表的逻辑结构和物理结构，并说明在创建表之前需要做出的设计决策。有关实现该模型的服务端和存储服务，请参阅 [Fluss 架构](https://fluss.apache.org/docs/concepts/architecture/)。

## 从访问模式入手

首先考虑应用程序需要保留的数据以及消费者要执行的操作。

| 设计问题 | Fluss 机制 |
| --- | --- |
| 在保留窗口内，每条事件是否都必须保持可独立读取？ | 日志表（Log Table）存储追加写入的记录，而不会替换先前的行。 |
| 应用程序是否需要更新某个实体并查询其当前状态？ | 主键表（Primary Key Table）按键维护行状态并记录其变更。 |
| 数据是否应按组（例如按日期）进行管理或过滤？ | 分区列将行组织到独立管理的分区中。 |
| 读写操作应如何共享集群容量？ | 分桶数和分桶键控制数据分布和并行度。 |
| 当同一个键再次出现时，应以哪次更新为准？ | 主键表的合并引擎定义了写入数据如何与已存储状态进行合并。 |
| 当前状态和变更历史需要保留多长时间？ | 日志 TTL、KV TTL 和分区保留策略控制不同的数据生命周期。 |

这些决策彼此相关。例如，按日期对主键表进行分区也会使该日期成为行标识的一部分；保留一个月的当前行并不会自动保留一个月的变更历史。

## 数据库（Database）

**数据库（Database）**是包含表的命名空间。表由其数据库名和表名共同标识，例如 `commerce.orders`。应用程序可以使用数据库对相关数据集进行分组，同时为每张表独立配置 Schema、数据分布和保留策略。

原生客户端 API 提供了数据库和表的管理能力。在 Flink SQL 中，Fluss Catalog 通过 SQL 暴露这些对象。本页中的示例假设已配置并选中了 Fluss Catalog；有关设置方法，请参阅 [Flink DDL](https://fluss.apache.org/docs/engine-flink/ddl/)。

**Flink SQL**

```sql
CREATE DATABASE commerce;
USE commerce;
```

## 表（Table）

**表（Table）**定义了带名称和类型的列，以及可选的主键、分区键、分桶键和表属性。是否定义主键决定了表的类型。

| 属性 | 日志表 | 主键表 |
| --- | --- | --- |
| 行标识 | 每次追加写入都会创建一条新记录。 | 主键标识要插入、更新或删除的行。 |
| 写入方式 | 仅支持追加（Append-only）。 | 支持 Upsert 和 Delete，受所选合并引擎的限制。 |
| 重复值 | 重复记录保留为独立的追加记录。 | 对已有键的写入通过合并引擎进行处理。 |
| 典型读取方式 | 流式消费以及按分桶 Offset 回放。 | 按键点查（Lookup）、支持的快照扫描和变更消费。 |
| 存储结构 | 有序日志。 | 当前键值状态以及有序变更日志。 |
| 典型用途 | 事件流、活动流和接入日志。 | 实体状态、维表参考数据和持续维护的计算结果。 |

### 日志表

当记录代表需要保持可单独消费的事件时，应选择日志表。例如，即使 `order_created` 事件和随后的 `order_shipped` 事件指向同一个订单，它们也可以同时保留在日志中。重复的 `event_id` 本身不会对记录进行去重。

日志读取端通过每个分桶内的 Offset 跟踪消费进度。单个分桶内的记录是有序的，但跨分桶之间不存在全局单一顺序。当相关事件需要路由到同一个分桶时，请定义合适的哈希分桶键。

有关写入行为、日志消费、压缩和列裁剪读取的更多信息，请参阅 [日志表](https://fluss.apache.org/docs/table-design/table-types/log-table/)。

### 主键表

当一行数据代表某个实体的当前状态（例如订单或用户画像）时，应选择主键表。对已存在键执行 Upsert 会根据合并引擎更新其状态。默认合并引擎保留最后写入的行；其他合并引擎支持不同的更新规则。

主键表还会向下游处理暴露数据变更。为每个键保留一条当前行并不意味着无需规划 Changelog 保留策略——消费落后的下游或需要回放数据的消费者仍然依赖 Changelog 保留时间。

全主键点查可检索匹配的行。受支持的客户端和连接器还提供快照扫描和前缀点查（Prefix Lookup），但对键顺序和分桶键有一定约束。有关可用操作，请参阅 [主键表](https://fluss.apache.org/docs/table-design/table-types/pk-table/) 和 [客户端支持矩阵](https://fluss.apache.org/docs/apis/client-support-matrix/)。

## Schema 与键设计

请根据应用程序交互的数据值选择合适的列类型，包括数值精度、时间戳语义和可空性。例如，对金额字段使用合适的 `DECIMAL` 精度与标度，并在各写入端之间保持一致的时间戳解释。有关类型可用性和类型映射，请参阅 [数据类型](https://fluss.apache.org/docs/table-design/data-types/) 和客户端支持矩阵。

三种键分别承担不同用途：

| 键类型 | 用途 | 主键表约束 |
| --- | --- | --- |
| 主键（Primary Key） | 定义行标识以及更新和点查的目标。 | 必须包含所有分区列。 |
| 分区键（Partition Key） | 选择包含该行的分区。 | 必须是主键的子集。 |
| 分桶键（Bucket Key） | 将行哈希到所属表或分区内的某个分桶。 | 必须是主键去除分区列后的子集。 |

对于主键表，默认分桶键是主键去除分区列后的列集合。无论哪种表类型，显式指定的分桶键都不能包含分区列。

请选择与应用程序实体标识模型相匹配的稳定主键。如果一个订单在其整个生命周期中只应有一条当前行，那么以 `order_id` 为主键的非分区表可能更合适。反之，如果表按 `order_date` 分区并以 `(order_date, order_id)` 为主键，则不同日期上的相同订单 ID 会被视为不同的键。写入新键不会删除旧键下存储的行。

### Schema 演化（Schema Evolution）

Fluss 支持在现有 Schema 末尾添加可空列，而无需重写已存储的数据。已有行对于新增列没有存储值，在读取时这些字段会返回 `NULL`。Schema 变更存在一定限制，因此请在建表时规划好键和必填字段，并在演化表之前参阅 [添加列](https://fluss.apache.org/docs/engine-flink/ddl/#add-columns)。

对于启用了数据湖集成的表，Schema 演化还必须受所选数据湖格式的支持。请通过 Fluss 执行受支持的 Schema 变更，以保持托管的数据湖 Schema 与 Fluss 表一致。

## 表数据组织结构

逻辑层级结构为：数据库包含表，表包含可选的分区以及一个或多个分桶。Tablet 是用于服务每个分桶的物理存储结构。

### 分区（Partition）

**分区**按分区列中的唯一值或值组合对行进行分组。例如，按 `event_date` 分区的表会将每天的记录存储在独立的分区中。受支持的读取端可以利用分区过滤来缩小扫描的数据范围，运维人员也可以按整个分区管理数据保留。

两种表类型均支持分区。Fluss 提供手动分区管理、基于时间的自动分区管理，以及在写入遇到新分区值时由客户端触发的动态创建分区。这些机制可以共存，但其配置方式和客户端支持情况有所不同。

请选择与过滤需求和生命周期需求相匹配的分区列。基数过高（包含大量不同值）的列会产生大量分区，而每个分区都有自己的分桶和相应的存储开销。分桶已为每个分区内提供了并行度，因此分区无需与单个服务器或单个写入端一一对应。

有关创建策略、多列分区和历史分区访问，请参阅 [分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)。

### 分桶（Bucket）

**分桶**将表或分区划分为存储放置、副本复制和处理并行度的基本单元。`bucket.num` 属性控制分桶数量。多个分桶可以位于同一个 TabletServer 上，其副本也可以随着集群变化重新分配。

对于主键表，哈希分桶确保对同一键的操作始终路由到同一个分桶。日志表默认使用粘性分配（Sticky Assignment）以将记录聚合成批，同时也支持轮询（Round-Robin）或哈希（Hash）分配。

请选择具有足够多不同值的分桶键以均匀分布工作负载。基于严重倾斜的值进行哈希会将流量集中到单个分桶中，即使配置了大量分桶也是如此。增加 TabletServer 无法将单个热点键拆分到多台服务器上。

分桶数需要在并行度与额外副本、文件和存储实例的开销之间取得平衡。在分区表中，每个分区在创建时会固化当时配置的分桶数。修改 `bucket.num` 仅对未来创建的分区（包括动态创建的分区）生效；已存在和已预创建的分区会保留其原有分桶数。该操作不会重新分布已有记录。

有关分配策略以及修改分桶数的规则，请参阅 [分桶](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/)。

### LogTablet

每个分桶都拥有日志存储。**LogTablet** 保存日志表的追加记录或主键表的变更记录。它由包含数据文件和索引的日志分段（Log Segment）组成，支持按 Offset 和时间戳定位记录。

分桶的日志可以在多个 TabletServer 之间进行复制。较旧的分段还可以上传到远程存储，并在配置的保留期内保持可读。对于主键表，日志同时用于变更消费和键值状态恢复。

### KvTablet

**KvTablet** 在嵌入式 RocksDB 实例中维护主键分桶的当前状态。分桶 Leader 在托管其日志的同时托管该状态，并对外提供基于键的操作服务。

Follower 副本仅复制日志，而不维护等价的实时 KvTablet。恢复时通常会先加载远程键值快照，再回放随后的日志记录。有关复制与恢复的详细说明，请参阅 [架构指南](https://fluss.apache.org/docs/concepts/architecture/#replication-and-recovery)。

## 更新与变更语义

主键定义了哪些行彼此相关；**合并引擎（Merge Engine）**定义了当该键再次收到写入时应如何处理。

| 合并引擎 | 行为 | 示例用途 |
| --- | --- | --- |
| [默认（LastRow）](https://fluss.apache.org/docs/table-design/merge-engines/default/) | 应用最新写入；配置后支持部分列更新。 | 订单或用户画像的当前状态。 |
| [FirstRow](https://fluss.apache.org/docs/table-design/merge-engines/first-row/) | 保留每个键的第一条记录。 | 对重复的事件标识进行去重。 |
| [Versioned](https://fluss.apache.org/docs/table-design/merge-engines/versioned/) | 使用版本列，仅接受版本号大于或等于已存储版本的记录。 | 处理乱序到达的实体更新。 |
| [Aggregation](https://fluss.apache.org/docs/table-design/merge-engines/aggregation/) | 使用按列配置的聚合函数合并数据值。 | 维护计数器或聚合结果。 |

各合并引擎在删除、部分列更新和 Changelog 支持方面存在差异。请根据文档化的语义进行选择，尤其是在消费上游变更事件时。默认的最后写入覆盖行为遵循写入处理顺序，不会自动选择最大的事件时间戳。

**Changelog 镜像（Changelog Image）**是独立于合并引擎和存储格式的另一项选择。默认的 `FULL` 镜像在更新时同时包含更新前（update-before）和更新后（update-after）记录。`WAL` 模式省略更新前记录，这会影响需要前值的消费者。在针对点查或写入性能调优表之前，请先确认下游对 Changelog 的需求。

[虚拟表](https://fluss.apache.org/docs/table-design/virtual-tables/) 通过诸如 `orders$changelog` 以及（仅主键表）`orders$binlog` 之类的表名暴露变更记录。它们直接读取 Fluss 中保留的日志；数据湖快照不会为这些接口重建已过期的变更历史。

## 保留策略与存储布局

请分别规划当前状态、回放历史和分区的生命周期。

| 机制 | 控制内容 | 设计影响 |
| --- | --- | --- |
| `table.log.ttl` | 日志表记录或主键表 Changelog 的保留时间。 | 需覆盖消费者延迟、重启时间和所需的回放历史。 |
| `table.log.local-ttl` 与 `table.log.tiered.local-segments` | 日志上传到远程存储后，本地日志副本的清理策略。 | 本地保留决定热工作集大小；远程日志可保留更长时间以供读取。 |
| `table.kv.ttl` | 主键表中单行数据的过期时间。 | 当前状态可以与 Changelog 拥有不同的生命周期。 |
| 自动分区保留 | 整个时间分区的过期策略。 | 已过期分区中的所有数据均受该生命周期约束，不受更长的行 TTL 或日志 TTL 影响。 |

过期与清理均异步执行。KV TTL 清理不会向 Changelog 发送删除事件，因此下游消费者不应依赖它来接收行删除通知。本地日志清理还具有独立的时间策略和分段数策略；仅设置本地 TTL 并不能保证每条记录在该时长内都保留在本地。有关完整行为和配置约束，请参阅 [数据保留与 TTL](https://fluss.apache.org/docs/table-design/data-distribution/ttl/)。

日志格式是另一项独立设置。默认的 `ARROW` 采用列式布局，支持选择性列读取。`COMPACTED` 采用行式编码。格式控制数据的物理表示，而表类型和合并引擎控制行语义。特别地，选择 `COMPACTED` 并不会使日志表按键去重。有关权衡取舍和支持的组合，请参阅 [数据格式](https://fluss.apache.org/docs/table-design/data-formats/)。

数据湖分层存储（Lakehouse Tiering）可以维护一份额外的数据表示以支持历史访问。其保留策略、新鲜度和 Schema 规则取决于所选的数据湖集成。在为流式读取和数据湖读取共同设计表时，请参阅 [Lakestream 概览](https://fluss.apache.org/docs/streaming-lakehouse/overview/)。

## 表设计示例

以下示例使用 Flink SQL，并在前文创建的 `commerce` 数据库中执行。示例中的分桶数仅作配置演示，实际使用时请根据工作负载和集群规模合理规划。

### 按日期分区的订单事件表

仅追加表保留每条独立的订单事件，按日期分组以便进行生命周期管理，并按订单 ID 进行哈希分桶，使同一天内同一订单的相关事件路由到同一个分桶。

**Flink SQL**

```sql
CREATE TABLE order_events (
    event_date STRING,
    event_id STRING,
    order_id BIGINT,
    event_type STRING,
    event_time TIMESTAMP(3)
) PARTITIONED BY (event_date)
WITH (
    'bucket.num' = '8',
    'bucket.key' = 'order_id',
    'table.log.ttl' = '7 d'
);

ALTER TABLE order_events ADD PARTITION (event_date = '2026-10-05');
```

该表没有主键，因此两次追加相同的 `event_id` 会保留为两条独立记录。按 `order_id` 哈希仅在单个日期分区内提供分桶局部有序性，不保证跨日期的顺序。此处演示的手动添加分区不会启用自动分区过期。

### 订单当前状态表

非分区主键表为每个订单维护一条当前行，支持按订单 ID 点查，并独立保留一定时间窗口内的变更历史。

**Flink SQL**

```sql
CREATE TABLE orders (
    order_id BIGINT,
    customer_id BIGINT,
    status STRING,
    total_amount DECIMAL(18, 2),
    updated_at TIMESTAMP(3),
    PRIMARY KEY (order_id) NOT ENFORCED
) WITH (
    'bucket.num' = '8',
    'table.log.ttl' = '7 d'
);
```

默认分桶键为 `order_id`，默认合并引擎对每个订单应用最新写入。`NOT ENFORCED` 子句是 Flink 主键声明语法的一部分；Fluss 仍会使用该主键维护行状态。日志过期只会清理旧的变更历史，而不会使当前行过期。除非显式配置了相应的合并引擎，否则 `updated_at` 列不会控制合并顺序。

## 继续设计您的表

在创建生产表之前，请确认行标识与更新规则，估算分区数和分桶数，并为当前状态和回放历史分别定义保留策略。同时确认所选客户端或计算引擎支持所需的读写操作、数据类型和数据湖特性。

您可以使用 [Flink DDL](https://fluss.apache.org/docs/engine-flink/ddl/)、[Spark DDL](https://fluss.apache.org/docs/engine-spark/ddl/) 或 [Java 客户端](https://fluss.apache.org/docs/apis/java/) 来创建和演化表。有关各项设计决策背后的详细约束，请参阅 [表类型](https://fluss.apache.org/docs/table-design/table-types/pk-table/)、[分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)、[分桶](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/)、[合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/) 和 [数据保留](https://fluss.apache.org/docs/table-design/data-distribution/ttl/) 等详细章节。
