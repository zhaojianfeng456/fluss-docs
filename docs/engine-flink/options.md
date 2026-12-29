<!-- Source: https://fluss.apache.org/docs/engine-flink/options/ -->

# Flink 连接器选项（Connector Options）

下表列出了可用于在 Flink 中配置 Fluss 表的选项，包括存储格式以及读/写行为。

## 如何配置选项

你可以在 Flink SQL DDL 语句中配置 Fluss 表选项。例如，以下 SQL 语句创建了一张将 `table.log.ttl` 设置为 7 天的 Fluss 表：

### 创建表时配置选项

本页中的所有选项都可以在创建表时设置。表一旦创建，所定义的选项将作为 Fluss 表元数据的一部分保存下来。在读取或写入该表时，将使用这些保存的选项。例如，以下 SQL 语句创建了一张将 `table.log.ttl` 设置为 7 天并禁用日志读取 CRC 校验的 Fluss 表：

```sql
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
) WITH (
  'table.log.ttl' = '7d',
  'client.scanner.log.check-crc' = 'false'
);
```

### 通过 SQL Hint 动态应用选项

你可以通过 SQL Hint 动态应用选项。动态应用的选项不会保存为表的元数据，它们仅对当前查询生效，不会影响对该表的其他查询。动态应用的选项优先级高于存储在表元数据中的选项。

