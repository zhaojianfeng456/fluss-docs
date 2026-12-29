<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/hive/ -->

# Hive Metastore

## 简介

**Hive Metastore (HMS)** 是 Apache Hadoop 及其他大数据生态系统中常用的集中式元数据存储库，用于存储表的 Schema 和元数据信息。Apache Iceberg 原生集成了 Hive Metastore，可将 Iceberg 表名和元数据位置直接存储在 HMS 中。

本指南介绍如何配置 Fluss 以使用 Hive Metastore 作为其 Iceberg Catalog。有关 Iceberg 集成的常规详细信息（表映射、数据类型、限制），请参阅 [Iceberg](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/)。

## 工作原理

当 Fluss 配置 Hive Metastore 作为其 Iceberg Catalog 时：

1. **数据摄取**：应用程序通过 Fluss 客户端（Java/Python）或 Flink SQL 向 Fluss 表写入数据。Fluss 将这些数据存储在其表（日志表或主键表）中。
2. **分层至 Iceberg**：一个独立的 Flink 作业（分层服务）会定期从 Fluss 读取累积的数据，将其转换为 Parquet 格式，将文件写入 HDFS（或 S3/OSS），并向 Hive Metastore 提交一个 Iceberg 快照（Snapshot）。
3. **通过 Spark/Trino/Flink 查询**：任何配置了 Hive Catalog 且兼容 Iceberg 的引擎都可以通过 HMS 发现并查询分层表。

>
> **注意**：分层服务是一个 Flink 作业，用于将 Fluss 表桥接到 Hive Metastore 中的 Iceberg 表。Flink 也常用于数据摄取（通过 SQL），但应用程序也可以直接使用客户端库向 Fluss 写入数据。

## 前置条件

### Java 版本

