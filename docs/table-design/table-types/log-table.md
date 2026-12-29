<!-- Source: https://fluss.apache.org/docs/table-design/table-types/log-table/ -->

# 日志表（Log Table）

## 基本概念

日志表（Log Table）是 Fluss 中的一种表类型，用于按数据写入顺序存储数据。日志表仅支持追加（Append）记录，不支持更新（Update）或删除（Delete）操作。通常，日志表用于以极高吞吐量存储日志数据，类似于 Apache Kafka 的典型使用场景。

在 `CREATE TABLE` 语句中不指定 `PRIMARY KEY` 子句即可创建日志表。例如，以下 Flink SQL 语句将创建一个包含 3 个分桶的日志表：

**Flink SQL**

```sql
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING,
  dt DATE
)
WITH ('bucket.num' = '3');
```

> [!NOTE]
> `bucket.num` 必须为正整数。如果未提供该值，将使用集群配置的默认值作为表的分桶数。

## 分桶分配

分桶是 Fluss 中并行度和可扩展性的基本单元。Fluss 中的单张表会被划分为多个分桶，分桶是读写操作的最小存储单元。更多详情请参阅 [分桶](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/)。

向日志表写入记录时，Fluss 会根据分桶分配策略将每条记录分配到特定分桶中。Fluss 提供 3 种分桶分配策略：

1. **粘性分桶策略（Sticky Bucket Strategy）**：默认策略。随机选择一个分桶并持续向该分桶写入，直到一个记录批次写满。在表属性中设置 `client.writer.bucket.no-key-assigner=sticky` 即可启用该策略。
2. **轮询策略（Round-Robin Strategy）**：在写入每条记录之前按轮询方式依次选择分桶。在表属性中设置 `client.writer.bucket.no-key-assigner=round_robin` 即可启用该策略。
3. **基于哈希的分桶（Hash-based Bucketing）**：如果在表属性中设置了 `bucket.key`，Fluss 将根据指定分桶键的哈希值决定记录所属的分桶，并忽略 `client.writer.bucket.no-key-assigner` 属性。例如，设置 `'bucket.key' = 'c1,c2'` 将根据 `c1` 和 `c2` 列的值分配分桶。多个列名之间用逗号分隔。

## 数据消费

Fluss 中的日志表支持实时数据消费，并在每个分桶内严格保持数据写入 Fluss 表的顺序。具体而言：

- 对于来自同一张表且同一分桶的两条记录，先写入 Fluss 表的数据会被先消费。
- 对于来自同一分区但不同分桶的两条记录，无法保证消费顺序，因为不同分桶可能会由不同的数据消费作业并发处理。

## 列裁剪（Column Pruning）

列裁剪是一种通过消除查询中不需要的列来减少从存储读取数据量的技术。Fluss 支持对日志表以及主键表的 Changelog 进行列裁剪，可通过减少存储读取量和降低网络开销显著提升查询性能。

Fluss 的独特之处在于其支持**流式读取期间的列裁剪**，这是一项独具特色且业界领先的能力。这确保即使在实时流处理场景下，也仅处理所需的列，从而最大限度降低资源消耗并提升效率。

在 Fluss 中，日志表默认采用列式格式（即 Apache Arrow）存储。该格式按列而非按行存储数据，非常适合列裁剪。当查询仅指定部分列时，Fluss 会完全跳过无关列的读取。这在查询执行期间实现了高效的列裁剪，确保只读取必要列，从而降低 I/O 开销并提高整体系统效率。

在查询执行期间，Flink 等查询引擎会分析查询以识别处理所需的列，并告知 Fluss 仅读取必要列。例如以下流式查询：

```sql
SELECT order_id, item_id FROM log_table WHERE dt > '2023-01-01';
```

在该查询中，仅访问了 `order_id`、`item_id` 和 `dt` 列。其他列（如 `address`、`amount`）会被裁剪掉，不会从存储中读取。

## 日志压缩

**日志表**支持对 Arrow 日志格式进行端到端压缩。Fluss 利用 [Arrow 原生压缩](https://arrow.apache.org/docs/format/Columnar.html#compression) 实现该特性，确保压缩后的数据仍然符合 Arrow 格式规范。因此，任何兼容 Arrow 的库都可以无缝解压这些数据。此外，压缩是按列独立执行的，因此在压缩数据上仍可保留列裁剪能力且不会降低性能。

启用压缩后：

- 对于**日志表**，数据在客户端由写入端压缩，以压缩格式写入存储，并由客户端的日志扫描器（Log Scanner）解压。
- 对于**主键表的 Changelog**，由于 Changelog 在服务端生成，压缩操作在服务端执行。

日志压缩能够显著降低网络和存储成本。基准测试结果表明，使用压缩级别为 3 的 ZSTD 压缩可达到约 **5 倍** 的压缩比（例如将 5GB 数据压缩至 1GB）。此外，由于网络开销大幅减少，读写吞吐量也得到了显著提升。

默认情况下，日志表使用压缩级别为 `3` 的 `ZSTD` 压缩编解码器。您可以通过将 `table.log.arrow.compression.type` 属性设置为 `NONE`、`LZ4_FRAME` 或 `ZSTD` 来更改压缩编解码器，也可以通过将 `table.log.arrow.compression.zstd.level` 属性设置为 `1` 到 `22` 之间的值来调整 `ZSTD` 的压缩级别。

例如：

**Flink SQL**

```sql
-- 将压缩编解码器设置为 LZ4_FRAME
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
)
WITH (
  'table.log.arrow.compression.type' = 'LZ4_FRAME'
);

-- 将 ZSTD 压缩级别设置为 2
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
)
WITH (
  'table.log.arrow.compression.zstd.level' = '2'
);
```

在上述示例中，我们分别将压缩编解码器设置为 `LZ4_FRAME`，并将压缩级别设置为 `2`。

> [!NOTE]
> 1. 目前压缩编解码器和压缩级别仅支持 Arrow 格式。如果设置了 `'table.log.format'='indexed'`，压缩编解码器和压缩级别将被忽略。
> 2. `table.log.arrow.compression.zstd.level` 的有效范围为 1 到 22。

## 变更数据订阅（Change Data Feed）

Fluss 会捕获日志表上的行级插入操作，并通过 [`$changelog`](https://fluss.apache.org/docs/table-design/virtual-tables/#changelog-table) 虚拟表将这些**变更数据**提供给下游消费。

### 示例

**Flink SQL**

```sql
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
);

INSERT INTO log_table VALUES (1, 100, 50, 'Beijing'), (2, 200, 75, 'Shanghai');

SELECT * FROM log_table$changelog;
```

```text
+--------------+-------------+---------------------+----------+---------+--------+----------+
| _change_type | _log_offset | _commit_timestamp   | order_id | item_id | amount | address  |
+--------------+-------------+---------------------+----------+---------+--------+----------+
| insert       |           0 | 2024-01-15 10:30:00 |        1 |     100 |     50 | Beijing  |
| insert       |           1 | 2024-01-15 10:30:00 |        2 |     200 |     75 | Shanghai |
+--------------+-------------+---------------------+----------+---------+--------+----------+
```

有关详细信息，请参阅 [虚拟表](https://fluss.apache.org/docs/table-design/virtual-tables/) 文档。

## 日志分层

日志表支持将数据分层存储到不同的存储层。更多详情请参阅 [远程日志](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/)。
