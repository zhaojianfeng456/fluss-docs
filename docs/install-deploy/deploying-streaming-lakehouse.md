<!-- Source: https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/ -->

# 部署 Lakestream

本指南介绍如何基于 Fluss、Flink 分层服务以及 Lakehouse 存储部署 Lakestream 基础架构。有关 Streamhouse、Lakestream 与 Fluss 之间的关系，请参阅 [Streamhouse 与 Lakestream](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/)。

## 前置条件

1. 一个运行中的 Fluss 集群（参阅 [部署分布式集群](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/)）
2. 一个运行中的 Flink 集群（用于运行分层服务）
3. 可访问的数据湖存储系统（S3、HDFS、OSS 等）

## 集群配置

你可以通过以下两种方式启用 Lakehouse 存储：

1. **静态配置**：在启动集群前于 `server.yaml` 中配置
2. **动态配置**：在运行时通过 `set_cluster_configs` 存储过程启用

### 方式一：静态配置

在所有 Fluss 服务端节点（CoordinatorServer 和 TabletServer）的 `server.yaml` 中配置 Lakehouse 相关参数。

Fluss 对这些配置键遵循一套简洁的约定：

- `datalake.enabled: true` 显式为集群启用 Lakehouse 能力。如果未设置该项，仅配置 `datalake.format` 也会自动启用；只要 `datalake.enabled` 为 `true`，就必须同时设置 `datalake.format`。
- `datalake.format` 选择集群使用的数据湖格式（`paimon`、`iceberg`、`hudi` 或 `lance`）。
- 特定湖格式的配置项使用 `datalake.<format>.*` 前缀。Fluss 会去掉该前缀，并将剩余的配置键直接传递给对应的数据湖 Catalog/客户端——例如 `datalake.paimon.metastore` 会变为 `metastore`，`datalake.iceberg.type` 会变为 `type`。对应数据湖 Catalog 支持的任意配置项都可以通过这种方式设置。
- 只需配置与 `datalake.format` 所选格式对应的配置项。