Fluss 需要 **Java 11 或更高版本**，推荐使用 Java 17（请参阅[部署 Fluss](https://fluss.apache.org/docs/install-deploy/deploying-local-cluster/)）。

>
> **注意**：0.9.1 版本的发布二进制包无法在 Java 11 上运行——TabletServer 会因 `NoSuchMethodError: MappedByteBuffer.duplicate()` 而启动失败，因为该版本是在较新的 JDK 上编译的。使用 0.9.1 二进制包时请使用 Java 17+，或在 JDK 11 上从源码构建 Fluss。

### 运行中的 Hive Metastore

请确保您有一个正在运行的 Hive Metastore 服务（**2.x 或 3.x** 版本）。默认情况下，HMS 监听 Thrift 端口 `9083`（例如 `thrift://<metastore-host>:9083`）。

> [!WARNING]
>
> Iceberg 1.10.1 基于 **Hive 2.3.10** 编译其 Hive Catalog 客户端。该客户端兼容 HMS **2.x 和 3.x** 服务端。HMS **4.x** 使用了不兼容的 Thrift 协议，会导致 `TApplicationException: Invalid method name: 'get_table'` 错误。请使用 HMS 3.x 或更早版本。

### 准备所需的 JAR 包

Iceberg 的 Hive Catalog 类（`HiveCatalog`）与 `iceberg-core` 分开发布，且需要 Hive Metastore 客户端、Hadoop 以及若干传递依赖。您必须提供所有这些依赖包。

#### 用于 Fluss 服务器（CoordinatorServer 和 TabletServer）

下载以下 JAR 包并放置到 `${FLUSS_HOME}/plugins/iceberg/` 目录中：

| # | JAR | 大小 | 用途 |
| --- | --- | --- | --- |
| 1 | [iceberg-hive-metastore-1.10.1.jar](https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-hive-metastore/1.10.1/iceberg-hive-metastore-1.10.1.jar) | 92 KB | 包含 `HiveCatalog` 类 |
| 2 | [hive-exec-2.3.10.jar](https://repo1.maven.org/maven2/org/apache/hive/hive-exec/2.3.10/hive-exec-2.3.10.jar) | 46 MB | Uber JAR：内置 `HiveConf`、`HiveMetaStoreClient`、Thrift、Guava |
| 3 | [hadoop-client-api-3.3.6.jar](https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-api/3.3.6/hadoop-client-api-3.3.6.jar) | 20 MB | Hadoop 公共 API（`Configuration`、`FileSystem`） |
| 4 | [hadoop-client-runtime-3.3.6.jar](https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-runtime/3.3.6/hadoop-client-runtime-3.3.6.jar) | 30 MB | Hadoop 运行时实现 |
| 5 | [commons-logging-1.2.jar](https://repo1.maven.org/maven2/commons-logging/commons-logging/1.2/commons-logging-1.2.jar) | 62 KB | Hadoop 和 Hive 所需的日志门面 |
| 6 | [jackson-core-2.15.2.jar](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.15.2/jackson-core-2.15.2.jar) | 571 KB | JSON 处理 |
| 7 | [jackson-databind-2.15.2.jar](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.15.2/jackson-databind-2.15.2.jar) | 1.5 MB | JSON 数据绑定 |
| 8 | [jackson-annotations-2.15.2.jar](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-annotations/2.15.2/jackson-annotations-2.15.2.jar) | 75 KB | JSON 注解 |

>
> **注意**：Fluss 二进制发行版已在 `plugins/iceberg/` 目录中包含了 `fluss-lake-iceberg-1.0.0.jar`。您无需单独下载它——只需添加上述 8 个 JAR 包即可。

>
> **提示**：`hive-exec-2.3.10.jar` 是一个经过 shaded 处理的 Uber JAR，内置了 Hive Metastore 客户端、`HiveConf`、Apache Thrift、libfb303 和 Guava。使用完整的 `hive-exec`（而不是 `-core` 变体）可以避免逐一排查传递依赖。尽管体积较大，但它是满足所有 Hive 客户端依赖的最简单方式。

#### 用于 Flink 分层服务

将以下 JAR 包放置到 `${FLINK_HOME}/lib` 目录中：

1. **上述全部 8 个 JAR 包**（`iceberg-hive-metastore`、`hive-exec`、`hadoop-client-api`、`hadoop-client-runtime`、`commons-logging`、`jackson-core`、`jackson-databind`、`jackson-annotations`）
2. **Fluss Flink 连接器**：[fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)（请选择与您的 Flink 运行时匹配的版本）
3. **Fluss Lake Iceberg**：[fluss-lake-iceberg-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-iceberg/1.0.0/fluss-lake-iceberg-1.0.0.jar)
4. **Fluss Flink Tiering**：[fluss-flink-tiering-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-tiering/1.0.0/fluss-flink-tiering-1.0.0.jar) —— 分层作业本身的 JAR 包

### Hadoop Classpath 配置（仅限 HDFS）

如果您的仓库位于 **HDFS** 上，Fluss 和 Flink 都必须能够解析 HDFS 路径。这要求类路径中包含 Hadoop 配置文件。

**方式 1：导出 Hadoop Classpath（推荐）**

```bash
export HADOOP_CLASSPATH=`hadoop classpath`
```

**方式 2：复制 Hadoop XML 配置文件**

将 `core-site.xml` 和 `hdfs-site.xml` 复制到 Fluss（`${FLUSS_HOME}/conf/`）和 Flink（`${FLINK_HOME}/conf/`）的配置目录中。

>
> **注意**：如果您的仓库使用本地文件系统路径（用于测试）或 S3/OSS（配合相应的 Fluss 文件系统插件），则无需配置 `HADOOP_CLASSPATH`。

## 配置 Fluss 使用 Hive Metastore

### 集群配置

在 `server.yaml` 中添加以下配置：

```yaml
datalake.format: iceberg
datalake.iceberg.type: hive
datalake.iceberg.uri: thrift://<hive-metastore-host>:9083
datalake.iceberg.warehouse: hdfs://<namenode-host>:9000/user/hive/warehouse
```

Fluss 会移除 `datalake.iceberg.` 前缀，并将剩余属性直接传递给 Iceberg 的 Hive Catalog。初始化 Catalog 时，上述属性会变为 `type=hive`、`uri=thrift://...` 和 `warehouse=hdfs://...`。

> [!NOTE]
>
> 如果您的 Hive 仓库位于云对象存储上，请将 `datalake.iceberg.warehouse` 设置为相应的 URI（例如 `s3://<your-bucket>/warehouse`）并配置所需的文件系统插件。有关 S3 凭证配置，请参阅 [AWS Glue](https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/glue/)。

### 启动分层服务

按照 [Iceberg 分层服务配置](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#start-tiering-service-to-iceberg) 说明准备环境。启动 Flink 分层作业：

```bash
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers <coordinator-host>:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.type hive \
    --datalake.iceberg.uri thrift://<hive-metastore-host>:9083 \
    --datalake.iceberg.warehouse hdfs://<namenode-host>:9000/user/hive/warehouse
```

## 快速开始（Docker Compose）

本节提供了一个完整的 Docker Compose 配置，可端到端运行整个 Hive Metastore 集成。它会启动 HMS、ZooKeeper、Fluss 和 Flink，创建表、插入数据、通过 HMS 将数据分层到 Iceberg 并重新读取回来。无需云账户或 Hadoop 集群——一切均在本地运行。

**前置条件**：已安装 Docker 和 Docker Compose。

创建 `docker-compose.yml` 文件：

```yaml
services:
  # Hive Metastore (Thrift on port 9083, embedded Derby)
  metastore:
    image: apache/hive:3.1.3
    environment:
      SERVICE_NAME: metastore
    ports:
      - "9083:9083"
    healthcheck:
      test: ["CMD-SHELL", "bash -c 'echo > /dev/tcp/localhost/9083' 2>/dev/null"]
      interval: 10s
      timeout: 10s
      retries: 15
      start_period: 90s

  zookeeper:
    image: zookeeper:3.8.4
    healthcheck:
      test: ["CMD", "zkServer.sh", "status"]
      interval: 5s
      timeout: 5s
      retries: 5

  # Downloads plugin JARs into a shared volume
  init-plugins:
    image: amazoncorretto:17
    entrypoint: ["/bin/bash", "-c"]
    command:
      - |
        set -e
        yum install -y curl 2>/dev/null
        mkdir -p /plugins/iceberg
        curl -sSfL -o /plugins/iceberg/iceberg-hive-metastore-1.10.1.jar \
          https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-hive-metastore/1.10.1/iceberg-hive-metastore-1.10.1.jar
        curl -sSfL -o /plugins/iceberg/hive-exec-2.3.10.jar \
          https://repo1.maven.org/maven2/org/apache/hive/hive-exec/2.3.10/hive-exec-2.3.10.jar
        curl -sSfL -o /plugins/iceberg/hadoop-client-api-3.3.6.jar \
          https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-api/3.3.6/hadoop-client-api-3.3.6.jar
        curl -sSfL -o /plugins/iceberg/hadoop-client-runtime-3.3.6.jar \
          https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-runtime/3.3.6/hadoop-client-runtime-3.3.6.jar
        curl -sSfL -o /plugins/iceberg/commons-logging-1.2.jar \
          https://repo1.maven.org/maven2/commons-logging/commons-logging/1.2/commons-logging-1.2.jar
        curl -sSfL -o /plugins/iceberg/jackson-core-2.15.2.jar \
          https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.15.2/jackson-core-2.15.2.jar
        curl -sSfL -o /plugins/iceberg/jackson-databind-2.15.2.jar \
          https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.15.2/jackson-databind-2.15.2.jar
        curl -sSfL -o /plugins/iceberg/jackson-annotations-2.15.2.jar \
          https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-annotations/2.15.2/jackson-annotations-2.15.2.jar
        echo 'Plugins ready:' && ls -la /plugins/iceberg/
    volumes:
      - fluss-plugins:/plugins

  coordinator:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      zookeeper: { condition: service_healthy }
      metastore: { condition: service_healthy }
      init-plugins: { condition: service_completed_successfully }
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        coordinator.host: coordinator
        coordinator.port: 9123
        remote.data.dir: /tmp/fluss/remote-data
        datalake.format: iceberg
        datalake.iceberg.type: hive
        datalake.iceberg.uri: thrift://metastore:9083
        datalake.iceberg.warehouse: /tmp/fluss/warehouse
    volumes:
      - fluss-data:/tmp/fluss
      - fluss-plugins:/opt/fluss/plugins
    healthcheck:
      test: ["CMD-SHELL", "bash -c 'echo > /dev/tcp/coordinator/9123' 2>/dev/null"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s

  tablet-server:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      coordinator: { condition: service_healthy }
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        tablet-server.host: tablet-server
        tablet-server.id: 0
        tablet-server.port: 9124
        data.dir: /tmp/fluss/data
        remote.data.dir: /tmp/fluss/remote-data
        datalake.format: iceberg
        datalake.iceberg.type: hive
        datalake.iceberg.uri: thrift://metastore:9083
        datalake.iceberg.warehouse: /tmp/fluss/warehouse
    volumes:
      - fluss-data:/tmp/fluss
      - fluss-plugins:/opt/fluss/plugins
    healthcheck:
      test: ["CMD-SHELL", "bash -c 'echo > /dev/tcp/tablet-server/9124' 2>/dev/null"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s

  # Flink: creates table, inserts data, starts tiering, reads back
  flink:
    image: amazoncorretto:17
    depends_on:
      tablet-server: { condition: service_healthy }
      metastore: { condition: service_healthy }
    entrypoint: ["/bin/bash", "-c"]
    command:
      - |
        set -e
        yum install -y wget tar gzip procps findutils 2>&1 | tail -3

        echo '=== Installing Flink 1.20.1 ==='
        mkdir -p /opt/flink
        wget -q https://archive.apache.org/dist/flink/flink-1.20.1/flink-1.20.1-bin-scala_2.12.tgz -O /tmp/flink.tgz
        tar -xzf /tmp/flink.tgz -C /opt/flink --strip-components=1 && rm /tmp/flink.tgz

        echo '=== Downloading Flink JARs ==='
        wget -q -O /opt/flink/lib/fluss-flink-1.20-0.9.1-incubating.jar https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/0.9.1-incubating/fluss-flink-1.20-0.9.1-incubating.jar
        wget -q -O /opt/flink/lib/fluss-lake-iceberg-0.9.1-incubating.jar https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-iceberg/0.9.1-incubating/fluss-lake-iceberg-0.9.1-incubating.jar
        wget -q -O /opt/flink/lib/fluss-flink-tiering-0.9.1-incubating.jar https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-tiering/0.9.1-incubating/fluss-flink-tiering-0.9.1-incubating.jar
        wget -q -O /opt/flink/lib/iceberg-hive-metastore-1.10.1.jar https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-hive-metastore/1.10.1/iceberg-hive-metastore-1.10.1.jar
        wget -q -O /opt/flink/lib/hive-exec-2.3.10.jar https://repo1.maven.org/maven2/org/apache/hive/hive-exec/2.3.10/hive-exec-2.3.10.jar
        wget -q -O /opt/flink/lib/hadoop-client-api-3.3.6.jar https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-api/3.3.6/hadoop-client-api-3.3.6.jar
        wget -q -O /opt/flink/lib/hadoop-client-runtime-3.3.6.jar https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-runtime/3.3.6/hadoop-client-runtime-3.3.6.jar
        wget -q -O /opt/flink/lib/commons-logging-1.2.jar https://repo1.maven.org/maven2/commons-logging/commons-logging/1.2/commons-logging-1.2.jar
        wget -q -O /opt/flink/lib/jackson-core-2.15.2.jar https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.15.2/jackson-core-2.15.2.jar
        wget -q -O /opt/flink/lib/jackson-databind-2.15.2.jar https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.15.2/jackson-databind-2.15.2.jar
        wget -q -O /opt/flink/lib/jackson-annotations-2.15.2.jar https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-annotations/2.15.2/jackson-annotations-2.15.2.jar

        echo '=== Starting Flink ==='
        /opt/flink/bin/start-cluster.sh && sleep 10

        echo '=== Creating table + inserting data ==='
        cat > /tmp/setup.sql << 'SQLEOF'
        CREATE CATALOG fluss_catalog WITH ('type' = 'fluss', 'bootstrap.servers' = 'coordinator:9123');
        USE CATALOG fluss_catalog;
        CREATE DATABASE IF NOT EXISTS hive_test_db;
        USE hive_test_db;
        CREATE TABLE hive_validation (
            `event_id` BIGINT,
            `event_type` STRING,
            `severity` STRING,
            `event_date` STRING,
            PRIMARY KEY (`event_id`) NOT ENFORCED
        ) WITH (
            'table.datalake.enabled' = 'true',
            'table.datalake.freshness' = '30s'
        );
        INSERT INTO hive_validation VALUES (1, 'login', 'INFO', '2024-01-01'), (2, 'error', 'CRITICAL', '2024-01-02'), (3, 'logout', 'INFO', '2024-01-03');
        SQLEOF
        sed -i 's/^        //' /tmp/setup.sql
        /opt/flink/bin/sql-client.sh -f /tmp/setup.sql

        echo '=== Starting tiering service ==='
        /opt/flink/bin/flink run -d /opt/flink/lib/fluss-flink-tiering-0.9.1-incubating.jar \
          --fluss.bootstrap.servers coordinator:9123 \
          --datalake.format iceberg \
          --datalake.iceberg.type hive \
          --datalake.iceberg.uri thrift://metastore:9083 \
          --datalake.iceberg.warehouse /tmp/fluss/warehouse

        echo '=== Waiting 60s for tiering to flush ==='
        sleep 60

        echo '=== Reading data back ==='
        cat > /tmp/read.sql << 'SQLEOF'
        CREATE CATALOG fluss_catalog WITH ('type' = 'fluss', 'bootstrap.servers' = 'coordinator:9123');
        USE CATALOG fluss_catalog;
        USE hive_test_db;
        SET 'sql-client.execution.result-mode' = 'TABLEAU';
        SET 'execution.runtime-mode' = 'streaming';
        SELECT * FROM hive_validation LIMIT 3;
        SQLEOF
        sed -i 's/^        //' /tmp/read.sql
        /opt/flink/bin/sql-client.sh -f /tmp/read.sql

        echo '=== DONE ==='
        sleep 3600
    volumes:
      - fluss-data:/tmp/fluss

volumes:
  fluss-data:
  fluss-plugins:
```

运行它：

```bash
docker compose up
```

查看 `flink` 容器日志。大约 3–4 分钟后（包含 JAR 包下载和分层刷盘），您应该会看到：

```text
+----+----------+------------+----------+------------+
| op | event_id | event_type | severity | event_date |
+----+----------+------------+----------+------------+
| +I |        1 |      login |     INFO | 2024-01-01 |
| +I |        2 |      error | CRITICAL | 2024-01-02 |
| +I |        3 |     logout |     INFO | 2024-01-03 |
+----+----------+------------+----------+------------+
Received a total of 3 rows
```

完成后进行清理：

```bash
docker compose down -v
```

## 使用示例

### 创建启用数据湖的表

通过 Flink SQL 连接到 Fluss，并创建一张启用数据湖分层的表：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = '<coordinator-host>:9123'
);

USE CATALOG fluss_catalog;
CREATE DATABASE IF NOT EXISTS my_database;
USE my_database;

CREATE TABLE daily_events (
    `event_id` BIGINT,
    `event_type` STRING,
    `severity` STRING,
    `event_date` STRING,
    PRIMARY KEY (`event_id`) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s'
);
```

Fluss 会在 Hive Metastore 中与您 Fluss 命名空间对应的数据库下创建相应的 Iceberg 表。一旦数据写入且分层服务提交快照，Parquet 文件就会出现在仓库路径中，表即可通过 HMS 查询。

>
> **注意**：必须先在 Fluss Catalog 中创建数据库——Fluss 在 ZooKeeper 中维护自己的数据库注册表。分层期间，Fluss 中的数据库名称与 HMS 数据库名称一一映射。

### 使用 Spark 查询数据

由于 HMS 管理着元数据，您可以在 Apache Spark 中将 HMS 注册为 Iceberg Catalog 并立即查询分层表：

**Spark SQL**

```sql
-- 从 Hive Metastore Catalog 中查询分层后的 Iceberg 表
SELECT * FROM hive_catalog.my_database.daily_events;
```

### 使用 Flink 查询数据（联合读取）

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'streaming';

-- 联合读取 (Union Read)：从 Hive Metastore 中的 Iceberg 快照开始读取，然后继续消费 Fluss Changelog
SELECT * FROM daily_events;
```

>
> **注意**：对于**主键表**，联合读取 (Union Read) 仅支持**流式（streaming）**模式——Iceberg 数据湖格式暂不支持**批处理（batch）**模式，在批模式下会抛出 `UnsupportedOperationException`。在批模式下，您只能查询**已分层的数据**（不包含尚未分层的最新变更），可以通过 Spark/Trino 查询 Hive Metastore 中的 Iceberg 表，或在 Flink 中通过 `SELECT ... FROM daily_events$lake` 查询。日志表（仅追加，无主键）在流批两种模式下均支持联合读取 (Union Read)。

有关联合读取 (Union Read) 和流式读取的详细信息，请参阅[联合读取 (Union Read)](https://fluss.apache.org/docs/streaming-lakehouse/union-read/)和 [Iceberg - 读取表](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#read-tables)。

## 故障排查

| 现象 | 可能原因 | 解决方法 |
| --- | --- | --- |
| `ClassNotFoundException: org.apache.iceberg.hive.HiveCatalog` | 缺少 `iceberg-hive-metastore` JAR 包 | 将 `iceberg-hive-metastore-1.10.1.jar` 添加到 `plugins/iceberg/` |
| `NoClassDefFoundError: org/apache/thrift/TBase` | 缺少 Thrift 类 | 确保完整的 `hive-exec-2.3.10.jar`（而非 `-core`）位于 `plugins/iceberg/` 中 |
| `ClassNotFoundException: org.apache.hadoop.hive.conf.HiveConf$ConfVars` | 缺少 HiveConf | 使用完整的 `hive-exec-2.3.10.jar` Uber JAR（而非 `hive-exec-core`） |
| `NoClassDefFoundError: org/apache/commons/logging/LogFactory` | 缺少 commons-logging | 将 `commons-logging-1.2.jar` 添加到 `plugins/iceberg/` |
| `ClassNotFoundException: com.fasterxml.jackson.core.JsonProcessingException` | 缺少 Jackson | 将 `jackson-core`、`jackson-databind`、`jackson-annotations` JAR 包添加到 `plugins/iceberg/` |
| `TApplicationException: Invalid method name: 'get_table'` | HMS 4.x 不兼容 | 请使用 HMS **2.x 或 3.x**（而非 4.x）。Iceberg 的 Hive 客户端面向 Hive 2.3.x，与 HMS 4.x 的 Thrift 协议不兼容 |
| `NoClassDefFoundError: com/google/common/collect/ImmutableMap` | 缺少 Guava | 确保使用的是完整的 `hive-exec-2.3.10.jar`（它内部已打包 Guava） |
| `NoSuchMethodError: MappedByteBuffer.duplicate()` | 0.9.1 发布二进制包运行在 Java 11 上 | 使用发布二进制包时请采用 Java 17+，或在 JDK 11 上从源码构建 Fluss |

## 延伸阅读

- [Iceberg 集成](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/) —— 表映射、数据类型与配置。
- [湖仓存储](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/) —— 通用分层存储概览。
- [AWS Glue Catalog](https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/glue/) —— 适用于 AWS 环境的替代 Iceberg Catalog。
- [Iceberg Hive Catalog 文档](https://iceberg.apache.org/docs/latest/hive/) —— Iceberg Hive 官方文档。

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
- [欢迎加入](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)

资源

- [技术演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [问题反馈](https://github.com/apache/fluss/issues)
- [版本发布](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称以及羽毛标志均为 Apache 软件基金会在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他标志可能是其各自所有者的商标或注册商标。
