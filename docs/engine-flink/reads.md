<!-- Source: https://fluss.apache.org/docs/engine-flink/reads/ -->

# Flink 读取

Fluss 支持通过 [Apache Flink](https://flink.apache.org/) 的 SQL & Table API 进行流式读取和批量读取。执行以下 SQL 命令即可在流模式和批模式之间切换执行模式：

**Flink SQL**

```sql
-- Execute the Flink job in streaming mode for current session context
SET 'execution.runtime-mode' = 'streaming';
```

**Flink SQL**

```sql
-- Execute the Flink job in batch mode for current session context
SET 'execution.runtime-mode' = 'batch';
```

## 流式读取（Streaming Read）

默认情况下，流式读取在首次启动时会先产出表的最新 Snapshot，然后持续读取最新变更。

Fluss 默认确保启动阶段能够完整处理并包含全部数据。

流模式下的 Fluss Source 是无界的，就像一个永不结束的队列。

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'streaming';
```

**Flink SQL**

```sql
SELECT * FROM my_table ;
```

您也可以在不读取 Snapshot 数据的情况下执行流式读取，只需使用 `latest` 扫描模式，该模式仅从最新 Offset 开始读取 Changelog（或日志）：

**Flink SQL**

```sql
SELECT * FROM my_table /*+ OPTIONS('scan.startup.mode' = 'latest') */;
```

### 列裁剪（Column Pruning）

列裁剪通过在存储层仅读取查询中用到的列并忽略未使用的列来最小化 I/O。在 Fluss 中，列裁剪基于默认日志格式 [Apache Arrow](https://arrow.apache.org/) 实现，以优化日志表和主键表 Changelog 的流式读取。基准测试结果表明，列裁剪可将读取性能提升高达 10 倍，并大幅减少不必要的网络流量（如果 80% 的列未使用，则可减少 80% 的 I/O）。

> [!NOTE]
>
> 1. 列裁剪仅在表使用 Arrow 日志格式（`'table.log.format' = 'arrow'`，默认启用）时可用。
> 2. 从远程存储读取日志数据时目前尚不支持列裁剪。

#### 示例

**1. 创建表**

**Flink SQL**

```sql
CREATE TABLE `log_table` (
    `c_custkey` INT NOT NULL,
    `c_name` STRING NOT NULL,
    `c_address` STRING NOT NULL,
    `c_nationkey` INT NOT NULL,
    `c_phone` STRING NOT NULL,
    `c_acctbal` DECIMAL(15, 2) NOT NULL,
    `c_mktsegment` STRING NOT NULL,
    `c_comment` STRING NOT NULL
);
```

**2. 查询单列：**

**Flink SQL**

```sql
SELECT `c_name` FROM `log_table`;
```

**3. 使用 `EXPLAIN` 验证：**

**Flink SQL**

```sql
EXPLAIN SELECT `c_name` FROM `log_table`;
```

**输出：**

```text
== Optimized Execution Plan ==
TableSourceScan(table=[[fluss_catalog, fluss, log_table, project=[c_name]]], fields=[c_name])
```

这证实了仅从存储中读取了 `c_name` 列。

### 分区裁剪（Partition Pruning）

分区裁剪是针对 Fluss 分区表的一项优化技术。它通过基于分区键进行过滤，减少查询期间需要扫描的分区数量。该优化对于包含大量分区的[多字段分区表](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#multi-field-partitioned-tables)在流式场景下尤其有用。分区裁剪还支持在流式读取期间对新创建的分区进行动态裁剪。

分区字段上支持分区裁剪的过滤运算符包括：

- `=`
- `>`
- `<`
- `>=`
- `<=`
- `<>`
- `IN (...)`
- `NOT IN (...)`
- `IS NULL`
- `IS NOT NULL`
- `IS TRUE`
- `IS FALSE`
- `LIKE 'abc%'`（前缀匹配）
- `LIKE '%abc'`（后缀匹配）
- `LIKE '%abc%'`（子串匹配）
- 过滤条件的 `OR` 组合
- 过滤条件的 `AND` 组合

#### 示例

**1. 创建分区表：**

**Flink SQL**

```sql
CREATE TABLE `log_partitioned_table` (
    `c_custkey` INT NOT NULL,
    `c_name` STRING NOT NULL,
    `c_address` STRING NOT NULL,
    `c_nationkey` STRING NOT NULL,
    `c_phone` STRING NOT NULL,
    `c_acctbal` DECIMAL(15, 2) NOT NULL,
    `c_mktsegment` STRING NOT NULL,
    `c_comment` STRING NOT NULL,
    `dt` STRING NOT NULL
) PARTITIONED BY (`c_nationkey`,`dt`);
```

**2. 带分区过滤条件的查询：**

**Flink SQL**

```sql
SELECT * FROM `log_partitioned_table` WHERE `c_nationkey` = 'US';
```

Fluss Source 将仅扫描 `c_nationkey = 'US'` 的分区。例如，如果存在以下分区：

- `US,2025-06-13`
- `China,2025-06-13`
- `US,2025-06-14`
- `China,2025-06-14`

则只会读取 `US,2025-06-13` 和 `US,2025-06-14`。

随着 `US,2025-06-15`、`China,2025-06-15` 等新分区的创建，`US,2025-06-15` 分区将自动纳入流读取中，而 `China,2025-06-15` 将根据分区裁剪条件被动态过滤掉。

**3. 使用 `EXPLAIN` 验证：**

**Flink SQL**

```sql
EXPLAIN SELECT * FROM `log_partitioned_table` WHERE `c_nationkey` = 'US';
```

**输出：**

```text
== Optimized Execution Plan ==
TableSourceScan(table=[[fluss_catalog, fluss, log_partitioned_table, filter=[=(c_nationkey, _UTF-16LE'US':VARCHAR(2147483647) CHARACTER SET "UTF-16LE")]]], fields=[c_custkey, c_name, c_address, c_nationkey, c_phone, c_acctbal, c_mktsegment, c_comment, dt])
```

这证实了仅扫描匹配 `c_nationkey = 'US'` 的分区。

### 过滤下推（Filter Pushdown）

过滤下推是针对**日志表**（非主键表）的服务端优化。启用后，服务端会根据每个批次（batch）的列统计信息（最小值、最大值、空值计数）评估过滤谓词，并跳过不可能包含匹配行的整个记录批次。这在不改变查询语义的前提下降低了网络 I/O 和反序列化开销——Flink 仍会在客户端保留过滤器作为安全保障。

> [!NOTE]
>
> 1. 过滤下推要求使用 Arrow 日志格式（`'table.log.format' = 'arrow'`，默认启用）。
> 2. 必须通过 `table.statistics.columns` 表属性显式启用列统计信息。如果未进行此配置，将不会下推任何过滤器。
> 3. 仅在启用统计信息**之后**写入的数据才会包含批次级统计信息。历史数据不会受益于过滤下推。

#### 启用列统计信息

在创建或修改表时设置 `table.statistics.columns` 属性。建议仅指定过滤条件中用到的列以最小化开销：

**Flink SQL**

```sql
-- Recommended: collect statistics only for columns used in filter conditions
CREATE TABLE sensor_data (
    sensor_id INT NOT NULL,
    temperature DOUBLE NOT NULL,
    humidity DOUBLE NOT NULL,
    location STRING NOT NULL,
    ts TIMESTAMP NOT NULL
) WITH (
    'table.statistics.columns' = 'temperature,humidity,location'
);

-- Or use '*' to collect statistics for all supported columns (higher overhead)
ALTER TABLE sensor_data SET ('table.statistics.columns' = '*');
```

统计信息收集支持以下数据类型：`BOOLEAN`、`TINYINT`、`SMALLINT`、`INTEGER`、`BIGINT`、`FLOAT`、`DOUBLE`、`STRING`、`CHAR`、`DECIMAL`、`DATE`、`TIME`、`TIMESTAMP`、`TIMESTAMP_LTZ`。不支持的类型（`BYTES`、`BINARY`、`ARRAY`、`MAP`、`ROW`）会自动排除。

#### 支持的过滤运算符

以下过滤运算符可以下推到服务端：

- `=`、`<>`、`>`、`>=`、`<`、`<=`
- `IN (...)`
- `IS NULL`、`IS NOT NULL`
- `BETWEEN ... AND ...`
- `LIKE 'abc%'`（前缀）、`LIKE '%abc'`（后缀）、`LIKE '%abc%'`（包含）
- `AND` / `OR` 组合条件

过滤表达式中引用的所有列都必须启用统计信息。如果任意引用的列缺少统计信息，该过滤器将不会被下推。

#### 示例

**1. 创建启用了统计信息的表：**

**Flink SQL**

```sql
CREATE TABLE sensor_data (
    sensor_id INT NOT NULL,
    temperature DOUBLE NOT NULL,
    humidity DOUBLE NOT NULL,
    location STRING NOT NULL,
    ts TIMESTAMP NOT NULL
) WITH (
    'table.statistics.columns' = 'temperature,location'
);
```

**2. 带过滤条件的查询：**

**Flink SQL**

```sql
SELECT * FROM sensor_data WHERE temperature > 30.0 AND location = 'warehouse-A';
```

**3. 使用 `EXPLAIN` 验证：**

**Flink SQL**

```sql
EXPLAIN SELECT * FROM sensor_data WHERE temperature > 30.0 AND location = 'warehouse-A';
```

如果过滤下推生效，执行计划中的 `TableSourceScan` 节点将包含一个 `filter=[...]` 子句，显示已下推的谓词。例如：

```text
TableSourceScan(table=[[..., sensor_data, filter=[and(>(temperature, 30.0:DOUBLE), =(location, ...))]]], fields=[...])
```

服务端会根据每个批次的列统计信息评估这些谓词，并跳过不可能包含匹配行的整个记录批次。请注意，该过滤条件也会出现在 Source 上方的 `Calc` 节点中——这是正常现象，因为 Flink 会保留所有过滤器在客户端进行二次校验作为安全保障。

## 批量读取（Batch Read）

### 虚拟表批量读取

`$changelog` 和 `$binlog` 虚拟表支持有界批量扫描。批查询从 `scan.startup.mode` 配置的位置开始，捕获每个分桶的最新 Offset 作为停止 Offset，并在消费完所有有界分片后终止。与流查询不同，它不会等待停止 Offset 捕获之后写入的新变更。

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'batch';

-- Replay changes from a timestamp up to the bounded stopping offsets.
SELECT _change_type, _log_offset, order_id, amount
FROM orders$changelog
/*+ OPTIONS(
  'scan.startup.mode' = 'timestamp',
  'scan.startup.timestamp' = '1705312200000'
) */
ORDER BY _log_offset;

-- Query before/after images from a primary-key table.
SELECT _change_type, `before`, `after`
FROM orders$binlog
WHERE `after`.order_id = 1001
LIMIT 100;
```

`$changelog` 适用于主键表和日志表，而 `$binlog` 仅适用于主键表。有关 Schema、启动模式及有界读取语义的详细信息，请参阅[虚拟表](https://fluss.apache.org/docs/table-design/virtual-tables/#flink-runtime-modes)。

### 主键表的服务端扫描（Server-Side Scan）

默认情况下，对主键表的有界读取会将最新的 KV Snapshot 与其后的 Changelog 范围进行合并。将 `client.scanner.kv.batch-strategy` 设置为 `server-scan` 后，则会直接读取 TabletServer 上的实时 KV 状态，从而避免下载 Snapshot 文件和重放 Changelog。

该模式适用于针对小型主键表的交互式查询——例如支撑几千行数据仪表板的全表扫描。它并非默认策略的通用替代方案。

该选项仅适用于没有可供读取的数据湖 Snapshot 的主键表。对于启用了数据湖且存在数据湖 Snapshot 的主键表，有界读取会执行数据湖 + Fluss 日志的联合读取 (Union Read)，此时不会参考此选项。

#### 示例

**1. 创建主键表：**

**Flink SQL**

```sql
CREATE TABLE pk_table (
    id     INT NOT NULL,
    name   STRING,
    region STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'bucket.num' = '4'
);
```

**2. 写入部分数据：**

**Flink SQL**

```sql
INSERT INTO pk_table VALUES
    (1, 'Alice', 'us-east'),
    (2, 'Bob',   'eu-west'),
    (3, 'Carol', 'ap-south');
```

**3. 在批模式下运行全表扫描：**

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'batch';
SELECT * FROM pk_table /*+ OPTIONS('client.scanner.kv.batch-strategy' = 'server-scan') */;
```

该选项也可以在 `CREATE TABLE` 中设置，但更推荐使用 Hint：作为表属性配置时，它将应用于该表的每一个有界读取器，包括其他用户后续编写的作业。

#### 权衡对比

两种策略都会返回表的当前状态，但在保证和开销上有所不同：

|  | `snapshot-merge`（默认） | `server-scan` |
| --- | --- | --- |
| 可恢复性 | 是——扫描会从 Checkpoint 记录的位置恢复 | 否——分桶会从头重新读取，因此已发送的行会被重复发送 |
| 时间点一致性 | 在规划分片时固定：每个分桶均截断于该时刻的最新 Offset | 按分桶粒度，在该分桶的扫描器打开时固定——读取器到达分桶时才打开 |
| 客户端开销 | 下载 Snapshot 文件并重放 Changelog | 无 |
| 服务端开销 | 除提供 Changelog 读取外无额外开销 | 在负责该分桶的 TabletServer 上维持一个扫描会话 |

由于 `server-scan` 不可恢复，启用了 Checkpoint 的有界 Source（流执行模式下的 `setBounded()` DataStream Source）在恢复后会产生重复数据。批执行模式不进行 Checkpoint，因此不受影响。

每个 `server-scan` 会话驻留在作为分桶主副本（Leader）的 TabletServer 上，并受 `kv.scanner.ttl`（空闲 10 分钟）和 `kv.scanner.max-per-bucket`（每个分桶最多 8 个并发会话）约束。如果 Source 反压时间超过 TTL，其分片将失败；如果并发读取某分桶的查询数超过上限，扫描会话将打开失败。

### Limit 读取

Fluss Source 支持对主键表和日志表执行 Limit 读取，方便预览表中最新的 `N` 条记录。

#### 示例

1. 创建表并准备数据

**Flink SQL**

```sql
CREATE TABLE log_table (
    `c_custkey` INT NOT NULL,
    `c_name` STRING NOT NULL,
    `c_address` STRING NOT NULL,
    `c_nationkey` INT NOT NULL,
    `c_phone` STRING NOT NULL,
    `c_acctbal` DECIMAL(15, 2) NOT NULL,
    `c_mktsegment` STRING NOT NULL,
    `c_comment` STRING NOT NULL
);
```

**Flink SQL**

```sql
INSERT INTO log_table
VALUES (1, 'Customer1', 'IVhzIApeRb ot,c,E', 15, '25-989-741-2988', 711.56, 'BUILDING', 'comment1'),
       (2, 'Customer2', 'XSTf4,NCwDVaWNe6tEgvwfmRchLXak', 13, '23-768-687-3665', 121.65, 'AUTOMOBILE', 'comment2'),
       (3, 'Customer3', 'MG9kdTD2WBHm', 1, '11-719-748-3364', 7498.12, 'AUTOMOBILE', 'comment3');
```

2. 查询表数据

**Flink SQL**

```sql
-- Execute the flink job in batch mode for current session context
SET 'execution.runtime-mode' = 'batch';
```

**Flink SQL**

```sql
SET 'sql-client.execution.result-mode' = 'tableau';
```

**Flink SQL**

```sql
SELECT * FROM log_table LIMIT 10;
```

### 点查（Point Query）

Fluss Source 支持针对主键表的点查，使您能够高效地检索特定记录。目前，该功能仅适用于主键表。

#### 示例

1. 创建表并准备数据

**Flink SQL**

```sql
CREATE TABLE pk_table (
    `c_custkey` INT NOT NULL,
    `c_name` STRING NOT NULL,
    `c_address` STRING NOT NULL,
    `c_nationkey` INT NOT NULL,
    `c_phone` STRING NOT NULL,
    `c_acctbal` DECIMAL(15, 2) NOT NULL,
    `c_mktsegment` STRING NOT NULL,
    `c_comment` STRING NOT NULL,
    PRIMARY KEY (c_custkey) NOT ENFORCED
);
```

**Flink SQL**

```sql
INSERT INTO pk_table
VALUES (1, 'Customer1', 'IVhzIApeRb ot,c,E', 15, '25-989-741-2988', 711.56, 'BUILDING', 'comment1'),
       (2, 'Customer2', 'XSTf4,NCwDVaWNe6tEgvwfmRchLXak', 13, '23-768-687-3665', 121.65, 'AUTOMOBILE', 'comment2'),
       (3, 'Customer3', 'MG9kdTD2WBHm', 1, '11-719-748-3364', 7498.12, 'AUTOMOBILE', 'comment3');
```

2. 查询表数据

**Flink SQL**

```sql
-- Execute the flink job in batch mode for current session context
SET 'execution.runtime-mode' = 'batch';
```

**Flink SQL**

```sql
SET 'sql-client.execution.result-mode' = 'tableau';
```

**Flink SQL**

```sql
SELECT * FROM pk_table WHERE c_custkey = 1;
```

### 聚合（Aggregations）

Fluss Source 在批模式下支持针对**日志表**和**主键表**的 `COUNT(*)` 聚合下推。该功能无需扫描所有记录即可高效计算行数。

#### 日志表示例

**Flink SQL**

```sql
-- Execute the flink job in batch mode for current session context
SET 'execution.runtime-mode' = 'batch';
SET 'sql-client.execution.result-mode' = 'tableau';

SELECT COUNT(*) FROM log_table;
```

#### 主键表示例

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'batch';
SET 'sql-client.execution.result-mode' = 'tableau';

SELECT COUNT(*) FROM pk_table;
```

> [!NOTE]
>
> 主键表的 `COUNT(*)` 下推要求表使用默认的 Changelog 模式（`'table.changelog.image' = 'FULL'`）。配置为 `'table.changelog.image' = 'WAL'` 的表不支持此功能。

## 读取选项

### 起始读取位置

配置项 `scan.startup.mode` 用于指定数据消费的起始位置。Fluss 目前支持以下 `scan.startup.mode` 选项：

- `full`（默认）：对于主键表，先消费全量数据，再消费增量数据；对于日志表，从最早的 Offset 开始消费。
- `earliest`：对于主键表，从最早的 Changelog Offset 开始消费；对于日志表，从最早的日志 Offset 开始消费。
- `latest`：对于主键表，从最新的 Changelog Offset 开始消费；对于日志表，从最新的日志 Offset 开始消费。
- `timestamp`：对于主键表，从指定时间（由配置项 `scan.startup.timestamp` 定义）开始消费 Changelog；对于日志表，从指定时间对应的 Offset 开始消费。

您可以通过 SQL Hint 动态应用扫描参数。例如，以下 SQL 语句在消费 `log_table` 表时临时将 `scan.startup.mode` 设置为 `latest`：

**Flink SQL**

```sql
SELECT * FROM log_table /*+ OPTIONS('scan.startup.mode' = 'latest') */;
```

另外，以下 SQL 语句在消费 `log_table` 表时临时将 `scan.startup.mode` 设置为 `timestamp`：

**Flink SQL**

```sql
-- timestamp mode with microseconds.
SELECT * FROM log_table
/*+ OPTIONS('scan.startup.mode' = 'timestamp',
'scan.startup.timestamp' = '1678883047356') */;
```

**Flink SQL**

```sql
-- timestamp mode with a time string format
SELECT * FROM log_table
/*+ OPTIONS('scan.startup.mode' = 'timestamp',
'scan.startup.timestamp' = '2023-12-09 23:09:12') */;
```

### 停止读取位置

配置项 `scan.bounded.mode` 用于指定 Source 停止读取的位置。除 `unbounded` 以外的有界模式即使在流执行模式下也会使 Source 变为有界：一旦 Source 到达停止位置，作业就会结束（有界流读取）。典型应用场景包括重放日志的有界时间范围、数据回填（Backfill）和归档。

该选项支持日志表、主键表的 Changelog（`earliest`、`latest` 或 `timestamp` 启动模式）以及 `$changelog`/`$binlog` 虚拟表，但不支持主键表的 `full` 启动模式（Snapshot 读取阶段没有有界终点）或数据湖联合读取 (Union Read)。

Fluss 支持以下 `scan.bounded.mode` 选项：

- `unbounded`（默认）：在流执行模式下，Source 永不停止。在批执行模式下，Source 读取至启动时捕获的最新日志 Offset。
- `latest-offset`：Source 在启动时捕获的最新日志 Offset 处停止。在批执行模式下，其行为与 `unbounded` 相同。
- `timestamp`：Source 在提交时间戳大于或等于指定时间（由配置项 `scan.bounded.timestamp` 定义）的第一批记录之前停止，即仅读取提交时间戳小于指定时间的记录。指定时间不得晚于当前时间。

以下 SQL 语句读取 `log_table` 表直到指定时间：

**Flink SQL**

```sql
SELECT * FROM log_table
/*+ OPTIONS('scan.bounded.mode' = 'timestamp',
'scan.bounded.timestamp' = '2023-12-09 23:09:12') */;
```

可以将起始读取位置和停止读取位置组合使用，即使在流执行模式下也能重放日志的指定时间范围：

**Flink SQL**

```sql
SELECT * FROM log_table
/*+ OPTIONS('scan.startup.mode' = 'timestamp',
'scan.startup.timestamp' = '2023-12-09 00:00:00',
'scan.bounded.mode' = 'timestamp',
'scan.bounded.timestamp' = '2023-12-10 00:00:00') */;
```

以下 SQL 语句读取主键表的 Changelog，直至 Source 启动时捕获的最新日志 Offset 后结束：

**Flink SQL**

```sql
SELECT * FROM pk_table
/*+ OPTIONS('scan.startup.mode' = 'earliest',
'scan.bounded.mode' = 'latest-offset') */;
```
