<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/hudi/ -->

# Hudi

## 简介

[Apache Hudi](https://hudi.apache.org/) 是一种开放的湖仓表格式，在数据湖上提供事务写入、记录级更新以及增量处理能力。要将 Fluss 与 Hudi 集成，必须启用湖仓存储并将 Hudi 配置为湖仓存储。更多详情请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。

Fluss 会将数据分层写入标准 Hudi 表。Fluss 主键表写入为 Hudi Merge-On-Read 表，而 Fluss 日志表写入为 Hudi Copy-On-Write 表。

## 依赖

Apache Fluss 已将 Hudi 数据湖连接器发布至 Maven Central：

| 组件 | Jar |
| --- | --- |
| Fluss Hudi 数据湖连接器 | [fluss-lake-hudi-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-hudi/1.0.0/fluss-lake-hudi-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-lake-hudi</artifactId>
  <version>1.0.0</version>
</dependency>
```

请使用[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 包。

## 版本兼容性

| 组件 | 要求/已测试版本 |
| --- | --- |
| Hudi | 1.1.0 |
| Flink 分层运行时 | Flink 1.20 搭配 `hudi-flink1.20-bundle-1.1.0.jar` |

如果你在其他 Flink 版本上运行分层服务，请使用与你的 Flink 运行时版本匹配的 Hudi Flink bundle。

## 将 Hudi 配置为湖仓存储

### 在集群配置中配置 Hudi

要将 Hudi 配置为湖仓存储，请在 `server.yaml` 中配置以下选项。以下示例使用 Hudi 的 DFS Catalog：

```yaml
# Hudi 配置
datalake.enabled: true
datalake.format: hudi

# Hudi Catalog 配置，使用 DFS Catalog 模式
datalake.hudi.mode: dfs
datalake.hudi.catalog.path: /tmp/hudi
```

`datalake.hudi.catalog.path` 配置的目录必须已存在且对 Fluss 服务端可访问。

Fluss 会剥离 `datalake.hudi.` 前缀，并将剩余选项传递给 Hudi。例如，`datalake.hudi.catalog.path` 会作为 `catalog.path` 传递给 Hudi。集群级 Hudi Catalog 选项使用 `datalake.hudi.*` 前缀，而表级 Hudi 选项使用 `hudi.*` 前缀。Fluss 会在将这些选项传递给 Hudi 之前剥离对应前缀。

Fluss 支持连接器所实现的以下 Hudi Catalog 模式：

- `dfs`：Hudi DFS Catalog。表存储在 `${catalog.path}/${database_name}/${table_name}` 下。
- `hms`：Hudi Hive Metastore Catalog。通过 Hudi/Hadoop 选项配置 Hive Metastore 访问，例如 `hive.conf.dir` 或 `hadoop.hive.metastore.uris`。

使用 Hive Metastore Catalog 模式的示例：

```yaml
datalake.enabled: true
datalake.format: hudi
datalake.hudi.mode: hms
datalake.hudi.catalog.path: hdfs:///warehouse/hudi
datalake.hudi.hadoop.hive.metastore.uris: thrift://<hive-metastore-host>:9083
```

### 准备服务端 JAR 包

在启动 Fluss 服务端之前，请将以下 JAR 包放入 `${FLUSS_HOME}/plugins/hudi/` 目录中：

- [fluss-lake-hudi-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-hudi/1.0.0/fluss-lake-hudi-1.0.0.jar)
- 与 Hudi 集成所用 Flink 版本匹配的 Hudi Flink bundle。对于 Flink 1.20，请使用 [hudi-flink1.20-bundle-1.1.0.jar](https://repo.maven.apache.org/maven2/org/apache/hudi/hudi-flink1.20-bundle/1.1.0/hudi-flink1.20-bundle-1.1.0.jar)。
- 与 Hudi Flink bundle 匹配的 Flink 核心及 Table 运行时 JAR 包，包括 `flink-core`、`flink-table-common`、`flink-table-api-java` 和 `flink-table-runtime`。
- 你的 Hudi Catalog 和表存储所需的任何 Hadoop、Hive 或文件系统依赖。

修改插件目录后请重启 Fluss。

### 启动到 Hudi 的分层服务

接下来，启动数据湖分层服务以将 Fluss 数据分层写入 Hudi。通用流程请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。

对于 Hudi，请在 `${FLINK_HOME}/lib` 目录中准备以下 JAR 包：

- 将 Fluss Flink 连接器 JAR 放入 `${FLINK_HOME}/lib`；请选择与你的 Flink 版本匹配的连接器（参阅[依赖](https://fluss.apache.org/docs/engine-flink/getting-started/#dependencies)）。对于 Flink 1.20，请使用 [fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)。
- 如果你使用 [Amazon S3](http://aws.amazon.com/s3/)、[Aliyun OSS](https://www.aliyun.com/product/oss) 或 [HDFS](https://hadoop.apache.org/docs/stable/) 作为 Fluss 的[远程存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/)，请下载对应的 Fluss 文件系统 JAR（参阅[文件系统](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)章节）并放入 `${FLINK_HOME}/lib`。
- 将 [fluss-lake-hudi-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-hudi/1.0.0/fluss-lake-hudi-1.0.0.jar) 放入 `${FLINK_HOME}/lib`。
- 将 Hudi Flink bundle 放入 `${FLINK_HOME}/lib`。对于 Flink 1.20，请使用 [hudi-flink1.20-bundle-1.1.0.jar](https://repo.maven.apache.org/maven2/org/apache/hudi/hudi-flink1.20-bundle/1.1.0/hudi-flink1.20-bundle-1.1.0.jar)。
- 将你的 Hudi Catalog 和表存储所需的任何 Hadoop、Hive 或文件系统依赖放入 `${FLINK_HOME}/lib`。

使用 Hudi 特定配置启动 Flink 分层作业：

```shell
<FLINK_HOME>/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format hudi \
    --datalake.hudi.mode dfs \
    --datalake.hudi.catalog.path /tmp/hudi
```

对于 Hive Metastore Catalog 模式：

```shell
<FLINK_HOME>/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format hudi \
    --datalake.hudi.mode hms \
    --datalake.hudi.catalog.path hdfs:///warehouse/hudi \
    --datalake.hudi.hadoop.hive.metastore.uris thrift://<hive-metastore-host>:9083
```

随后，数据湖分层服务会持续将数据从 Fluss 分层写入 Hudi。表选项 `table.datalake.freshness` 控制 Hudi 表的目标新鲜度，默认数据新鲜度为 3 分钟。

## Fluss 与 Hudi 之间的表映射

当创建 Fluss 表并设置 `'table.datalake.enabled' = 'true'` 且配置 Hudi 为数据湖格式时，Fluss 会自动创建一个具有相同数据库名和表名的对应 Hudi 表。

在 DFS Catalog 模式下，除非通过 Hudi 选项显式指定了 Hudi 表路径，否则 Hudi 表路径为 `${catalog.path}/${database_name}/${table_name}`。在 Hive Metastore Catalog 模式下，表路径遵循 Hudi Hive Catalog 的路径推导规则。

Hudi 表的 Schema 与 Fluss 表的 Schema 一致，仅包含用户自定义列。Fluss 不会向物理 Hudi Schema 添加任何系统列。

名称 `__bucket`、`__offset` 和 `__timestamp` 保留供 Fluss 内部使用，因此不要在用户列中使用这些名称。以 `_hoodie_` 开头的 Hudi 元数据列名同样为保留名称。

> [!NOTE]
>
> 与 Paimon 和 Iceberg 不同，Hudi 数据湖存储此前从未在公开发布的 Fluss 版本中暴露过，因此不存在包含系统列的 legacy Hudi 表。Hudi 始终仅使用 clean 布局，[升级说明](https://fluss.apache.org/docs/maintenance/operations/upgrade-notes-1.0/)中关于 legacy 表滚动升级的注意事项不适用于 Hudi。

### 主键表

Fluss 主键表映射为 Hudi Merge-On-Read 表：

- Hudi 表类型设置为 `MERGE_ON_READ`。
- Hudi 记录键（record key）字段派生自 Fluss 主键。
- 启用 Hudi 分桶索引（bucket index），并使用 Fluss 的分桶数。
- 如果配置了 Fluss 分桶键，Hudi 分桶索引键字段派生自 Fluss 分桶键；否则 Hudi 使用记录键字段进行分桶索引。
- 写入采用 Hudi upsert 语义。

示例：

**Flink SQL**

```sql
USE CATALOG fluss_catalog;

CREATE TABLE user_profiles (
    `user_id` BIGINT,
    `username` STRING,
    `email` STRING,
    `last_login` TIMESTAMP,
    `profile_data` STRING,
    PRIMARY KEY (`user_id`) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s',
    'bucket.num' = '4',
    'bucket.key' = 'user_id',
    'hudi.precombine.field' = 'last_login'
);
```

`hudi.precombine.field` 是 Hudi 表选项，供 Hudi 在 upsert 期间对具有相同记录键的记录进行排序。请选择一个能反映更新顺序的字段。

从概念上讲，Fluss 创建的 Hudi 表等价于以下属性配置：

**Hudi 表属性**

```sql
'connector' = 'hudi',
'table.type' = 'MERGE_ON_READ',
'hoodie.datasource.write.recordkey.field' = 'user_id',
'index.type' = 'BUCKET',
'hoodie.bucket.index.hash.field' = 'user_id',
'hoodie.bucket.index.num.buckets' = '4',
'precombine.field' = 'last_login'
```

### 日志表

Fluss 日志表映射为 Hudi Copy-On-Write 表：

- Hudi 表类型设置为 `COPY_ON_WRITE`。
- 启用 Hudi 分桶索引，并使用 Fluss 的分桶数。
- 写入采用 Hudi insert 语义。
- 由于 Fluss 日志表没有主键，必须显式配置 Hudi 记录键字段。

使用 `hudi.` 前缀设置 Hudi 表选项。对于日志表，需配置 `hudi.hoodie.datasource.write.recordkey.field`。如果同时配置了 Fluss 分桶键，Hudi 分桶索引键必须是 Hudi 记录键字段的子集。

示例：

**Flink SQL**

```sql
CREATE TABLE access_logs (
    `event_id` STRING,
    `user_id` BIGINT,
    `action` STRING,
    `event_time` TIMESTAMP
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s',
    'bucket.num' = '8',
    'bucket.key' = 'event_id',
    'hudi.hoodie.datasource.write.recordkey.field' = 'event_id',
    'hudi.precombine.field' = 'event_time'
);
```

从概念上讲，Fluss 创建的 Hudi 表等价于以下属性配置：

**Hudi 表属性**

```sql
'connector' = 'hudi',
'table.type' = 'COPY_ON_WRITE',
'hoodie.datasource.write.recordkey.field' = 'event_id',
'index.type' = 'BUCKET',
'hoodie.bucket.index.hash.field' = 'event_id',
'hoodie.bucket.index.num.buckets' = '8',
'precombine.field' = 'event_time'
```

### 分区表

对于 Fluss 分区表，Fluss 会将 Fluss 分区键用作 Hudi 分区路径字段。Hudi 分区路径字段由 Fluss 自动管理，不应手动设置。

**Flink SQL**

```sql
CREATE TABLE daily_orders (
    `order_id` BIGINT,
    `amount` DECIMAL(10, 2),
    `order_date` STRING,
    `updated_at` TIMESTAMP,
    PRIMARY KEY (`order_id`, `order_date`) NOT ENFORCED
) PARTITIONED BY (`order_date`)
WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s',
    'bucket.num' = '4',
    'bucket.key' = 'order_id',
    'hudi.precombine.field' = 'updated_at'
);
```

### Hudi 表属性

你可以在创建启用数据湖的 Fluss 表时，通过在 Fluss 表属性子句中使用 `hudi.` 前缀来指定 Hudi 表属性。Fluss 会在将选项传递给 Hudi 之前剥离 `hudi.` 前缀。

**Flink SQL**

```sql
CREATE TABLE orders_with_lake (
    `order_id` BIGINT,
    `customer_id` BIGINT,
    `amount` DECIMAL(10, 2),
    `event_time` TIMESTAMP,
    PRIMARY KEY (`order_id`) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s',
    'hudi.precombine.field' = 'event_time',
    'hudi.write.batch.size' = '64',
    'hudi.compaction.delta_commits' = '1'
);
```

Fluss 会自动管理以下 Hudi 行为：表类型、主键表的记录键字段、索引类型、分桶索引键字段、分桶数以及分区路径字段。请勿手动覆盖这些选项。唯一的例外是日志表必须提供 `hoodie.datasource.write.recordkey.field`。

## 读取表

### 使用 Apache Flink 进行联合读取（Union Read）

当表配置了 `'table.datalake.enabled' = 'true'` 时，其数据存在于两层中：

- 实时数据保留在 Fluss 中。
- 历史数据分层存储在 Hudi 中。

要读取完整数据集，只需直接查询不带任何后缀的 Fluss 表即可。Fluss 会跨 Hudi 层和 Fluss 层执行联合读取（Union Read）。

**Flink SQL**

```sql
-- 将执行模式设置为 streaming 或 batch；此处以 batch 模式为例。
SET 'execution.runtime-mode' = 'batch';

-- 查询将联合读取 Fluss 和 Hudi 中的数据。
SELECT COUNT(*) FROM access_logs;
```

联合读取（Union Read）对 Hudi 日志表和主键表均同时支持批处理模式和流处理模式。在流处理模式下，Flink 首先读取由分层服务分层生成的最新可读 Hudi instant，然后从对应的日志 Offset 切换至 Fluss 继续读取。

数据保留的关键行为：

- 已过期的 Fluss 日志数据（由 `table.log.ttl` 控制）：只要在过期前已完成分层，仍可通过 Hudi 访问。
- 分区表中已清理的分区（由 `table.auto-partition.num-retention` 控制）：只要在清理前已完成分层，仍可通过 Hudi 访问。

### 直接读取 Hudi 表

Fluss Catalog 中的 `$lake` 表后缀目前仅支持 Paimon 和 Iceberg。要读取仅 Hudi 数据，请使用原生 Hudi Catalog 或任何支持 Hudi 表的计算引擎。

使用 DFS Catalog 模式的 Hudi Flink Catalog 示例：

**Flink SQL**

```sql
CREATE CATALOG hudi_catalog WITH (
    'type' = 'hudi',
    'mode' = 'dfs',
    'catalog.path' = '/tmp/hudi'
);

USE CATALOG hudi_catalog;

SELECT COUNT(*) FROM fluss.access_logs;
```

对于 Hive Metastore Catalog 模式：

**Flink SQL**

```sql
CREATE CATALOG hudi_catalog WITH (
    'type' = 'hudi',
    'mode' = 'hms',
    'catalog.path' = 'hdfs:///warehouse/hudi',
    'hadoop.hive.metastore.uris' = 'thrift://<hive-metastore-host>:9083'
);
```

Hudi Catalog 选项必须与 Fluss 和分层服务所使用的 `datalake.hudi.*` 选项一致。

## 数据类型映射

与 Hudi 集成时，Fluss 会将 Fluss 数据类型转换为 Hudi 的 Flink Catalog 所接受的 Flink 数据类型：

| Fluss 数据类型 | Hudi/Flink 数据类型 | 说明 |
| --- | --- | --- |
| BOOLEAN | BOOLEAN |  |
| TINYINT | TINYINT |  |
| SMALLINT | SMALLINT |  |
| INT | INT |  |
| BIGINT | BIGINT |  |
| FLOAT | FLOAT |  |
| DOUBLE | DOUBLE |  |
| DECIMAL | DECIMAL |  |
| STRING | STRING |  |
| CHAR | STRING | 转换为 STRING |
| DATE | DATE |  |
| TIME | TIME |  |
| TIMESTAMP | TIMESTAMP |  |
| TIMESTAMP WITH LOCAL TIMEZONE | TIMESTAMP WITH LOCAL TIME ZONE / BIGINT | 在 DFS Catalog 模式下使用 TIMESTAMP WITH LOCAL TIME ZONE，在 HMS Catalog 模式下使用 BIGINT |
| BINARY | BINARY |  |
| BYTES | BYTES |  |
| ARRAY | ARRAY |  |
| MAP | MAP |  |
| ROW | ROW |  |

## 维护与优化

### 自动压缩（Auto Compaction）

表选项 `table.datalake.auto-compaction` 用于为主键表启用自动 Hudi Compaction，默认关闭。

为 Hudi Merge-On-Read 表启用自动压缩后，分层服务会在分层期间调度、执行并提交 Hudi Compaction。Compaction 不适用于 Hudi Copy-On-Write 日志表。

**Flink SQL**

```sql
CREATE TABLE user_profiles (
    `user_id` BIGINT,
    `username` STRING,
    `updated_at` TIMESTAMP,
    PRIMARY KEY (`user_id`) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.auto-compaction' = 'true',
    'hudi.precombine.field' = 'updated_at',
    'hudi.compaction.delta_commits' = '1'
);
```

分层服务还支持通过 Hudi 表属性配置 Hudi Compaction 超时选项：

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `hudi.fluss.tiering.compaction.complete-timeout` | `30min` | 分层写入器等待 Hudi Compaction 执行完成的最长时间。 |
| `hudi.fluss.tiering.compaction.shutdown-timeout` | `30s` | 关闭 Hudi Compaction 执行器时等待的最长时间。 |

### 提交元数据

Fluss 会在 Hudi 提交中添加元数据以便追溯和恢复：

- `commit-user`：设置为 `__fluss_lake_tiering`，用于标识由 Fluss 提交的 Hudi instant。
- `fluss-offsets`：由 Fluss 管理的 Offset 元数据文件路径。该文件记录了该 Hudi instant 所覆盖的 Fluss 分桶日志结束 Offset（log-end offsets）。

Fluss 数据湖 Snapshot ID 对应已提交的 Hudi instant 时间。在故障恢复期间，Fluss 会查找最新的 `commit-user` 为 `__fluss_lake_tiering` 的已完成 Hudi instant，并利用其额外元数据恢复任何已提交到 Hudi 但尚未提交回 Fluss 的数据湖快照。

## 当前限制

- Hudi 数据湖 Catalog 支持 `dfs` 和 `hms` 模式。
- 暂不支持通过 Fluss 数据湖 Catalog 修改（alter）Hudi 表。
- Fluss Catalog 的 `$lake` 后缀暂未暴露仅 Hudi 表。请使用 Hudi 原生 Catalog 读取仅 Hudi 数据。
- Fluss 日志表必须配置 `hudi.hoodie.datasource.write.recordkey.field`。
- Hudi 分桶键字段必须为具有确定性字符串表示的标量类型。不支持将 ARRAY、MAP、ROW、BINARY 和 BYTES 等复合类型或二进制类型用作 Hudi 分桶键。
- 对于复合 Hudi 分桶键，包含 `,` 或与 Hudi 保留占位符 `__null__`、`__empty__` 冲突的值会被拒绝，以确保 Fluss 分桶路由与 Hudi 分桶 ID 保持一致。
- 主键表联合读取（Union Read）的有序数据湖读取仅支持 Hudi Merge-On-Read 表，且要求查询投影包含所有 Hudi 记录键字段。
- 请勿将 `hudi.hoodie.allow.empty.commit` 设置为 `false`。分层服务依赖空提交来持久化那些仅在空 WAL 批次上推进了 Offset 的分桶的分层进度（例如，写入批次中的所有记录均被合并引擎过滤掉了）。如果禁用空提交，这类仅推进 Offset 的分层轮次将无法持久化，直到这些分桶有新数据写入为止。
