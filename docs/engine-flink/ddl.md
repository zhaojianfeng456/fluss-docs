<!-- Source: https://fluss.apache.org/docs/engine-flink/ddl/ -->

# Flink DDL

## 创建 Catalog

Fluss 支持通过 Fluss Catalog 创建和管理表。

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
  'type' = 'fluss',
  'bootstrap.servers' = 'fluss-server-1:9123'
);
```

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

使用 Fluss Catalog 时可设置以下属性：

| 选项 | 是否必需 | 默认值 | 说明 |
| --- | --- | --- | --- |
| type | 必需 | (无) | Catalog 类型，此处必须为 `'fluss'`。 |
| bootstrap.servers | 必需 | (无) | 以逗号分隔的 Fluss 服务端地址列表。 |
| default-database | 可选 | fluss | 切换到此 Catalog 时使用的默认数据库。 |
| client.security.protocol | 可选 | PLAINTEXT | 与服务端通信使用的安全协议。目前仅支持 `PLAINTEXT` 和 `SASL`，配置值不区分大小写。 |
| `client.security.{protocol}.*` | 可选 | (无) | 特定认证协议的客户端配置属性，例如 `client.security.sasl.jaas.config`。更多详情请参阅[身份认证](https://fluss.apache.org/docs/security/authentication/)。 |
| `{lake-format}.*` | 可选 | (无) | 传递给数据湖 Catalog 的额外属性。适用于配置敏感设置，例如数据湖 Catalog 认证所需的用户名和密码，如 `paimon.jdbc.password = pass`。 |

以下语句假设已使用 `USE CATALOG <catalog_name>` 语句将当前 Catalog 切换为 Fluss Catalog。

## 创建数据库

默认情况下，FlussCatalog 在 Flink 中使用 `fluss` 数据库。您可以使用以下示例创建一个独立的数据库，以避免在默认的 `fluss` 数据库下创建表：

**Flink SQL**

```sql
CREATE DATABASE my_db;
```

**Flink SQL**

```sql
USE my_db;
```

## 删除数据库

要删除数据库（此操作也会删除该数据库中的所有表）：

**Flink SQL**

```sql
-- Flink doesn't allow drop current database, switch to Fluss default database
USE fluss;
```

**Flink SQL**

```sql
-- drop the database
DROP DATABASE my_db;
```

## 创建表

### 主键表

以下 SQL 语句将创建一个[主键表](https://fluss.apache.org/docs/table-design/table-types/pk-table/)，其主键由 `shop_id` 和 `user_id` 组成。

**Flink SQL**

```sql
CREATE TABLE my_pk_table (
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT,
  PRIMARY KEY (shop_id, user_id) NOT ENFORCED
) WITH (
  'bucket.num' = '4'
);
```

### 日志表

以下 SQL 语句通过不指定主键子句来创建一个[日志表](https://fluss.apache.org/docs/table-design/table-types/log-table/)。

**Flink SQL**

```sql
CREATE TABLE my_log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
) WITH (
  'bucket.num' = '8'
);
```

### 分区（主键/日志）表

> [!NOTE]
>
> 1. 目前，Fluss 仅支持 `STRING` 类型的分区字段。
> 2. 对于分区主键表，分区字段（本例中为 `dt`）必须是主键（本例中为 `dt, shop_id, user_id`）的子集。

以下 SQL 语句在 Fluss 中创建一个分区主键表：

**Flink SQL**

```sql
CREATE TABLE my_part_pk_table (
  dt STRING,
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT,
  PRIMARY KEY (dt, shop_id, user_id) NOT ENFORCED
) PARTITIONED BY (dt);
```

以下 SQL 语句在 Fluss 中创建一个分区日志表：

**Flink SQL**

```sql
CREATE TABLE my_part_log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING,
  dt STRING
) PARTITIONED BY (dt);
```

> [!NOTE]
>
> Fluss 分区表支持动态分区创建，这意味着您可以直接向分区写入数据而无需预先创建分区。使用 `INSERT INTO` 语句向分区表写入数据时，如果分区不存在，Fluss 会自动创建该分区。更多详情请参阅[动态分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#dynamic-partitioning)。如有需要，您仍然可以使用[添加分区](https://fluss.apache.org/docs/engine-flink/ddl/#add-partition)语句手动添加分区。

#### 多字段分区表

Fluss 还支持[多字段分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#multi-field-partitioned-tables)，以下 SQL 语句在 Fluss 中创建一个多字段分区日志表：

**Flink SQL**

```sql
CREATE TABLE my_multi_fields_part_log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING,
  dt STRING,
  nation STRING
) PARTITIONED BY (dt, nation);
```

#### 自动分区（主键/日志）表

Fluss 还支持创建自动分区（主键/日志）表。以下 SQL 语句在 Fluss 中创建一个自动分区主键表：

**Flink SQL**

```sql
CREATE TABLE my_auto_part_pk_table (
  dt STRING,
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT,
  PRIMARY KEY (dt, shop_id, user_id) NOT ENFORCED
) PARTITIONED BY (dt) WITH (
  'bucket.num' = '4',
  'table.auto-partition.enabled' = 'true',
  'table.auto-partition.time-unit' = 'day'
);
```

以下 SQL 语句在 Fluss 中创建一个自动分区日志表：

**Flink SQL**

```sql
CREATE TABLE my_auto_part_log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING,
  dt STRING
) PARTITIONED BY (dt) WITH (
  'bucket.num' = '8',
  'table.auto-partition.enabled' = 'true',
  'table.auto-partition.time-unit' = 'hour'
);
```

有关自动分区（主键/日志）表的更多详细信息，请参阅[自动分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#auto-partitioning)。

### 选项

创建表时在 `WITH` 参数中支持的选项列于[连接器选项](https://fluss.apache.org/docs/engine-flink/options/)页面。

## Create Table Like

要创建与另一张表具有相同 Schema、分区和表属性的表，请使用 `CREATE TABLE LIKE`。

**Flink SQL**

```sql
-- there is a temporary datagen table
CREATE TEMPORARY TABLE datagen (
    user_id BIGINT,
    item_id BIGINT,
    behavior STRING,
    dt STRING,
    hh STRING
) WITH (
    'connector' = 'datagen',
    'rows-per-second' = '10'
);
```

**Flink SQL**

```sql
-- creates Fluss table which derives the metadata from the temporary table excluding options
CREATE TABLE my_table LIKE datagen (EXCLUDING OPTIONS);
```

更多详情请参阅 [Flink CREATE TABLE](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/create/#like) 文档。

## 删除表

要删除表，请运行：

**Flink SQL**

```sql
DROP TABLE my_table;
```

此操作将完全删除 Fluss 集群中该表的所有数据。

## 修改表（Alter Table）

### 添加列

Fluss 允许您通过添加新列来演进表的 Schema。这是一个轻量级的纯元数据操作，具有以下优势：

- **零数据重写**：添加列不需要重写或迁移现有数据文件。
- **即时执行**：无论表大小如何，操作均可在毫秒级完成。
- **高可用性**：在 Schema 演进期间，表保持在线且完全可访问，不会中断活跃客户端。

目前，该功能具有以下特性：

- **位置**：新列始终追加到现有列列表的末尾。
- **可空性**：为确保与现有数据兼容，只能向现有表添加可为空（nullable）的列。
- **类型支持**：您可以添加任意数据类型的列，包括复杂类型，例如 `ROW`、`MAP` 和 `ARRAY`。

目前存在以下限制，未来版本将予以支持：

- **嵌套字段**：不支持在现有嵌套 `ROW` 内部添加字段。此类操作归类为“更新列类型”，将在未来版本中支持。
- **AUTO INCREMENT**：不支持通过 `ALTER TABLE` 添加 `AUTO_INCREMENT` 列；此类列必须在创建表时定义。

您可以使用 `ALTER TABLE` 语句添加单列或多列：

**Flink SQL**

```sql
-- Add a single column at the end of the table
ALTER TABLE my_table ADD user_email STRING COMMENT 'User email address';

