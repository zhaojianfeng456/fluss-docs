<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/ -->

# Iceberg

## 简介

[Apache Iceberg](https://iceberg.apache.org/) 是一种面向超大规模分析数据集的开放表格式，为数据湖提供 ACID 事务、Schema 演进和高效的数据组织能力。要将 Fluss 与 Iceberg 集成，必须启用湖仓存储并将 Iceberg 配置为湖仓存储。更多详情请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。

> **注意**：Iceberg 需要 JDK 11 或更高版本。请确保你的 Fluss 部署以及用于分层服务的 Flink 集群均运行在 JDK 11+ 环境上。

## 依赖

Apache Fluss 已将 Iceberg 数据湖连接器发布至 Maven Central：

| 组件 | Jar |
| --- | --- |
| Fluss Iceberg 数据湖连接器 | [fluss-lake-iceberg-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-iceberg/1.0.0/fluss-lake-iceberg-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-lake-iceberg</artifactId>
  <version>1.0.0</version>
</dependency>
```

请使用[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 包。

## 将 Iceberg 配置为湖仓存储

### 在集群配置中配置 Iceberg

要将 Iceberg 配置为湖仓存储，必须在 `server.yaml` 中添加以下配置：

```yaml
# Iceberg 配置
datalake.format: iceberg

# Iceberg 的 Catalog 配置，假设使用 Hadoop Catalog
datalake.iceberg.type: hadoop
datalake.iceberg.warehouse: /tmp/iceberg
```

#### 配置处理机制

Fluss 会剥离 `datalake.iceberg.` 前缀，并使用去掉前缀后的配置来初始化 Iceberg Catalog。

这种方式支持在初始化 Iceberg Catalog 时传入自定义配置。有关可用的 Catalog 配置项，请参阅 [Iceberg Catalog Properties](https://iceberg.apache.org/docs/1.10.1/configuration/#catalog-properties)。

#### 支持的 Catalog 类型

Fluss 支持所有兼容 Iceberg 的 Catalog 类型：

**内置 Catalog 类型：**

- `hive` - Hive Metastore Catalog（请参阅 [Hive Metastore](https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/hive/)）
- `hadoop` - Hadoop Catalog
- `rest` - REST Catalog（请参阅 [Lakekeeper](https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/lakekeeper/) 和 [Polaris](https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/polaris/)）
- `glue` - AWS Glue Catalog（请参阅 [AWS Glue](https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/glue/)）
- `nessie` - Nessie Catalog
- `jdbc` - JDBC Catalog

**自定义 Catalog 实现：** 对于其他 Catalog 类型，可以使用以下配置：

```yaml
datalake.iceberg.catalog-impl: <your_iceberg_catalog_impl_class_name>
```

**示例 - Snowflake Catalog：**

```yaml
datalake.iceberg.catalog-impl: org.apache.iceberg.snowflake.SnowflakeCatalog
```

#### 前置条件

##### 1. Hadoop 依赖配置

某些 Catalog（如 `hadoop`、`hive` Catalog）需要 Hadoop 相关类。请确保 Hadoop 相关类位于你的 classpath 中。

**方式一：使用已有 Hadoop 环境（推荐）**

```bash
export HADOOP_CLASSPATH=`hadoop classpath`
```

在启动 Fluss 之前导出 Hadoop classpath，这样 Fluss 即可自动从本机加载 Hadoop 依赖。

**方式二：下载预打包的 Hadoop JAR**

- 下载：[hadoop-apache-3.3.5-2.jar](https://repo1.maven.org/maven2/io/trino/hadoop/hadoop-apache/3.3.5-2/hadoop-apache-3.3.5-2.jar)
- 将该 JAR 文件放入 `FLUSS_HOME/plugins/iceberg/` 目录中

**方式三：下载完整 Hadoop 安装包**

- 下载：[hadoop-3.3.5.tar.gz](https://archive.apache.org/dist/hadoop/common/hadoop-3.3.5/hadoop-3.3.5.tar.gz)
- 解压并配置 `HADOOP_CLASSPATH`：

```bash
# 下载并解压 Hadoop
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.3.5/hadoop-3.3.5.tar.gz
tar -xzf hadoop-3.3.5.tar.gz

# 将 HADOOP_HOME 设置为解压后的目录
export HADOOP_HOME=$(pwd)/hadoop-3.3.5

# 使用下载的 Hadoop 设置 HADOOP_CLASSPATH
export HADOOP_CLASSPATH=`$HADOOP_HOME/bin/hadoop classpath`
```

##### 2. 自定义 Catalog 实现

Fluss 仅内置了包含在 `iceberg-core` 模块中的 Catalog 实现。对于未内置在 `iceberg-core` 模块中的其他 Catalog 实现（例如 Hive Catalog），必须将对应的 JAR 文件放入 `FLUSS_HOME/plugins/iceberg/` 目录中。

##### 3. 版本兼容性

Fluss 内置的 Iceberg 版本基于 `1.10.1`。请确保你添加的 JAR 包与 `Iceberg-1.10.1` 兼容。

#### 注意事项

- 确保所有 JAR 文件均与 Iceberg 1.10.1 兼容
- 如果使用已有 Hadoop 环境，建议通过 `HADOOP_CLASSPATH` 环境变量加载
- 修改配置后需重启 Fluss 服务使其生效

### 启动到 Iceberg 的分层服务

要将 Fluss 的数据分层写入 Iceberg，必须启动数据湖分层服务。相关操作指南可参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。虽然该文档以 Paimon 为例，但其流程同样适用于 Iceberg。

#### 前置条件：Hadoop 依赖

**重要**：Iceberg 对 Hadoop 有强依赖。在启动分层服务之前，必须确保 Hadoop 相关类位于 classpath 中。

##### 方式一：使用已有 Hadoop 环境（推荐）

如果已安装 Hadoop 环境：

```bash
# 导出 Hadoop classpath
export HADOOP_CLASSPATH=`hadoop classpath`
```

在启动 Flink 集群前导出 Hadoop classpath。这种方式可让 Flink 自动从现有安装环境中加载 Hadoop 依赖。

##### 方式二：下载预打包的 Hadoop JAR

如果没有 Hadoop 环境，请下载所需的 JAR 包：

```bash
# 下载预打包的 Hadoop JAR
wget https://repo1.maven.org/maven2/io/trino/hadoop/hadoop-apache/3.3.5-2/hadoop-apache-3.3.5-2.jar

# 放入 Flink 的 lib 目录
cp hadoop-apache-3.3.5-2.jar ${FLINK_HOME}/lib/
```

##### 方式三：下载完整 Hadoop 安装包

```bash
# 下载并解压 Hadoop
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.3.5/hadoop-3.3.5.tar.gz
tar -xzf hadoop-3.3.5.tar.gz

# 将 HADOOP_HOME 设置为解压后的目录
export HADOOP_HOME=$(pwd)/hadoop-3.3.5
export HADOOP_CLASSPATH=`$HADOOP_HOME/bin/hadoop classpath`
```

#### 准备所需 JAR 包

请按照以下依赖管理指南准备所需 JAR 包：

##### 1. 核心 Fluss 组件

- **Fluss Flink 连接器**：将 Fluss Flink 连接器 JAR 放入 `${FLINK_HOME}/lib` —— 所有受支持的 Flink 版本请参阅[依赖](https://fluss.apache.org/docs/engine-flink/getting-started/#dependencies)。
  - 对于 Flink 1.20：[fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)

##### 2. 远程存储支持

如果使用了远程存储，请下载对应的 Fluss 文件系统 JAR 并放入 `${FLINK_HOME}/lib`：

- **Amazon S3**：参阅 [S3 依赖](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/s3/#dependencies)
- **Aliyun OSS**：参阅 [OSS 依赖](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/oss/#dependencies)
- **HDFS**：参阅 [HDFS 依赖](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/hdfs/#dependencies)

##### 3. Iceberg 数据湖连接器

- **Fluss Lake Iceberg**：将 [fluss-lake-iceberg-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-iceberg/1.0.0/fluss-lake-iceberg-1.0.0.jar) 放入 `${FLINK_HOME}/lib`

##### 4. Iceberg Catalog 依赖

将你所使用的 Iceberg Catalog 所需的 JAR 包放入 `${FLINK_HOME}/lib`。

#### 5. Iceberg FileIO 依赖

将你所使用的 Iceberg FileIO 所需的 JAR 包放入 `${FLINK_HOME}/lib`：

**S3 FileIO：**

```bash
# S3 FileIO 所需的 JAR 包
iceberg-aws-1.10.1.jar
iceberg-aws-bundle-1.10.1.jar
failsafe-3.3.2.jar
```

#### 启动数据湖分层服务

启动 Flink 分层作业时，请传入 Iceberg 特定的配置参数：

```bash
<FLINK_HOME>/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.type hadoop \
    --datalake.iceberg.warehouse /tmp/iceberg
```

#### 注意事项

- 确保所有 JAR 文件均与 Iceberg 1.10.1 兼容
- 确认所有必需依赖均已放入 `${FLINK_HOME}/lib` 目录
- 检查 Flink 作业日志中是否存在缺失依赖的报错
- 添加新的 JAR 文件后请重启 Flink 集群

## Fluss 与 Iceberg 之间的表映射

当创建或修改 Fluss 表并设置 `'table.datalake.enabled' = 'true'` 且配置 Iceberg 为数据湖格式时，Fluss 会自动创建一个具有相同表路径的对应 Iceberg 表。

新创建的 Iceberg 表（**clean** 表）仅包含 Fluss 表的用户自定义列。Fluss 不再向物理 Schema 追加 `__bucket`、`__offset` 和 `__timestamp` 系统列，因此 clean 表不包含 `__bucket` 分区或 `__offset` 排序规则。

> [!NOTE]
>
> 下文的**主键表**、**日志表**和**分区表**章节描述的是当前 **clean** 布局的映射规则：仅包含用户列、在用户分桶键上的 bucket 变换（如有）、在用户分区键上的 identity 变换，以及无排序规则。
> 由早期 Fluss 版本创建的 Iceberg 表（**legacy** 表）还会额外包含末尾的三个系统列 `__bucket`/`__offset`/`__timestamp`、针对无分桶键表的 `identity(__bucket)` 分区，以及 `ASC(__offset)` 排序规则。这些表**不会**被迁移，并且仍然完全可读可写。Fluss 会根据物理 Schema 自动检测布局——包含系统列的表视为 legacy 表，否则视为 clean 表——因此两种布局可以并存使用，无需任何手动迁移。
> 名称 `__bucket`、`__offset` 和 `__timestamp` 仍保留供 Fluss 内部使用，因此用户列不得使用这些名称。
> 关于升级到创建 clean 表的 Fluss 版本时的滚动升级要求，请参阅[升级说明](https://fluss.apache.org/docs/maintenance/operations/upgrade-notes-1.0/)。

### 基础配置

以下是使用 Flink SQL 创建启用数据湖的表的示例：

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

### Iceberg 表属性

你也可以在创建启用数据湖的 Fluss 表时，通过在 Fluss 表属性子句中使用 `iceberg.` 前缀来指定 Iceberg [表属性](https://iceberg.apache.org/docs/latest/configuration/#table-properties)。

以下示例展示了如何将 Iceberg 格式更改为 `orc` 并将 `commit.retry.num-retries` 设置为 `5`：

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
     'iceberg.write.format.default' = 'orc',
     'iceberg.commit.retry.num-retries' = '5'
);
```

### 主键表

Fluss 中的主键表会映射为具有以下特征的 Iceberg 表：

- **主键约束**：Iceberg 表保留相同的主键定义
- **Merge-on-Read（MOR）策略**：利用 Iceberg 的 MOR 能力高效处理更新和删除
- **分桶分区**：使用 Iceberg 的 bucket 变换，按主键（即分桶键）和 Fluss 的分桶数自动分区，以与 Fluss 对齐

**主键表示例**

```sql
CREATE TABLE user_profiles (
    `user_id` BIGINT,
    `username` STRING,
    `email` STRING,
    `last_login` TIMESTAMP,
    `profile_data` STRING,
    PRIMARY KEY (`user_id`) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'bucket.num' = '4',
    'bucket.key' = 'user_id'
);
```

**对应的 Iceberg 表结构：**

```sql
CREATE TABLE user_profiles (
    user_id BIGINT,
    username STRING,
    email STRING,
    last_login TIMESTAMP,
    profile_data STRING,
    PRIMARY KEY (user_id) NOT ENFORCED
) PARTITIONED BY (bucket(user_id, 4));
```

### 日志表

Fluss 日志表的映射方式取决于是否指定了分桶键。

#### 无分桶键

Fluss 中未指定分桶键的日志表会映射为仅包含用户列的非分区 Iceberg 表。

**无分桶键的日志表**

```sql
CREATE TABLE access_logs (
    `timestamp` TIMESTAMP,
    `user_id` BIGINT,
    `action` STRING,
    `ip_address` STRING
) WITH (
    'table.datalake.enabled' = 'true',
    'bucket.num' = '3'
);
```

**对应的 Iceberg 表：**

```sql
CREATE TABLE access_logs (
    timestamp TIMESTAMP,
    user_id BIGINT,
    action STRING,
    ip_address STRING
);
```

#### 单分桶键

Fluss 中具有单个分桶键的日志表会映射为具有以下特征的 Iceberg 表：

- **分桶分区**：使用 Iceberg 的 bucket 变换，按分桶键和 Fluss 的分桶数自动分区，以与 Fluss 对齐

**带分桶键的日志表**

```sql
CREATE TABLE order_events (
    `order_id` BIGINT,
    `item_id` BIGINT,
    `amount` INT,
    `event_time` TIMESTAMP
) WITH (
    'table.datalake.enabled' = 'true',
    'bucket.num' = '5',
    'bucket.key' = 'order_id'
);
```

**对应的 Iceberg 表：**

```sql
CREATE TABLE order_events (
    order_id BIGINT,
    item_id BIGINT,
    amount INT,
    event_time TIMESTAMP
) PARTITIONED BY (bucket(order_id, 5));
```

### 分区表

对于 Fluss 分区表，Iceberg 会先按 Fluss 分区键进行分区，再遵循上述规则：

**分区表示例**

```sql
CREATE TABLE daily_sales (
    `sale_id` BIGINT,
    `amount` DECIMAL(10,2),
    `customer_id` BIGINT,
    `sale_date` STRING,
    PRIMARY KEY (`sale_id`) NOT ENFORCED
) PARTITIONED BY (`sale_date`)
WITH (
    'table.datalake.enabled' = 'true',
    'bucket.num' = '4',
    'bucket.key' = 'sale_id'
);
```

**对应的 Iceberg 表：**

```sql
CREATE TABLE daily_sales (
    sale_id BIGINT,
    amount DECIMAL(10,2),
    customer_id BIGINT,
    sale_date STRING,
    PRIMARY KEY (sale_id) NOT ENFORCED
) PARTITIONED BY (IDENTITY(sale_date), bucket(sale_id, 4));
```

### 系统列

**Legacy** Iceberg 表（由早期 Fluss 版本创建）包含末尾的三个系统列。新创建的 **clean** 表不包含这些列。

| 列名 | 类型 | 说明 |
| --- | --- | --- |
| `__bucket` | INT | 用于数据分布的 Fluss 分桶标识符 |
| `__offset` | BIGINT | 用于排序与定位的 Fluss 日志 Offset |
| `__timestamp` | TIMESTAMP_LTZ | 用于时间排序的 Fluss 日志时间戳 |

## 读取表

### 使用 Apache Flink 读取

当表配置了 `table.datalake.enabled = 'true'` 时，其数据存在于两层中：

- 实时数据保留在 Fluss 中
- 历史数据分层存储在 Iceberg 中

#### 联合读取（Union Read）Fluss 和 Iceberg 中的数据

你可以以秒级延迟查询两层数据的联合视图，这被称为联合读取（Union Read）。

##### 前置条件

你需要将 Iceberg 读取数据所需的 JAR 包放入 `${FLINK_HOME}/lib`。详细的依赖和 JAR 包准备说明请参阅[🚀 启动到 Iceberg 的分层服务](#启动到-iceberg-的分层服务)。

##### 联合读取（Union Read）

要读取包含 Fluss（实时）和 Iceberg（历史）数据的完整数据集，只需直接查询不带任何后缀的表即可。

**表类型支持：**

- **日志表**：同时支持批处理模式和流处理模式。
- **主键表**：同时支持批处理模式和流处理模式。分层到 Iceberg 的更新操作以 equality deletes 的形式写入。

**批处理模式**

```sql
SET 'execution.runtime-mode' = 'batch';

-- 查询将联合读取 Fluss 和 Iceberg 中的数据
SELECT SUM(visit_count) FROM fluss_access_log;

-- 聚合查询可跨两层数据源执行
SELECT COUNT(*), SUM(visit_count) FROM fluss_access_log;

-- 谓词过滤同时应用于 Fluss 和 Iceberg 数据
SELECT * FROM fluss_access_log WHERE visit_date >= '2024-01-01';
```

**流处理模式**

```sql
SET 'execution.runtime-mode' = 'streaming';

-- 先读取最新的 Iceberg Snapshot，再从 Fluss 继续读取
SELECT * FROM fluss_access_log;
```

Flink 首先读取最新的 Iceberg Snapshot（由分层服务分层生成），然后从与该 Snapshot 匹配的日志 Offset 开始切换至 Fluss 继续读取。这种设计最大限度地降低了 Fluss 的存储需求（从而降低成本），同时将 Iceberg 用作完整的历史归档。

数据保留的关键行为：

- **已过期的 Fluss 日志数据**（由 `table.log.ttl` 控制）：如果之前已完成分层，仍可通过 Iceberg 访问
- **分区表中已清理的分区**（由 `table.auto-partition.num-retention` 控制）：如果之前已完成分层，仍可通过 Iceberg 访问

#### 仅数据湖读取（Lake-Only Read）

要仅查询已分层到 Iceberg 中的数据，请在表名后添加 `$lake` 后缀：

**仅数据湖读取**

```sql
-- 仅读取已分层到 Iceberg 中的数据，不包含仍在 Fluss 中的实时数据
SELECT * FROM fluss_access_log$lake;
```

数据一旦由分层服务提交，便会立即通过 `$lake` 可见：每一轮分层都会生成一个 Iceberg Snapshot，提交成功后即可立刻读取，无需额外的刷新（flush 或 refresh）步骤。

你还可以通过 `$lake$<system-table>` 后缀查询 Iceberg 的系统表，例如通过 `snapshots` 表查看提交历史：

**读取 Iceberg 快照元数据**

```sql
-- 每一行对应一次分层提交
SELECT committed_at, snapshot_id, operation, summary FROM fluss_access_log$lake$snapshots;
```

### 使用其他引擎读取

由于从 Fluss 分层到 Iceberg 的数据以标准 Iceberg 表的形式存储，你可以使用任何兼容 Iceberg 的计算引擎进行读取。以下是使用 [StarRocks](https://docs.starrocks.io/docs/data_source/catalog/iceberg/iceberg_catalog/) 的示例：

#### 使用 Hadoop Catalog 的 StarRocks

**StarRocks SQL**

```sql
CREATE EXTERNAL CATALOG iceberg_catalog
PROPERTIES (
    "type" = "iceberg",
    "iceberg.catalog.type" = "hadoop",
    "iceberg.catalog.warehouse" = "/tmp/iceberg"
);
```

#### 查询示例

**基础查询**

```sql
-- 基础查询
SELECT COUNT(*) FROM iceberg_catalog.fluss.orders;
```

**时间旅行查询**

```sql
-- 时间旅行查询
SELECT * FROM iceberg_catalog.fluss.orders FOR SYSTEM_VERSION AS OF 123456789;
```

**使用分桶过滤提升查询效率**

```sql
-- 分桶过滤查询
SELECT * FROM iceberg_catalog.fluss.orders WHERE __bucket = 1 AND __offset >= 100;
```

> **注意**：上述配置值必须与在 `server.yaml` 中将 Iceberg 配置为 Fluss 湖仓存储时使用的值一致。

## 数据类型映射

与 Iceberg 集成时，Fluss 会自动在 Fluss 数据类型与 Iceberg 数据类型之间进行转换：

| Fluss 数据类型 | Iceberg 数据类型 | 说明 |
| --- | --- | --- |
| BOOLEAN | BOOLEAN |  |
| TINYINT | INTEGER | 提升为 INT |
| SMALLINT | INTEGER | 提升为 INT |
| INT | INTEGER |  |
| BIGINT | LONG |  |
| FLOAT | FLOAT |  |
| DOUBLE | DOUBLE |  |
| DECIMAL | DECIMAL |  |
| STRING | STRING |  |
| CHAR | STRING | 转换为 STRING |
| DATE | DATE |  |
| TIME | TIME |  |
| TIMESTAMP | TIMESTAMP (without timezone) |  |
| TIMESTAMP WITH LOCAL TIMEZONE | TIMESTAMP (with timezone) |  |
| BINARY | BINARY |  |
| BYTES | BINARY | 转换为 BINARY |
| ARRAY | LIST |  |
| MAP | MAP |  |
| ROW | STRUCT |  |

## 维护与优化

### 自动压缩（Auto Compaction）

表选项 `table.datalake.auto-compaction`（默认关闭）提供了表级别的自动压缩控制。为特定表启用该选项后，分层服务在向该表写入数据时会自动触发 Compaction。

> [!NOTE]
>
> 由分层服务管理的自动压缩目前仅支持 legacy Iceberg 数据湖表（即仍包含 `__bucket`/`__offset`/`__timestamp` 系统列的表）。新创建的（"clean"）Iceberg 数据湖表仅包含用户列，没有 `__bucket` 列来限定按分桶范围的压缩，因此 `table.datalake.auto-compaction` 对这类表不会生效（分层服务会记录一条警告日志）。对于这类表，请使用外部 Iceberg Compaction 来维护小文件。

#### 配置

如上所述，`table.datalake.auto-compaction` 仅对 legacy 表生效。以下示例展示了该选项的语法；在新创建的 clean 表上它不会产生实际效果。

**Flink SQL（仅限 legacy 表）**

```sql
CREATE TABLE example_table (
    id BIGINT,
    data STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.auto-compaction' = 'true'
);
```

#### 压缩收益

- **性能**：减少文件数量并提升查询性能
- **存储**：移除重复数据，优化存储空间利用率
- **维护**：自动处理数据组织与整理

### 快照元数据

Fluss 会在 Iceberg Snapshot 中添加特定元数据以便追溯：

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

## 当前限制

- **多列分桶键**：在 Iceberg 实现多参数分区变换（multi-argument partition transforms）之前暂不支持