> [!NOTE]
>
> [分层服务](https://fluss.apache.org/docs/streaming-lakehouse/tiering-service/) 是一个独立的 Flink 作业，需要将相同的 `datalake.*` 配置项作为作业参数传入（参阅 [启动分层服务](#启动分层服务)）。

**Tab: Paimon**

**server.yaml**

```yaml
datalake.enabled: true
datalake.format: paimon
datalake.paimon.metastore: filesystem
datalake.paimon.warehouse: /path/to/paimon/warehouse
```

使用 Hive Catalog 时：

**server.yaml**

```yaml
datalake.enabled: true
datalake.format: paimon
datalake.paimon.metastore: hive
datalake.paimon.uri: thrift://<hive-metastore-host>:<port>
datalake.paimon.warehouse: hdfs:///path/to/warehouse
```

**Tab: Iceberg**

**server.yaml**

```yaml
datalake.enabled: true
datalake.format: iceberg
datalake.iceberg.catalog-impl: org.apache.iceberg.jdbc.JdbcCatalog
datalake.iceberg.name: fluss_catalog
datalake.iceberg.uri: jdbc:postgresql://postgres-host:5432/iceberg
datalake.iceberg.jdbc.user: iceberg
datalake.iceberg.jdbc.password: iceberg
datalake.iceberg.warehouse: s3://bucket/iceberg
datalake.iceberg.io-impl: org.apache.iceberg.aws.s3.S3FileIO
```

**Tab: Hudi**

**server.yaml**

```yaml
datalake.enabled: true
datalake.format: hudi
datalake.hudi.mode: dfs
datalake.hudi.catalog.path: /path/to/hudi
```

使用 Hive Metastore Catalog 时：

**server.yaml**

```yaml
datalake.enabled: true
datalake.format: hudi
datalake.hudi.mode: hms
datalake.hudi.catalog.path: hdfs:///warehouse/hudi
datalake.hudi.hadoop.hive.metastore.uris: thrift://<hive-metastore-host>:9083
```

**Tab: Lance**

**server.yaml**

```yaml
datalake.enabled: true
datalake.format: lance
datalake.lance.warehouse: s3://bucket/lance
```

### 方式二：动态配置

在运行时使用 Flink SQL 启用 Lakehouse 配置：

**Flink SQL**

```sql
USE fluss_catalog;

CALL sys.set_cluster_configs(
  config_pairs => 'datalake.format', 'paimon',
                  'datalake.paimon.metastore', 'filesystem',
                  'datalake.paimon.warehouse', '/path/to/warehouse'
);
```

更多详情请参阅 [set_cluster_configs](https://fluss.apache.org/docs/engine-flink/procedures/#set_cluster_configs)。

## 添加所需 JAR 包

### Fluss 服务端 JAR 包

根据你的配置，将以下 JAR 包添加到 `${FLUSS_HOME}/plugins/<format>/` 目录中：

**Tab: Paimon**

| 场景 | 所需 JAR |
| --- | --- |
| Paimon 使用 S3 | [`paimon-s3-<version>.jar`](https://paimon.apache.org/docs/2.0/project/download/)，需与你的 Paimon 版本匹配 |
| Paimon 使用 OSS | [`paimon-oss-<version>.jar`](https://paimon.apache.org/docs/2.0/project/download/)，需与你的 Paimon 版本匹配 |
| Paimon Hive Catalog | [Flink SQL Hive connector JAR](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/hive/overview/#using-bundled-hive-jar) |

**Tab: Iceberg**

| 场景 | 所需 JAR |
| --- | --- |
| Iceberg 使用 S3 | [`iceberg-aws-<version>.jar`, `iceberg-aws-bundle-<version>.jar`](https://iceberg.apache.org/docs/1.10.1/aws/)，需与你的 Iceberg 版本匹配 |
| Iceberg JDBC Catalog | PostgreSQL/MySQL JDBC 驱动 |

**Tab: Hudi**

| 场景 | 所需 JAR |
| --- | --- |
| Hudi 数据湖连接器 | [fluss-lake-hudi-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-hudi/1.0.0/fluss-lake-hudi-1.0.0.jar) |
| Hudi Flink Bundle | [hudi-flink1.20-bundle-1.1.0.jar](https://repo.maven.apache.org/maven2/org/apache/hudi/hudi-flink1.20-bundle/1.1.0/hudi-flink1.20-bundle-1.1.0.jar)，需与 Hudi 集成所使用的 Flink 版本匹配 |
| Hudi Flink 依赖 | `flink-core`、`flink-table-common`、`flink-table-api-java` 以及 `flink-table-runtime`，需与 Hudi Flink Bundle 版本匹配 |
| Hudi Hive Metastore Catalog | 你所在环境所需的 Hive 和 Hadoop 依赖 |

**Tab: Lance**

Lance 支持已内置在 Fluss 发行版中。云存储凭据通过 `storage-options` 进行配置。

## 启动分层服务

分层服务是一个 Flink 作业，负责持续将数据从 Fluss 分层写入数据湖。有关架构详情，请参阅 [分层服务](https://fluss.apache.org/docs/streaming-lakehouse/tiering-service/)。

### 前置条件

1. 下载 [fluss-flink-tiering-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-tiering/1.0.0/fluss-flink-tiering-1.0.0.jar)

### Flink JAR 包

将以下 JAR 包添加到 `${FLINK_HOME}/lib`：

**Tab: Paimon**

- [fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)
- [fluss-lake-paimon-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-paimon/1.0.0/fluss-lake-paimon-1.0.0.jar)
- [paimon-bundle-2.0.0.jar](https://repo.maven.apache.org/maven2/org/apache/paimon/paimon-bundle/2.0.0/paimon-bundle-2.0.0.jar)
- [flink-shaded-hadoop-2-uber-*.jar](https://flink.apache.org/downloads/)
- Paimon 文件系统 JAR（例如 S3 对应的 `paimon-s3-<version>.jar`）

**Tab: Iceberg**

- [fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)
- [fluss-lake-iceberg-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-iceberg/1.0.0/fluss-lake-iceberg-1.0.0.jar)
- [iceberg-flink-runtime-1.20-*.jar](https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-flink-runtime-1.20/)
- Hadoop 客户端 JAR——导出 `HADOOP_CLASSPATH`，下载预打包的 [`hadoop-apache-3.3.5-2.jar`](https://repo1.maven.org/maven2/io/trino/hadoop/hadoop-apache/3.3.5-2/hadoop-apache-3.3.5-2.jar)，或安装完整的 Hadoop 软件包（参阅 [Iceberg Hadoop 依赖](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#prerequisites-hadoop-dependencies)）
- JDBC 驱动（如果使用 JDBC Catalog）

**Tab: Hudi**

- [fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)
- [fluss-lake-hudi-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-hudi/1.0.0/fluss-lake-hudi-1.0.0.jar)
- [hudi-flink1.20-bundle-1.1.0.jar](https://repo.maven.apache.org/maven2/org/apache/hudi/hudi-flink1.20-bundle/1.1.0/hudi-flink1.20-bundle-1.1.0.jar)，需与你的 Flink 运行时匹配
- 你的 Hudi Catalog 和表存储所需的 Hadoop、Hive 或文件系统依赖

**Tab: Lance**

- [fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)
- [fluss-lake-lance-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-lance/1.0.0/fluss-lake-lance-1.0.0.jar)

如果使用 S3、OSS 或 HDFS 作为 Fluss 的 [远程存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/)，请同时添加对应的 [Fluss 文件系统 JAR](https://fluss.apache.org/downloads/#filesystem-jars)。

### 启动服务

**Tab: Paimon**

```shell
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format paimon \
    --datalake.paimon.metastore filesystem \
    --datalake.paimon.warehouse /tmp/paimon
```

**Tab: Iceberg**

```shell
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.catalog-impl org.apache.iceberg.jdbc.JdbcCatalog \
    --datalake.iceberg.name fluss_catalog \
    --datalake.iceberg.uri "jdbc:postgresql://postgres:5432/iceberg" \
    --datalake.iceberg.jdbc.user iceberg \
    --datalake.iceberg.jdbc.password iceberg \
    --datalake.iceberg.warehouse "s3://bucket/iceberg"
```

**Tab: Hudi**

```shell
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format hudi \
    --datalake.hudi.mode dfs \
    --datalake.hudi.catalog.path /tmp/hudi
```

**Tab: Lance**

```shell
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format lance \
    --datalake.lance.warehouse s3://bucket/lance
```

> [!NOTE]
>
> - 必须将 `server.yaml` 中设置的所有 `datalake.*` 选项作为命令行参数传入
> - 对于 S3/云存储，还需包含额外的参数，如 `--datalake.paimon.s3.endpoint`、`--datalake.paimon.s3.access-key` 等
> - 分层服务是无状态的——你可以运行多个实例以实现水平扩展
> - 使用 `-D` 传入 Flink 配置（例如 `-Dparallelism.default=3`）
> - 包含 S3 配置的完整示例请参阅 [Lakehouse 快速入门](https://fluss.apache.org/docs/quickstart/lakehouse/)

## 为表启用 Lakehouse

创建启用了 Lakehouse 存储的表：

**Flink SQL**

```sql
CREATE TABLE my_table (
    id BIGINT PRIMARY KEY NOT ENFORCED,
    name STRING
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '1min'
);
```

## 验证

1. 在 Flink Web UI 中检查分层服务作业是否正在运行
2. 等待一个 freshness 间隔后，查询该表：

**Flink SQL**

```sql
-- 联合读取 (Union Read)（实时 + 历史）
SELECT * FROM my_table;

-- 仅查询数据湖（适用于通过 Fluss 数据湖 Catalog 暴露的格式）
SELECT * FROM my_table$lake;
```

对于 Hudi 的仅数据湖读取，请使用 Hudi 原生 Catalog 或其他兼容 Hudi 的引擎。Fluss Catalog 的 `$lake` 后缀目前支持暴露 Paimon 和 Iceberg 数据湖表。

更多详情请参阅 [联合读取 (Union Read)](https://fluss.apache.org/docs/streaming-lakehouse/union-read/)。