-- Add multiple columns at the end of the table
ALTER TABLE MyTable ADD (
    user_email STRING COMMENT 'User email address',
    order_quantity INT
);
```

> [!NOTE]
>
> 对于在 Paimon 或 Iceberg 湖仓上启用了 `'table.datalake.enabled' = 'true'` 的表，Fluss 在执行 `ALTER TABLE` 语句时也会将新增列应用到对应的数据湖表中，以保持两者的 Schema 同步。目前尚不支持对启用了数据湖的 Hudi 和 Lance 表添加列。切勿通过外部引擎直接向数据湖表添加列，因为数据湖表 Schema 与 Fluss 表 Schema 不一致会导致分层服务（Tiering Service）停止。详情请参阅 [Schema 演进](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/#schema-evolution)。

### 添加 Watermark

假设 `my_table` 已包含名为 `ts` 的时间戳列，以下 SQL 将添加策略为 `ts - INTERVAL '10' SECOND` 的 Watermark，随后 `ts` 列将作为该表的事件时间属性使用：

**Flink SQL**

```sql
ALTER TABLE my_table ADD WATERMARK FOR ts AS ts - INTERVAL '10' SECOND;
```

### 删除 Watermark

以下 SQL 将删除表 `my_table` 的 Watermark：

**Flink SQL**

```sql
ALTER TABLE my_table DROP WATERMARK;
```

### 修改 Watermark

以下 SQL 将 Watermark 策略修改为 `ts - INTERVAL '20' SECOND`：

**Flink SQL**

```sql
ALTER TABLE my_table MODIFY WATERMARK FOR ts AS ts - INTERVAL '20' SECOND;
```

### 设置属性（SET properties）

`SET` 语句允许用户为指定表配置一个或多个连接器选项，包括[存储选项](https://fluss.apache.org/docs/engine-flink/options/#storage-options)。如果表中已配置某个选项，它将被新值覆盖。

使用 `SET` 修改[存储选项](https://fluss.apache.org/docs/engine-flink/options/#storage-options)时，Fluss 集群会将更改动态应用到表中。这对于在不重建表的情况下修改表行为非常有用。

**支持修改的选项**

- 除 `bootstrap.servers` 以外的所有[读取选项](https://fluss.apache.org/docs/engine-flink/options/#read-options)、[写入选项](https://fluss.apache.org/docs/engine-flink/options/#write-options)、[点查选项](https://fluss.apache.org/docs/engine-flink/options/#lookup-options)和[其他选项](https://fluss.apache.org/docs/engine-flink/options/#other-options)。
- `bucket.num`：设置目标分桶数。对于分区表，新值仅适用于新创建的分区；现有分区保留其原始分桶数。不支持非分区表、使用聚合合并引擎的表或启用了历史分区的表，且在启用数据湖的表中仅支持 Paimon。有关完整语义、示例及运维指导，请参阅[调整未来分区的分桶数](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/#rescaling-bucket-count-for-future-partitions)。
- 以下[存储选项](https://fluss.apache.org/docs/engine-flink/options/#storage-options)：
  - `table.datalake.enabled`：为表启用或禁用湖仓存储。
  - `table.datalake.historical-partition.enabled`：启用或禁用[历史分区访问](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#historical-partition-access)，包括向过期分区写入数据以及查询过期分区数据。
  - `table.datalake.freshness`：设置湖仓存储的数据新鲜度。
  - `table.log.tiered.local-segments`：设置启用分层存储时在本地保留的日志段数量。
  - `table.auto-partition.num-retention`：设置自动分区保留的历史分区数量。
  - `table.auto-partition.num-precreate`：设置自动分区预创建的未来分区数量。

**Flink SQL**

```sql
-- Change the bucket count for a partitioned table (applies to new partitions only)
ALTER TABLE my_table SET ('bucket.num' = '8');