> [!NOTE]
>
> [存储选项（Storage Options）](#存储选项storage-options) 不支持通过 SQL Hint 动态配置，因为存储行为是在创建表时确定的。

例如，以下 SQL 语句临时禁用了日志读取的 CRC 校验，并在写入时忽略删除操作：

```sql
-- 在源表上使用 SQL Hint
SELECT * FROM log_table /*+ OPTIONS('client.scanner.log.check-crc' = 'false') */;

-- 在结果表上使用 SQL Hint
INSERT INTO pk_table2 /*+ OPTIONS('sink.ignore-delete'='true') */ select * from pk_table1;
```

### 通过修改表重新配置选项

使用 `ALTER TABLE ... SET` 语句修改表选项。例如，要为现有表启用湖仓存储（lakehouse storage），可以运行以下 SQL 命令：

```sql
ALTER TABLE log_table SET ('table.datalake.enabled' = 'true');
```

更多详情请参阅 [ALTER TABLE ... SET](https://fluss.apache.org/docs/engine-flink/ddl/#set-properties) 和 [ALTER TABLE ... RESET](https://fluss.apache.org/docs/engine-flink/ddl/#reset-properties) 文档。

## 存储选项（Storage Options）

| 选项 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| auto-increment.fields | String | (None) | 定义自增列。自增列只能用于主键表。表中包含自增列时，每当向表插入新行，新行都会被分配自增序列中的下一个可用值。自增列的数据类型必须为 `INT` 或 `BIGINT`。目前每张表只能有一个自增列。不支持向现有表添加自增列。 |
| bucket.num | int | Fluss 集群的默认分桶数 | Fluss 表的目标分桶数。对于分区表，该值适用于新创建的分区；现有分区会保留其原有的分桶数。对于分区表，可以在运行时通过 `ALTER TABLE ... SET ('bucket.num' = ...)` 更改该值；有关支持的表类型和约束条件，请参阅 [为未来分区调整分桶数](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/#rescaling-bucket-count-for-future-partitions)。 |
| bucket.key | String | (None) | 指定 Fluss 表的数据分布策略。数据将根据 `bucket.key` 的哈希值分布到各个分桶中（对于主键表，它必须是主键去除分区键后的子集）。如果指定多个字段，使用 `,` 分隔。如果表有主键但未指定分桶键，则默认使用主键（不含分区键）作为分桶键。如果表没有主键且未指定分桶键，则数据将随机分布到各个分桶。 |
| table.log.ttl | Duration | 7 days | 日志段（log segments）的存活时间（TTL）。该配置控制日志段在符合删除条件前保留的最长时间。当启用远程日志分层存储时，该值控制远程日志段的保留时间。将该值设为 `'0ms'` 可禁用基于 TTL 的删除。默认值为 7 天。 |
| table.log.local-ttl | Duration | (None) | 本地日志段的存活时间（TTL）。该配置控制本地日志段在符合删除条件前保留的最长时间。当启用远程日志分层存储时，过期的本地日志段只有在被复制到远程存储后才会被删除。将该值设为 `'0ms'` 可禁用基于 TTL 的删除。如果未配置，该值将继承 `table.log.ttl`。当两者均为正值时，该值必须小于或等于 `table.log.ttl`。 |
| table.kv.ttl | Duration | (None) | 主键数据的尽力而为（best-effort）行级 TTL。主键表的 Changelog 保留时间由 `table.log.ttl` 单独控制。如果未设置此选项，则禁用行级 TTL。该值必须至少为 1 毫秒。过期行在 RocksDB 压缩（compaction）将其移除之前可能仍然可见。TTL 默认使用处理时间（processing time），当配置了 `table.kv.ttl.time-column` 时使用事件时间（event time）。此选项只能在创建主键表时配置；当前版本不支持 `ALTER TABLE ... SET` 和 `ALTER TABLE ... RESET`。 |
| table.kv.ttl.time-column | String | (None) | 行级 TTL 的事件时间列。如果未设置此选项，行级 TTL 将使用处理时间。如果设置了此选项，则还必须设置 `table.kv.ttl`，且该列的类型必须为 `BIGINT`（毫秒级 epoch 时间戳）、`TIMESTAMP` 或 `TIMESTAMP_LTZ`。`TIMESTAMP` 值将按照 TabletServer 的系统时区进行解释，因此所有 TabletServer 必须使用相同的系统时区。事件时间值为 null 的行不会因行级 TTL 而过期。此选项只能在创建主键表时配置；当前版本不支持 `ALTER TABLE ... SET` 和 `ALTER TABLE ... RESET`。 |
| table.auto-partition.enabled | Boolean | false | 是否为表启用自动分区。默认禁用。启用自动分区后，表的分区将被自动创建。 |
| table.auto-partition.key | String | (None) | 当表使用多个分区键进行分区时，该配置定义了用于自动分区的基于时间的分区键。自动分区通过将分区的时间值与当前系统时间进行比较，利用基于时间的分区键自动管理分区（包括创建新分区和移除过期分区）。在使用多个分区键（如复合分区策略）的表中，该特性决定由哪个键作为主时间维度来进行自动分区决策。如果表只有一个分区键，则无需配置此项；否则必须指定。 |
| table.auto-partition.time-unit | ENUM | DAY | 自动创建分区的时间粒度。默认值为 `DAY`。有效值包括 `HOUR`、`DAY`、`MONTH`、`QUARTER`、`YEAR`。若为 `HOUR`，自动创建分区的格式为 `yyyyMMddHH`；若为 `DAY`，格式为 `yyyyMMdd`；若为 `MONTH`，格式为 `yyyyMM`；若为 `QUARTER`，格式为 `yyyyQ`；若为 `YEAR`，格式为 `yyyy`。 |
| table.auto-partition.time-format | String | 基于时间单位 | 自动创建分区的 `DateTimeFormatter` 模式。默认值如下：YEAR 为 `yyyy`，QUARTER 为 `yyyyQ`，MONTH 为 `yyyyMM`，DAY 为 `yyyyMMdd`，HOUR 为 `yyyyMMddHH`。自定义格式必须按从大到小的顺序排列字段，包含所配置时间单位所需的每个字段，使用固定宽度的数字字段，且不得包含可选部分（`[` 或 `]`）。其输出最多包含 200 个 ASCII 字母数字、下划线或连字符字符，且不得以保留前缀 `__` 开头。例如，对于 DAY 而言，`yyyy-MM-dd` 是有效的，而 `MM-yyyy`、`yyyy-MM`、`yyyy-M-dd` 和 `yyyy/MM/dd` 是无效的。即使禁用了自动分区，该格式仍会被保留，并继续用于校验手动创建的分区。 |
| table.auto-partition.num-precreate | Integer | 2 | 每次自动分区检查时预先创建的分区数量。例如，如果当前检查时间为 2024-11-11 且该值配置为 3，则会预先创建分区 20241111、20241112、20241113。如果某个分区已存在，则会跳过创建该分区。默认值为 2，表示预创建 2 个分区。如果 `table.auto-partition.time-unit` 为 `DAY`（默认），则一个预创建分区用于今天，另一个用于明天。对于具有多个分区键的分区表，不支持预创建，如果建表时未显式指定，将自动设为 0。该选项可在建表后通过 `ALTER TABLE ... SET` 或 `ALTER TABLE ... RESET` 修改。 |
| table.auto-partition.num-retention | Integer | 7 | 每次自动分区检查时为自动创建的分区保留的历史分区数量。例如，如果当前检查时间为 2024-11-11，时间单位为 DAY，且该值配置为 3，则会保留历史分区 20241108、20241109、20241110，早于 20241108 的分区将被删除。默认值为 7，表示保留 7 个历史分区。该选项可在建表后通过 `ALTER TABLE ... SET` 或 `ALTER TABLE ... RESET` 修改。 |
| table.auto-partition.time-zone | String | 系统时区 | 自动分区所使用的时区，默认与系统时区相同。 |
| table.replication.factor | Integer | (None) | 新表日志的副本数（replication factor）。如果未设置，Fluss 将使用集群由 `default.replication.factor` 配置的默认副本数。它必须为正整数，且不得大于 Fluss 集群中的 TabletServer 数量。如果该值大于 Fluss 集群中的 TabletServer 数量，创建新表时将报错。 |
| table.statistics.columns | String | (None) | 指定在日志表批次中需要收集统计信息（最小值、最大值、null 计数）的列。使用 `*` 为所有受支持的列收集统计信息，或指定逗号分隔的列名列表（例如 `col1,col2`）。支持的类型：BOOLEAN、TINYINT、SMALLINT、INTEGER、BIGINT、FLOAT、DOUBLE、STRING、CHAR、DECIMAL、DATE、TIME、TIMESTAMP、TIMESTAMP_LTZ。不支持的类型（BYTES、BINARY、ARRAY、MAP、ROW）会自动排除。默认未设置此选项，不收集列统计信息。<br>**兼容性说明：** 启用列统计信息会将日志批次格式升级为 V1。下游消费者（例如 Flink 作业）必须运行在 Fluss v1.0 或更高版本上，才能解析扩展的批次格式。请确保在启用此选项前升级所有下游作业，否则消费者作业在解析 V1 格式日志时会失败。 |
| table.log.format | Enum | ARROW | 日志存储中日志记录的格式。默认值为 `ARROW`。支持的格式包括 `ARROW`、`INDEXED` 和 `COMPACTED`。 |
| table.log.arrow.compression.type | Enum | ZSTD | 当日志格式设置为 `ARROW` 时，日志记录的压缩类型。候选压缩类型包括 `NONE`、`LZ4_FRAME`、`ZSTD`。默认值为 `ZSTD`。 |
| table.log.arrow.compression.zstd.level | Integer | 3 | 当日志格式设置为 `ARROW` 且压缩类型设置为 `ZSTD` 时，日志记录的压缩级别。有效范围为 1 到 22。默认值为 3。 |
| table.kv.format | Enum | COMPACTED | KV 存储中 KV 记录的格式。默认值为 `COMPACTED`。支持的格式包括 `COMPACTED` 和 `INDEXED`。 |
| table.kv.format-version | Integer | (None) | KV 格式的版本。如果用户未配置，将由 CoordinatorServer 在建表时自动设置。<br>**注意：** 下文提到的数据湖编码和分桶策略仅在集群级别配置了 `datalake.format` 时生效。<br>**版本行为：**<br>(1) **Version 1**：在引入 `table.kv.format-version` 之前创建的表被视为版本 1。对主键和分桶键编码均使用数据湖的编码器（例如 Paimon/Iceberg）。这可能无法正确支持前缀查找，因为某些数据湖编码器（如 Paimon）不保证编码后的分桶键字节是编码后主键字节的前缀。<br>(2) **Version 2**（当前）：当分桶键与主键不同时，新表使用 Fluss 默认编码器进行主键编码，从而确保正确支持前缀查找。当分桶键等于主键（默认分桶键）时，仍使用数据湖的编码器以进行优化。分桶键编码始终使用数据湖的编码器，以与数据湖的分桶计算保持一致。 |
| table.kv.standby-replica.enabled | Boolean | (None) | 是否为主键表启用备用副本（standby replicas）。备用副本会维护最近的 KV Snapshot 以实现快速的 Leader 提升。如果未配置则禁用，包括在引入此选项之前创建的表。可通过 `ALTER TABLE SET ('table.kv.standby-replica.enabled' = 'true')` 动态启用。 |
| table.log.tiered.local-segments | Integer | 2 | 启用日志分层存储时，每张表在本地保留的日志段数量。必须大于 0。默认值为 2。 |
| table.datalake.enabled | Boolean | false | 是否为表启用湖仓存储（lakehouse storage）。默认禁用。当此选项设为 `true` 且数据湖分层服务（datalake tiering service）正在运行时，表将被分层并压缩为数据湖格式存储在湖仓存储中。 |
| table.datalake.format | Enum | (None) | 表的数据湖格式，用于指定分层后的湖仓存储格式。目前支持的格式包括 `paimon`、`iceberg` 和 `lance`。未来将支持更多数据湖格式，如 DeltaLake 或 Hudi。一旦配置了 `table.datalake.format` 属性，Fluss 就会采用对应数据湖格式所使用的键编码和分桶策略，从而确保键编码和分桶的一致性，实现跨 Fluss 与 Lakehouse 的无缝**联合读取 (Union Read)** 功能。可以在启用 `table.datalake.enabled` 之前预先定义 `table.datalake.format`，这使得无需重建表即可在表上动态启用数据湖特性。如果建表时未显式设置 `table.datalake.format`，表将默认使用 Fluss 集群中 `datalake.format` 配置指定的格式。 |
| table.datalake.historical-partition.enabled | Boolean | false | 是否启用[历史分区访问](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#historical-partition-access)，用于向已过期分区写入数据，以及针对主键表查找已过期分区的数据。 |
| table.datalake.database-name | String | (None) | 指定数据湖表的数据库名称。此选项目前仅支持 Paimon。如果未设置，则使用 Fluss 数据库名称。该选项可在 Paimon 表创建前配置，创建后不可更改。 |
| table.datalake.table-name | String | (None) | 指定数据湖表的表名称。此选项目前仅支持 Paimon。如果未设置，则使用 Fluss 表名称。该选项可在 Paimon 表创建前配置，创建后不可更改。 |
| table.datalake.freshness | Duration | 3min | 定义数据湖表内容落后于 Fluss 表更新的最大时间间隔。基于该目标新鲜度，Fluss 服务会自动将数据从 Fluss 表移动并更新到数据湖表，使数据湖表中的数据保持在该目标时间范围内为最新。如果数据不需要如此高的新鲜度，可以指定更长的目标新鲜度时间以降低成本。 |
| table.datalake.auto-compaction | Boolean | false | 如果为 true，分层服务向数据湖写入时将自动触发压缩（compaction）。默认禁用。 |
| table.datalake.auto-expire-snapshot | Boolean | false | 如果为 true，分层服务向数据湖提交时将自动触发快照过期（snapshot expiration）。默认禁用。 |
| table.merge-engine | Enum | (None) | 定义主键表的合并引擎。默认情况下，主键表使用[默认合并引擎（last_row）](https://fluss.apache.org/docs/table-design/merge-engines/default/)。还支持 `first_row`、`versioned` 和 `aggregation` 合并引擎。[first_row 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/first-row/) 会保留同一主键的第一行。[versioned 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/versioned/) 会保留同一主键版本号最大的行。`aggregation` 合并引擎会使用字段级聚合函数对同一主键的行进行聚合。 |
| table.merge-engine.versioned.ver-column | String | (None) | `versioned` 合并引擎的版本列列名。如果合并引擎设为 `versioned`，则必须设置版本列。 |
| table.delete.behavior | Enum | ALLOW | 控制主键表上删除操作的行为。支持三种模式：`ALLOW`（默认合并引擎的默认值）—— 允许正常的删除操作；`IGNORE` —— 静默忽略删除请求且不报错；`DISABLE` —— 拒绝删除请求并抛出明确错误。此配置为某些绝不能在表 Changelog 中接收任何删除事件的下游流水线（例如 Flink Delta Join）提供系统级保障。对于使用 `first_row`、`versioned` 或 `aggregation` 合并引擎的表，此选项会自动设为 `IGNORE` 且不可覆盖。注意：对于 `aggregation` 合并引擎，当设为 `allow` 时，删除操作会移除整条记录。此配置仅适用于主键表。 |
| table.changelog.image | Enum | FULL | 定义主键表的 Changelog 镜像模式。此配置借鉴了数据库系统中的类似设置，如 MySQL 的 `binlog_row_image` 和 PostgreSQL 的 `replica identity`。支持两种模式：`FULL`（默认）—— 对更新操作同时产生 `UPDATE_BEFORE` 和 `UPDATE_AFTER` 记录，捕获完整的更新信息并允许追踪旧值；`WAL` —— 不产生 `UPDATE_BEFORE` 记录，仅发出 `INSERT`、`UPDATE_AFTER`（以及允许时的 `DELETE`）记录。当启用 WAL 模式、使用默认合并引擎（未配置合并引擎）、更新为整行更新（非部分更新）且没有自增列时，会应用一项跳过查找旧值的优化，在此情况下 `INSERT` 操作会被转换为 `UPDATE_AFTER` 事件。该模式可降低存储与传输成本，但会失去追踪旧值的能力。仅适用于主键表。 |
| table.auto-inc.batch-size | Long | 100000L | 每次从分布式计数器获取的自增 ID 批次大小。该值决定了本地缓存的 ID 段长度。默认值：100000。较大的批次大小可能会导致明显的自增 ID 跳号（空洞），尤其是在 TabletServer 重启或异常终止导致未使用的缓存 ID 段被丢弃时。相反，较小的批次大小会增加向分布式计数器请求 ID 的频率，引入额外的网络开销并降低写入吞吐量和性能。 |
| table.statistics.columns | String | (None) | 配置表的列级统计信息收集。默认未设置此选项，不收集列统计信息。值为 `*` 表示为所有受支持的列收集统计信息。逗号分隔的列名列表表示仅为指定的列收集统计信息（推荐，以最小化开销）。支持的类型：BOOLEAN、TINYINT、SMALLINT、INTEGER、BIGINT、FLOAT、DOUBLE、STRING、CHAR、DECIMAL、DATE、TIME、TIMESTAMP、TIMESTAMP_LTZ。不支持的类型（BYTES、BINARY、ARRAY、MAP、ROW）会自动排除。示例：`'col1,col2'`，仅收集过滤条件中使用的列的统计信息。注意：启用列统计信息需要 V1 批次格式，启用前下游消费者必须升级到 Fluss v1.0+。 |

## 读取选项（Read Options）

| 选项 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| scan.startup.mode | Enum | full | 扫描启动模式，用于指定数据消费的起点。Fluss 目前支持以下 `scan.startup.mode` 选项：`full`（默认）、`earliest`、`latest`、`timestamp`。更多详情请参阅 [起始读取位置](https://fluss.apache.org/docs/engine-flink/reads/#start-reading-position)。 |
| scan.startup.timestamp | Long | (None) | 开始读取数据的时间戳。此选项仅在 `scan.startup.mode` 设置为 `timestamp` 时有效。格式为毫秒级 epoch 时间戳或 `yyyy-MM-dd HH:mm:ss`，例如 `1678883047356` 或 `2023-12-09 23:09:12`。 |
| scan.bounded.mode | Enum | unbounded | 扫描有界模式，用于指定 Source 停止读取的位置。Fluss 目前支持以下 `scan.bounded.mode` 选项：`unbounded`（默认）、`latest-offset`、`timestamp`。除 `unbounded` 以外的有界模式即使在流执行模式下也会使 Source 变为有界（有界流读取），支持日志表以及主键表的 Changelog（`earliest`/`latest`/`timestamp` 启动模式）。更多详情请参阅 [停止读取位置](https://fluss.apache.org/docs/engine-flink/reads/#stop-reading-position)。 |
| scan.bounded.timestamp | Long | (None) | 停止读取数据的时间戳。此选项仅在 `scan.bounded.mode` 设置为 `timestamp` 时有效。仅读取提交时间戳小于给定时间戳的记录。该时间戳不能为未来时间。格式为毫秒级 epoch 时间戳或 `yyyy-MM-dd HH:mm:ss`，例如 `1678883047356` 或 `2023-12-09 23:09:12`。 |
| scan.partition.discovery.interval | Duration | 1min | Fluss Source 在扫描分区表时发现新分区的时间间隔。非正值将禁用分区发现。默认值为 1 分钟。目前由于服务端 `Fluss Admin#listPartitions(TablePath tablePath)` 需要向 ZooKeeper 发起大量请求，此选项不能设置过小，否则会导致频繁请求并增加服务端负载。未来在优化 `listPartitions` 后，该参数的默认值可以调小。 |
| scan.kv.snapshot.lease.id | String | UUID | 用于保护已获取的 KV Snapshot 不被删除的租约 ID。如果指定，快照将保留至消费者完成全部处理或租约到期。默认情况下，如果未显式提供，该值将设为随机生成的 UUID 字符串。 |
| scan.kv.snapshot.lease.duration | Duration | 1day | KV Snapshot 租约过期前的等待时长，以避免 KV Snapshot 长期阻塞删除操作。 |
| client.scanner.kv.batch-strategy | Enum | snapshot-merge | 主键表有界读取所使用的策略。`snapshot-merge`（默认）将最新的 KV Snapshot 与其后的有界 Changelog 范围合并；该扫描可恢复，并反映单一时间点的数据。`server-scan` 则直接扫描 TabletServer 上的实时 KV 状态，避免了下载快照文件和回放 Changelog，但该扫描不可恢复，且每个分桶读取的是其扫描器打开时间点的数据。当数据湖快照已存在时，此选项不生效：此时有界读取将执行数据湖 + Fluss 日志的联合读取（Union Read）。详情请参阅 [主键表的服务端扫描](https://fluss.apache.org/docs/engine-flink/reads/#server-side-scan-of-primary-key-tables)。 |
| client.scanner.log.check-crc | Boolean | true | 为 LogScanner 自动检查所读取记录的 CRC32 校验和。这可确保消息在网络传输或磁盘存储中未发生损坏。此检查会带来一定开销，因此在追求极致性能的场景下可以禁用。 |
| client.scanner.log.max-poll-records | Integer | 500 | LogScanner 单次调用 `poll()` 返回的最大记录数。注意此配置不影响底层的拉取行为。Scanner 会缓存每次 fetch 请求返回的记录，并在每次 poll 时逐步返回。 |
| client.scanner.log.fetch.max-bytes | MemorySize | 16mb | 服务端针对客户端单次 fetch 请求返回的最大数据量。记录按批次拉取，如果本次拉取中第一个非空分桶的首个记录批次大于此值，该记录批次仍会被返回，以确保拉取能够继续推进。因此，这并非绝对上限。 |
| client.scanner.log.fetch.max-bytes-for-bucket | MemorySize | 1mb | 服务端针对客户端 fetch 请求中单个表分桶返回的最大数据量。记录按批次拉取，最大字节数由此选项配置。 |
| client.scanner.log.fetch.min-bytes | MemorySize | 1b | 客户端每次拉取日志请求期望响应返回的最小字节数。如果字节数不足，最多等待 `client.scanner.log.fetch-wait-max-time` 后返回。 |
| client.scanner.log.fetch.wait-max-time | Duration | 500ms | 拉取日志请求等待足够字节数可用以返回响应的最长时间。 |
| client.scanner.io.tmpdir | String | System.getProperty("java.io.tmpdir") + "/fluss" | 客户端用于临时存放待读取数据文件（如 KV Snapshot、日志段文件）的本地目录。 |
| client.scanner.remote-log.prefetch-num | Integer | 4 | LogScanner 从远程存储下载并保存在本地临时文件中的远程日志段数量。默认设置为 4。 |
| client.remote-file.download-thread-num | Integer | 3 | 客户端用于下载远程文件的线程数。 |

## 查找选项（Lookup Options）

| 选项 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| lookup.async | Boolean | true | 是否使用异步查找。异步查找比同步查找具有更高的吞吐性能。 |
| lookup.insert-if-not-exists | Boolean | false | 是否为查找操作启用不存在时插入（insert-if-not-exists）行为。启用后，如果查找未找到匹配行，将使用查找键值自动插入一条新行。 |
| lookup.cache | Enum | NONE | 该维表的缓存策略，包括 `NONE`、`PARTIAL`。 |
| lookup.max-retries | Integer | 3 | 查找操作失败时允许的最大重试次数。设置此值将覆盖 `client.lookup.max-retries` 选项。 |
| lookup.partial-cache.expire-after-access | Duration | (None) | 缓存条目在最后一次访问后的过期时长。 |
| lookup.partial-cache.expire-after-write | Duration | (None) | 缓存条目在写入后的过期时长。 |
| lookup.partial-cache.cache-missing-key | Boolean | true | 当查找键在表中未匹配到任何行时，是否在缓存中存储空值。 |
| lookup.partial-cache.max-rows | Long | (None) | 缓存中最多存储的行数。 |
| client.lookup.queue-size | Integer | 25600 | 待处理查找操作的最大数量。 |
| client.lookup.max-batch-size | Integer | 128 | 将多个查找操作合并为一个查找请求的最大批次大小。 |
| client.lookup.max-inflight-requests | Integer | 128 | 查找操作允许的最大未确认（inflight）请求数。 |
| client.lookup.batch-timeout | Duration | 100ms | 等待查找批次攒满的最长时间，达到该超时时间后将关闭批次并发送。 |
| client.lookup.max-retries | Integer | Integer.MAX_VALUE | 设置大于 0 的值会使客户端在查找请求因潜在瞬时错误失败时重新发送请求。 |

## 写入选项（Write Options）

| 选项 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| sink.ignore-delete | Boolean | false | 如果设为 true，Sink 将忽略 `DELETE` 和 `UPDATE_BEFORE` Changelog 事件。 |
| sink.bucket-shuffle | Boolean | true | 写入 Sink 前是否按分桶 ID 进行 Shuffle。将具有相同分桶 ID 的数据 Shuffle 到同一个任务处理，可以提高客户端处理效率并降低资源消耗。对于日志表，仅在定义了 `bucket.key` 时分桶 Shuffle 才生效。对于主键表，默认启用。此选项已弃用，请改用 `sink.distribution-mode`，它提供了更灵活的分发策略。 |
| sink.distribution-mode | Enum | AUTO | 定义将数据 Shuffle 到 Sink 的分发模式。可用选项包括 `AUTO`、`NONE`、`BUCKET` 和 `PARTITION_DYNAMIC`。有关各选项的详情，请参阅 [分发模式（Distribution Modes）](#分发模式distribution-modes)。 |
| client.writer.buffer.memory-size | MemorySize | 64mb | Writer 可用于缓冲内部行的总内存字节数。 |
| client.writer.buffer.page-size | MemorySize | 128kb | 内存缓冲区（`client.writer.buffer.memory-size`）中每个内存页的大小。 |
| client.writer.buffer.per-request-memory-size | MemorySize | 16mb | Writer 每次分配的最小字节数，向下取整为 `client.writer.buffer.page-size` 的最接近倍数。该值必须大于或等于 `client.writer.buffer.page-size`。此选项允许批量分配内存，通过连续内存段获得更好的 CPU 缓存友好性。 |
| client.writer.batch-size | MemorySize | 2mb | Writer 或 walBuilder 会尝试将同一分桶的多条记录合并为一个批次，这有助于提升客户端和服务端的性能。 |
| client.writer.dynamic-batch-size.enabled | Boolean | true | 控制客户端 Writer 是否根据实际写入吞吐量动态调整批次大小。默认启用。启用动态批次大小后，Writer 会根据目标表或分区的历史写入大小自适应地为每个批次分配内存，从而在不同吞吐量条件下确保更好的内存利用率和性能。动态批次大小有上下限约束：不会超过 `client.writer.batch-size`，也不会低于 `client.writer.buffer.page-size`。禁用时，Writer 对所有批次使用固定大小（`client.writer.batch-size`），如果各分区的流入数据速率不一致，这可能会导致频繁的内存等待和欠佳的写入性能。 |
| client.writer.buffer.wait-timeout | Duration | 2^(63)-1ns | 定义 Writer 在等待内存段可用时的最长阻塞时间。 |
| client.writer.batch-timeout | Duration | 100ms | Writer 会将在两次请求发送之间到达的行合并为单个批量请求。通常这仅在高负载、行到达速度快于发送速度时发生。但在某些情况下，即使在中等负载下，Writer 也希望减少请求次数。此设置通过添加少量人为延迟来实现：Writer 不会立即发送单行记录，而是最多等待指定时长以允许其他记录到达并一起批量发送。这类似于 TCP 中的 Nagle 算法。此设置给出了批处理延迟的上限：一旦某个分桶累积了达到 `client.writer.batch-size` 的行，无论此设置如何都会立即发送；但如果该分桶累积的字节数少于该值，则会延迟指定时间以等待更多记录到达。 |
| client.writer.bucket.no-key-assigner | Enum | STICKY | 无键表的分桶分配器。对于带有分桶键或主键的表，我们会根据键的哈希值选择分桶。对于既没有分桶键也没有主键的表，可以使用此选项指定分桶分配器，候选分配器为 `ROUND_ROBIN`、`STICKY`，默认为 `STICKY`。<br>`ROUND_ROBIN`：该策略以轮询方式为输入行分配分桶 ID。<br>`STICKY`：该策略仅当记录累加器（record accumulator）中的批次发生变化时才分配新的分桶 ID，否则分桶 ID 将与前一条记录保持相同。 |
| client.writer.acks | String | all | Writer 认为请求完成前要求 Leader 收到的确认（acknowledgment）数量。这控制了所发送记录的持久性。允许以下设置：<br>`acks=0`：如果设为 0，Writer 根本不会等待服务端的任何确认。在此情况下无法保证服务端已收到该记录。<br>`acks=1`：表示 Leader 将记录写入其本地日志后即响应，而无需等待所有副本完全确认；如果 Leader 确认记录后、在 Follower 完成复制前发生故障，则该记录可能会丢失。<br>`acks=-1`（`all`）：表示 Leader 将等待完整的同步副本集（ISR）确认该记录。这保证了只要至少有一个同步副本存活，记录就不会丢失，是可用的最强持久性保证。 |
| client.writer.request-max-size | MemorySize | 10mb | 单个请求的最大字节数。此设置限制 Writer 在单个请求中发送的记录批次数量，以避免发送过大的请求。注意，此类重试与 Writer 在收到错误后重新发送该行没有区别。 |
| client.writer.retries | Integer | Integer.MAX_VALUE | 设置大于 0 的值会使客户端在发送记录因潜在瞬时错误失败时重新发送该记录。 |
| client.writer.enable-idempotence | Boolean | true | 如果未设置冲突配置，Writer 幂等性默认启用。如果存在冲突配置且未显式启用 Writer 幂等性，则幂等性会被禁用。如果显式启用了幂等性且存在冲突配置，则会抛出 `ConfigException`。 |
| client.writer.max-inflight-requests-per-bucket | Integer | 5 | Writer 每个分桶允许的最大未确认请求数。此配置仅在 `client.writer.enable-idempotence` 设为 `true` 时生效。当单个分桶的未确认请求数超过此设置时，Writer 会等待在途请求完成后再发送新请求。 |
| client.writer.dynamic-create-partition.enabled | Boolean | true | 是否为客户端 Writer 启用动态创建分区。启用后，在数据写入期间如果目标分区尚不存在，将会自动创建新分区。 |

### 分发模式（Distribution Modes）

`sink.distribution-mode` 选项支持以下模式：

#### AUTO

根据表类型自动选择最佳模式：

- 对于主键表以及带有分桶键的日志表，使用 **BUCKET** 模式以最大化吞吐量。
- 对于不带分桶键的日志表，使用 **NONE** 模式。

#### NONE

使用 Flink 默认的 Shuffle 策略：

- 当 Sink 并行度与上游并行度相同时，通常使用 **FORWARD**。
- 当并行度不同时，使用 **ROUND_ROBIN**。

#### BUCKET

写入 Sink 前按分桶 ID 对数据进行 Shuffle。这会将具有相同分桶 ID 的数据归集到同一个任务中处理，从而提高客户端处理效率并减少资源消耗。

**特点：**

- 特别推荐用于主键表，因为它可以显著提升吞吐量。
- 对于日志表，仅在定义了 `bucket.key` 时分桶 Shuffle 才生效。
- **注意：** 当 Sink 并行度超过分桶数时，部分 Sink 任务可能会处于空闲状态而接收不到数据。

#### PARTITION_DYNAMIC

根据分区键的流量模式动态调整 Shuffle 策略。该模式会监控数据分布并调整 Shuffle 行为以均衡负载。

**特点：**

- 仅支持分区日志表（目前不支持主键表）。
- 当数据在各分区间严重倾斜或分区数量非常多时使用此模式。
- **注意：** 该模式会带来额外开销，包括数据统计信息收集和额外的 Shuffle 操作。

## 其他选项（Other Options）

| 选项 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| bootstrap.servers | List | (None) | 用于建立与 Fluss 集群初始连接的 `host/port` 对列表，格式为 `host1:port1,host2:port2,...`。由于这些服务器仅用于初始连接以发现完整的集群成员列表（成员列表可能会动态变化），因此该列表无需包含全部服务器（不过建议配置多个，以防单台服务器宕机）。 |
| client.id | String | "" | 发起请求时传递给服务端的 ID 字符串。其目的是允许在服务端请求日志中包含逻辑应用名称，从而不仅限于通过 IP/端口追踪请求来源。 |
| client.connect-timeout | Duration | 15s | Netty 客户端连接超时时间。 |
| client.request-timeout | Duration | 30s | 请求完成的超时时间。如果用户将写入 ack 设为 `-1`，此超时即为延迟写入尝试完成的最长时间。默认设置为 30 秒。 |
| client.filesystem.security.token.renewal.backoff | Duration | 1h | 获取新的文件系统安全令牌（security token）失败后重试前的等待时长。 |
| client.filesystem.security.token.renewal.time-ratio | Double | 0.75 | 令牌过期时间的比例，达到该比例时应重新获取访问文件系统的新凭证。 |
| client.metrics.enabled | Boolean | false | 为客户端启用指标（metrics）。启用后，客户端将收集指标并通过 JMX metrics reporter 进行上报。 |
| client.security.protocol | String | PLAINTEXT | 与 Broker 通信所使用的安全协议。目前仅支持 `PLAINTEXT` 和 `SASL`，配置值不区分大小写。 |
| client.security.{protocol}.* | optional | (none) | 特定身份认证协议的客户端配置属性，例如 `client.security.sasl.jaas.config`。更多详情请参阅 [身份认证](https://fluss.apache.org/docs/security/authentication/)。 |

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
