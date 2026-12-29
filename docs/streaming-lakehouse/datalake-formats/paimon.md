<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/ -->

# Paimon

## 简介

[Apache Paimon](https://paimon.apache.org/) 创新性地将数据湖格式与 LSM（Log-Structured Merge-tree）结构相结合，将数据湖架构引入了高效更新能力。要将 Fluss 与 Paimon 集成，必须启用湖仓存储并将 Paimon 配置为湖仓存储。更多详情请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。

## 依赖

Apache Fluss 已将 Paimon 数据湖连接器发布至 Maven Central：

| 组件 | Jar |
| --- | --- |
| Fluss Paimon 数据湖连接器 | [fluss-lake-paimon-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-paimon/1.0.0/fluss-lake-paimon-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-lake-paimon</artifactId>
  <version>1.0.0</version>
</dependency>
```

请使用[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 包。

## 版本兼容性

| 使用场景 | 要求/已测试版本 |
| --- | --- |
| 分层服务（Tiering Service） | Paimon 1.4、2.0（已测试并验证可用） |
| 联合读取（Union Read） | Paimon 1.1、1.2、1.3、1.4、2.0（已测试并验证可用） |
| Java 运行时 | Java 11 或更高版本；Paimon 2.0 未提高 Java 版本要求 |

## 将 Paimon 配置为湖仓存储

关于将 Paimon 配置为湖仓存储的通用指南，请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/) 文档。启动分层服务时，请确保传入 Paimon 特定的配置参数。

### 历史分区访问配置

历史分区访问同时支持点查（lookup）和写入。请在每个 TabletServer 上配置 `datalake.format` 及相关的 `datalake.paimon.*` 选项，并使用与分层服务相同的 Paimon Catalog 和 Warehouse，例如：

**server.yaml**

```yaml
datalake.enabled: true
datalake.format: paimon
datalake.paimon.metastore: filesystem
datalake.paimon.warehouse: /path/to/paimon/warehouse
```

下载 [Fluss Paimon 数据湖连接器](#依赖) 和 [paimon-bundle-2.0.0.jar](https://repo.maven.apache.org/maven2/org/apache/paimon/paimon-bundle/2.0.0/paimon-bundle-2.0.0.jar)，并将其放置到每个 TabletServer 的 `${FLUSS_HOME}/plugins/paimon/` 目录中。同时将任何[所需的 Catalog 或存储 JAR](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/#fluss-server-jars) 放入同一目录。例如，使用 OSS 时，请添加与你的 Paimon 版本匹配的 `paimon-oss-<version>.jar`。修改配置或 JAR 包后，请重启 TabletServer。

### 创建 Paimon 表

当创建或修改表并设置 `'table.datalake.enabled' = 'true'` 选项时，Fluss 默认会自动创建一个具有相同表路径的对应 Paimon 表。新创建的 Paimon 表（**clean** 表）仅包含 Fluss 表的用户自定义列。Fluss 不再向物理 Schema 追加 `__bucket`、`__offset` 和 `__timestamp` 系统列。

> [!NOTE]
>
> 由早期 Fluss 版本创建的 Paimon 表（**legacy** 表）仍包含末尾的三个系统列。这些表**不会**被迁移，并且仍然完全可读可写。Fluss 会根据物理 Schema 自动检测布局——包含系统列的表视为 legacy 表，否则视为 clean 表——因此两种布局可以并存使用，无需任何手动迁移。
> 名称 `__bucket`、`__offset` 和 `__timestamp` 仍保留供 Fluss 内部使用，因此用户列不得使用这些名称。
> 关于升级到创建 clean 表的 Fluss 版本时的滚动升级要求，请参阅[升级说明](https://fluss.apache.org/docs/maintenance/operations/upgrade-notes-1.0/)。

**Flink SQL**

```sql
USE CATALOG fluss_catalog;

CREATE TABLE fluss_order_with_lake (
    `order_key` BIGINT,
    `cust_key` INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    `order_date` DATE,
    `order_priority` STRING,
    `clerk` STRING,
    `ptime` AS PROCTIME(),
    PRIMARY KEY (`order_key`) NOT ENFORCED
 ) WITH (
     'table.datalake.enabled' = 'true',
     'table.datalake.freshness' = '30s'
);
```

数据湖分层服务会持续将数据从 Fluss 分层写入 Paimon。参数 `table.datalake.freshness` 控制 Fluss 向 Paimon 表写入数据的频率。默认情况下，数据新鲜度为 3 分钟。

对于主键表，Paimon 格式中也会生成 Changelog，支持通过 Paimon API 进行流式消费。

### 配置自定义 Paimon 表路径

如需为 Paimon 表使用不同的数据库名或表名，可在创建 Fluss 表时设置以下选项。这些选项目前仅支持 Paimon，用于将 Fluss 表映射到物理 Paimon 数据库名和表名，并不会重命名 Fluss 表：

```sql
'table.datalake.database-name' = 'paimon_database',
'table.datalake.table-name' = 'paimon_table'
```

两个选项均为可选。如果省略其中任一项，则使用对应的 Fluss 数据库名或表名。对于在 Fluss 集群配置数据湖之后创建的表，也可以在启用数据湖的同一条 `ALTER TABLE` 语句中设置这些选项：

```sql
ALTER TABLE fluss_table SET (
  'table.datalake.enabled' = 'true',
  'table.datalake.database-name' = 'paimon_database',
  'table.datalake.table-name' = 'paimon_table'
);
```

在 Fluss 集群配置数据湖之前创建的表不支持修改这些选项。一旦 Paimon 表创建完成（包括自动创建的 Paimon 表），名称映射选项便不可再修改。

### 配置 Paimon 表属性

从 Fluss 0.7 版本开始，你还可以在创建启用数据湖的 Fluss 表时，通过在 Fluss 表属性子句中使用 `paimon.` 前缀来指定 Paimon 表属性。

**Flink SQL**

```sql
CREATE TABLE fluss_order_with_lake (
    `order_key` BIGINT,
    `cust_key` INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    `order_date` DATE,
    `order_priority` STRING,
    `clerk` STRING,
    `ptime` AS PROCTIME(),
    PRIMARY KEY (`order_key`) NOT ENFORCED
 ) WITH (
     'table.datalake.enabled' = 'true',
     'table.datalake.freshness' = '30s',
     'paimon.file.format' = 'orc',
     'paimon.deletion-vectors.enabled' = 'true'
);
```

例如，你可以指定 Paimon 属性 `file.format` 来更改 Paimon 表的文件格式，或者设置 `deletion-vectors.enabled` 来为 Paimon 表启用或禁用 Deletion Vectors。

## 读取表

### 使用 Apache Flink 读取

对于设置了 `'table.datalake.enabled' = 'true'` 选项的表，其数据存在于两层中：一部分保留在 Fluss 中，另一部分已经分层到 Paimon 中。
你可以在该表的两种视图之间进行选择：

- **仅 Paimon 视图**：提供分钟级延迟，但具备更优的分析查询性能。
- **Fluss 与 Paimon 联合视图**：提供秒级延迟，但查询性能可能略有下降。

#### 仅读取 Paimon 中的数据

##### 前置条件

下载与你的 Flink 版本匹配的 [paimon-flink.jar](https://paimon.apache.org/docs/2.0/project/download/)，并将其放置在 `FLINK_HOME/lib` 目录中。

##### 读取 Paimon 数据

要仅读取存储在 Paimon 中的数据，请在表名后添加 `$lake` 后缀。以下示例展示了该用法：

**Flink SQL**

```sql
-- 假设有一张名为 `orders` 的表

-- 从 Paimon 读取
SELECT COUNT(*) FROM orders$lake;
```

**Flink SQL**

```sql
-- 还可以查询系统表
SELECT * FROM orders$lake$snapshots;
```

在查询中指定 `$lake` 后缀后，该表的行为与标准 Paimon 表完全一致，并继承其所有能力。
这使你可以充分利用 Flink 对 Paimon 的查询支持和优化，例如查询系统表、时间旅行（time travel）等。
更多信息请参阅 Paimon 的 [SQL 查询文档](https://paimon.apache.org/docs/2.0/flink/sql-query/#sql-query)。

#### 联合读取（Union Read）Fluss 和 Paimon 中的数据

##### 前置条件

下载 [fluss-lake-paimon-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-paimon/1.0.0/fluss-lake-paimon-1.0.0.jar) 和 [paimon-bundle-2.0.0.jar](https://repo.maven.apache.org/maven2/org/apache/paimon/paimon-bundle/2.0.0/paimon-bundle-2.0.0.jar)，并将其放置到 `${FLINK_HOME}/lib` 目录中。

##### 联合读取（Union Read）

要读取包含 Fluss（实时）和 Paimon（历史）数据的完整数据集，只需直接查询不带任何后缀的表即可。示例如下：

**Flink SQL**

```sql
-- 将执行模式设置为 streaming 或 batch，此处以 batch 为例
SET 'execution.runtime-mode' = 'batch';

-- 查询将联合读取 Fluss 和 Paimon 中的数据
SELECT SUM(order_count) AS total_orders FROM ads_nation_purchase_power;
```

它同时支持批处理模式和流处理模式，使用 Paimon 提供历史数据，使用 Fluss 提供实时数据：

- **批处理模式**：由于需要合并来自 Paimon 和 Fluss 的行，查询可能比仅从 Paimon 读取略慢，但它会返回最新的结果。由于数据持续写入，多次执行查询可能会产生不同的输出。
- **流处理模式**：Flink 首先读取最新的 Paimon Snapshot（通过分层服务分层生成），然后从与该 Snapshot 对齐的日志 Offset 开始切换至 Fluss 继续读取，从而保证精确一次语义。这种设计使 Fluss 集群只需保留数据集的一小部分即可降低成本，同时由 Paimon 在需要时提供完整的历史数据源。

数据保留的关键行为：

- **已过期的 Fluss 日志数据**（由 `table.log.ttl` 控制）：如果之前已完成分层，仍可通过 Paimon 访问
- **分区表中已清理的分区**（由 `table.auto-partition.num-retention` 控制）：如果之前已完成分层，仍可通过 Paimon 访问

### 使用其他引擎读取

由于从 Fluss 分层到 Paimon 的数据以标准 Paimon 表的形式存储，你可以使用任何支持 Paimon 的引擎进行读取。以下是使用 [StarRocks](https://paimon.apache.org/docs/2.0/ecosystem/starrocks/) 的示例：

首先，在 StarRocks 中创建一个 Paimon Catalog：

**StarRocks SQL**

```sql
CREATE EXTERNAL CATALOG paimon_catalog
PROPERTIES (
       "type" = "paimon",
       "paimon.catalog.type" = "filesystem",
       "paimon.catalog.warehouse" = "/tmp/paimon_data_warehouse"
);
```

> **注意**：`paimon.catalog.type` 和 `paimon.catalog.warehouse` 的配置值必须与在 `server.yaml` 中将 Paimon 配置为 Fluss 湖仓存储时使用的值一致。

然后，就可以使用 StarRocks 查询 `orders` 表：

**StarRocks SQL**

```sql
-- 该表位于 `fluss` 数据库中
SELECT COUNT(*) FROM paimon_catalog.fluss.orders;
```

**StarRocks SQL**

```sql
-- 查询系统表以查看表的快照信息
SELECT * FROM paimon_catalog.fluss.enriched_orders$snapshots;
```

## Schema 演进

由 Fluss 管理的 Paimon 表的 Schema 必须始终通过 Fluss 进行演进。当你使用 `ALTER TABLE ... ADD` 向 Fluss 表添加列时（请参阅[添加列](https://fluss.apache.org/docs/engine-flink/ddl/#add-columns)），新列会作为可空列追加到末尾，且 Fluss 会在同一条 `ALTER TABLE` 语句中对 Paimon 表应用相同的变更，从而保持两者的 Schema 同步。

> [!WARNING]
>
> 切勿通过外部引擎修改由 Fluss 管理的 Paimon 表的 Schema，例如通过 Spark 或 Doris 在 Paimon 表上添加列。分层服务要求 Paimon 表的用户列与 Fluss 表的 Schema 保持一致。一旦 Paimon 表包含 Fluss 表中不存在的列，分层写入该表记录时可能会失败并报类似如下错误：
>
> ```text
> Caused by: java.io.IOException: Failed to write Fluss record to Paimon.
> Caused by: java.lang.IllegalStateException: Field 18 is NULL because Paimon schema is wider than Fluss record.
> ```
>
> 此后，分层作业将持续失败并循环重启，在 Flink UI 中不断在 RUNNING 和 RESTARTING 状态之间切换，直到两者的 Schema 重新匹配。重启循环还会中断同一作业所服务的其他表的分层进度。添加列是最常见的触发原因，但任何导致 Schema 分歧的外部变更都会以同样的方式中断分层，只是报错信息可能有所不同。
> 不会发生数据丢失或损坏，无法分层的记录在 Fluss 中仍然可读。不过，Fluss 会保留日志数据直到其完成分层，因此该表的日志保留清理机制实际上会被暂停，存储占用会持续增长，直到 Schema 重新一致。请及时修复该不匹配问题。
> 恢复方法是将两个 Schema 重新恢复一致。如需保留外部添加的列，可在 Fluss 表上执行匹配的 `ALTER TABLE ... ADD` 语句。当 Paimon 表中预期位置已存在该列时，Fluss 会完成变更而不修改 Paimon 表。如果因 Schema 无法调和导致 Fluss 拒绝该语句，请先从 Paimon 表中删除外部添加的列；如仍需要该列，随后再通过 Fluss 添加。一旦 Schema 一致，分层作业会在下一次自动重启时恢复，待处理的记录也会完整分层。如果在此期间你取消了分层作业，请重新提交。

## 调整分桶数

对于以 Paimon 作为数据湖格式且启用了数据湖的 Fluss 表，`ALTER TABLE ... SET ('bucket.num' = N)` 同样会传播到 Paimon 表：在同一条语句中，会在提交 Fluss 侧元数据之前更新 Paimon 表的 `bucket` 选项（如果传播失败，整条 `ALTER TABLE` 语句将失败，两侧均不会发生变更）。与 Fluss 侧一致，新的分桶数仅对之后创建的分区生效——已有分区保持原有分桶数，不会重写任何已有数据或数据湖文件。完整语义与限制请参阅[为未来分区调整分桶数](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/#rescaling-bucket-count-for-future-partitions)。

## 数据类型映射

与 Paimon 集成时，Fluss 会自动在 Fluss 数据类型与 Paimon 数据类型之间进行转换。
下表展示了 [Fluss 数据类型](https://fluss.apache.org/docs/table-design/data-types/)与 Paimon 数据类型的映射关系：

| Fluss 数据类型 | Paimon 数据类型 |
| --- | --- |
| BOOLEAN | BOOLEAN |
| TINYINT | TINYINT |
| SMALLINT | SMALLINT |
| INT | INT |
| BIGINT | BIGINT |
| FLOAT | FLOAT |
| DOUBLE | DOUBLE |
| DECIMAL | DECIMAL |
| STRING | STRING |
| CHAR | CHAR |
| DATE | DATE |
| TIME | TIME |
| TIMESTAMP | TIMESTAMP |
| TIMESTAMP WITH LOCAL TIMEZONE | TIMESTAMP WITH LOCAL TIMEZONE |
| BINARY | BINARY |
| BYTES | BYTES |
| ARRAY<t> | ARRAY<t> |
| MAP<kt, vt> | MAP<kt, vt> |
| ROW<n0 t0, n1 t1, ...><br>ROW<n0 t0 'd0', n1 t1 'd1', ...> | ROW<n0 t0, n1 t1, ...><br>ROW<n0 t0 'd0', n1 t1 'd1', ...> |

## 快照元数据

Fluss 会在 Paimon Snapshot 中添加特定元数据以便追溯：

- **commit-user**：设置为 `__fluss_lake_tiering`，用于标识由 Fluss 生成的快照
- **fluss-offsets**：包含 Fluss 分桶 Offset 映射的 JSON 字符串，用于跟踪分层进度

#### 非分区表

对于非分区表，`fluss-offsets` 的元数据结构如下：

```json
[
  {"bucket": 0, "offset": 1234},
  {"bucket": 1, "offset": 5678},
  {"bucket": 2, "offset": 9012}
]
```

#### 分区表

对于分区表，元数据结构包含分区信息：

```json
[
  {
    "partition_name": "date=2025",
    "partition_id": 0,
    "bucket": 0,
    "offset": 3
  },
  {
    "partition_name": "date=2025",
    "partition_id": 1,
    "bucket": 0,
    "offset": 3
  }
]
```

#### 元数据字段说明

| 字段 | 说明 | 示例 |
| --- | --- | --- |
| `partition_id` | 分区在 Fluss 中的唯一标识符 | `0`, `1` |
| `bucket` | 分区内的分桶标识符 | `0`, `1`, `2` |
| `partition_name` | 可读的分区名称 | `"date=2025"`, `"date=2026"` |
| `offset` | 分区日志中的 Offset | `3`, `1000` |