-- Enable lakehouse storage for the table
ALTER TABLE my_table SET ('table.datalake.enabled' = 'true');

-- Set the freshness to 5 minutes for lakehouse storage
ALTER TABLE my_table SET ('table.datalake.freshness' = '5min');

-- Set the number of local segments to retain to 5
ALTER TABLE my_table SET ('table.log.tiered.local-segments' = '5');
```

**限制**

- 如果表已启用湖仓存储（`table.datalake.enabled`），则无法再次修改带有湖仓格式前缀的选项（例如 `paimon.*`）。
- 修改 `table.datalake.historical-partition.enabled` 后，请重启需要访问历史分区的现有写入作业和点查作业，以便客户端加载更新后的表配置。

### 重置属性（RESET properties）

将一个或多个连接器选项（包括[存储选项](https://fluss.apache.org/docs/engine-flink/options/#storage-options)）重置为其默认值。

以下示例演示了将表上的 `table.datalake.enabled` 选项重置为默认值 `false`：

**Flink SQL**

```sql
ALTER TABLE my_table RESET ('table.datalake.enabled');
```

## 添加分区

Fluss 支持通过 Fluss Catalog 手动向现有分区表添加分区。如果指定的分区不存在，Fluss 将创建该分区。如果指定的分区已存在，Fluss 将忽略该请求或抛出异常。

要添加分区，请运行：

**Flink SQL**

```sql
-- Add a partition to a single field partitioned table
ALTER TABLE my_part_pk_table ADD PARTITION (dt = '2025-03-05');

-- Add a partition to a multi-field partitioned table
ALTER TABLE my_multi_fields_part_log_table ADD PARTITION (dt = '2025-03-05', nation = 'US');
```

更多详情请参阅 [Flink ALTER TABLE(ADD)](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/alter/#add) 文档。

## 查看分区

要查看分区表的所有分区，请运行：

**Flink SQL**

```sql
SHOW PARTITIONS my_part_pk_table;
```

对于多字段分区表，您可以使用带有**部分**或**完整**分区字段条件的 `SHOW PARTITIONS` 命令来列出匹配的分区：

**Flink SQL**

```sql
-- Show partitions using a partial partition filter
SHOW PARTITIONS my_multi_fields_part_log_table PARTITION (dt = '2025-03-05');

-- Show partitions using a full partition filter
SHOW PARTITIONS my_multi_fields_part_log_table PARTITION (dt = '2025-03-05', nation = 'US');
```

更多详情请参阅 [Flink SHOW PARTITIONS](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/show/#show-partitions) 文档。

## 删除分区

Fluss 还支持通过 Fluss Catalog 手动从现有分区表中删除分区。如果指定的分区不存在，Fluss 将忽略该请求或抛出异常。

要删除分区，请运行：

**Flink SQL**

```sql
-- Drop a partition from a single field partitioned table
ALTER TABLE my_part_pk_table DROP PARTITION (dt = '2025-03-05');

-- Drop a partition from a multi-field partitioned table
ALTER TABLE my_multi_fields_part_log_table DROP PARTITION (dt = '2025-03-05', nation = 'US');
```

更多详情请参阅 [Flink ALTER TABLE(DROP)](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/alter/#drop) 文档。

## 物化表（Materialized Table）

### 概述

Flink 物化表（Materialized Table）是 Flink SQL 中引入的一种新表类型，旨在简化批处理和流处理数据管道的开发。通过在创建时定义数据新鲜度（Freshness）和查询语句，Flink 会自动推导表 Schema 并生成刷新管道以维持所需的新鲜度级别。这为实时和批处理工作负载提供了统一且一致的开发体验。更多信息请参阅 [Flink Materialized Table](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/materialized-table/overview) 文档。

从 Fluss 0.8 版本开始支持 Flink 物化表，这可以显著降低使用 Apache Flink 和 Fluss 构建实时数据管道的成本。Fluss 中的物化表实现为带有特殊元数据（用于标识其为物化表）的常规 Fluss 表。

### 创建物化表

使用 `CREATE MATERIALIZED TABLE` 语句结合新鲜度间隔和查询定义来创建物化表：

**Flink SQL**

```sql
CREATE MATERIALIZED TABLE shop_summary
FRESHNESS = INTERVAL '5' SECOND
AS SELECT 
  DATE_FORMAT(order_time, 'yyyy-MM-dd') AS order_date,
  shop_id,
  COUNT(*) AS order_count,
  SUM(amount) AS total_amount
FROM orders
GROUP BY DATE_FORMAT(order_time, 'yyyy-MM-dd'), shop_id;
```

#### 支持的刷新模式

Apache Fluss 目前支持物化表的 **CONTINUOUS**（持续）刷新模式，即物化表会被持续刷新。**FULL**（全量）刷新模式将在未来版本中支持。

#### Schema 定义

物化表的 Schema 会根据查询定义自动推导。您无法手动指定列名和类型——它们均由 `SELECT` 语句推导得出。

**Flink SQL**

```sql
-- The schema will be automatically inferred as:
-- order_date: STRING
-- shop_id: BIGINT  
-- order_count: BIGINT
-- total_amount: BIGINT
CREATE MATERIALIZED TABLE daily_sales
FRESHNESS = INTERVAL '1' MINUTE
AS SELECT 
  DATE_FORMAT(created_at, 'yyyy-MM-dd') AS order_date,
  shop_id,
  COUNT(*) AS order_count,
  SUM(amount) AS total_amount
FROM sales_events
GROUP BY DATE_FORMAT(created_at, 'yyyy-MM-dd'), shop_id;
```

### 修改物化表

您可以暂停和恢复物化表以控制其刷新行为：

#### 暂停物化表

**Flink SQL**

```sql
ALTER MATERIALIZED TABLE shop_summary SUSPEND;
```

此操作会停止物化表的自动刷新并保存当前状态。

#### 恢复物化表

**Flink SQL**

```sql
ALTER MATERIALIZED TABLE shop_summary RESUME;
```

此操作会从上次保存的状态恢复物化表的自动刷新。

### 删除物化表

要删除物化表：

**Flink SQL**

```sql
DROP MATERIALIZED TABLE shop_summary;
```

此操作将删除物化表并停止后台刷新作业。

### 物化表选项

物化表支持与常规 Fluss 表相同的表选项，包括分区和分桶：

**Flink SQL**

```sql
CREATE MATERIALIZED TABLE partitioned_summary
FRESHNESS = INTERVAL '10' SECOND
AS SELECT 
  dt,
  shop_id,
  COUNT(*) AS order_count
FROM orders
GROUP BY dt, shop_id
PARTITIONED BY (dt)
WITH (
  'bucket.num' = '4'
);
```

### 限制

- 仅支持持续刷新（CONTINUOUS）模式
- Schema 自动从查询语句推导
- 物化表作为带有特殊元数据的常规 Fluss 表进行存储
