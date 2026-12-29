<!-- Source: https://fluss.apache.org/docs/engine-flink/getting-started/ -->

# Flink 引擎快速入门

## 快速开始

有关运行 Flink 的快速介绍，请参阅[快速开始](https://fluss.apache.org/docs/quickstart/flink/)指南。

## 依赖项

Apache Fluss 将以下 JAR 包发布到 Maven Central：

| 制品（Artifact） | JAR 包 |
| --- | --- |
| 适用于 Flink 2.3 的 Fluss 连接器 | [fluss-flink-2.3-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-2.3/1.0.0/fluss-flink-2.3-1.0.0.jar) |
| 适用于 Flink 2.2 的 Fluss 连接器 | [fluss-flink-2.2-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-2.2/1.0.0/fluss-flink-2.2-1.0.0.jar) |
| 适用于 Flink 1.20 的 Fluss 连接器 | [fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar) |
| 适用于 Flink 1.19 的 Fluss 连接器 | [fluss-flink-1.19-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.19/1.0.0/fluss-flink-1.19-1.0.0.jar) |
| 适用于 Flink 1.18 的 Fluss 连接器 | [fluss-flink-1.18-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.18/1.0.0/fluss-flink-1.18-1.0.0.jar) |

Maven 坐标（以 Flink 1.20 为例）：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-flink-1.20</artifactId>
  <version>1.0.0</version>
</dependency>
```

请使用[校验说明](https://fluss.apache.org/downloads/#verifying-downloads)验证已下载的 JAR 包。

## 支持的 Flink 版本

| Fluss 连接器版本 | 支持的 Flink 版本 |
| --- | --- |
| 1.0 | 1.18, 1.19, 1.20, 2.2, 2.3 |

## 功能支持

Fluss 支持 Apache Flink 的 Table API 和 DataStream API。

对于 Flink 的 Table API，Fluss 支持以下功能：

| 功能支持 | Flink | 说明 |
| --- | --- | --- |
| [SQL Create Catalog](https://fluss.apache.org/docs/engine-flink/ddl/#create-catalog) | ✔️ |  |
| [SQL Create Database](https://fluss.apache.org/docs/engine-flink/ddl/#create-database) | ✔️ |  |
| [SQL Drop Database](https://fluss.apache.org/docs/engine-flink/ddl/#drop-database) | ✔️ |  |
| [SQL Create Table](https://fluss.apache.org/docs/engine-flink/ddl/#create-table) | ✔️ |  |
| [SQL Create Table Like](https://fluss.apache.org/docs/engine-flink/ddl/#create-table-like) | ✔️ |  |
| [SQL Drop Table](https://fluss.apache.org/docs/engine-flink/ddl/#drop-table) | ✔️ |  |
| [SQL Alter Table](https://fluss.apache.org/docs/engine-flink/ddl/#alter-table) | ✔️ | SET/RESET 属性 |
| [SQL Create Materialized Table](https://fluss.apache.org/docs/engine-flink/ddl/#materialized-table) | ✔️ | 仅支持持续刷新（Continuous）模式 |
| [SQL Alter Materialized Table](https://fluss.apache.org/docs/engine-flink/ddl/#alter-materialized-table) | ✔️ | 支持暂停/恢复（Suspend/Resume） |
| [SQL Drop Materialized Table](https://fluss.apache.org/docs/engine-flink/ddl/#drop-materialized-table) | ✔️ |  |
| [SQL Show Partitions](https://fluss.apache.org/docs/engine-flink/ddl/#show-partitions) | ✔️ |  |
| [SQL Add Partition](https://fluss.apache.org/docs/engine-flink/ddl/#add-partition) | ✔️ |  |
| [SQL Drop Partition](https://fluss.apache.org/docs/engine-flink/ddl/#drop-partition) | ✔️ |  |
| [Procedures](https://fluss.apache.org/docs/engine-flink/ddl/#procedures) | ✔️ | ACL 管理与集群配置 |
| [SQL Select](https://fluss.apache.org/docs/engine-flink/reads/) | ✔️ | 同时支持流模式和批模式。 |
| [SQL Limit](https://fluss.apache.org/docs/engine-flink/reads/#limit-read) | ✔️ | 仅适用于日志表 |
| [SQL Insert Into](https://fluss.apache.org/docs/engine-flink/writes/) | ✔️ | 同时支持流模式和批模式。 |
| [SQL Delete From](https://fluss.apache.org/docs/engine-flink/writes/#delete-from) | ✔️ | 仅支持批模式。 |
| [SQL Update](https://fluss.apache.org/docs/engine-flink/writes/#update) | ✔️ | 仅支持批模式。 |
| [SQL Lookup Join](https://fluss.apache.org/docs/engine-flink/lookups/) | ✔️ |  |

对于 Flink 的 DataStream API，更多详细信息请参阅 [DataStream API](https://fluss.apache.org/docs/next/engine-flink/datastream/)。

## 使用 Flink SQL Client 的准备工作

- **下载 Flink**

Flink 可运行在所有类 UNIX 环境上，包括 Linux、Mac OS X 和 Cygwin（适用于 Windows）。如果您尚未下载 Flink，可以下载 Flink 的[二进制发行版](https://flink.apache.org/downloads.html)，然后使用以下命令解压归档文件：

```shell
tar -xzf flink-1.20.3-bin-scala_2.12.tgz
```

- **复制 Fluss Flink 打包 JAR**

从上文的[依赖项](#依赖项)章节下载 Fluss Flink 连接器 JAR 包，并将其复制到 Flink 主目录的 `lib` 目录中：

```shell
cp fluss-flink-1.20-1.0.0.jar <FLINK_HOME>/lib/
```

> [!NOTE]
>
> 如果您使用 [Amazon S3](http://aws.amazon.com/s3/)、[Aliyun OSS](https://www.aliyun.com/product/oss) 或 [HDFS (Hadoop Distributed File System)](https://hadoop.apache.org/docs/stable/) 作为 Fluss 的[远程存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/)，您还应该下载对应的 [Fluss 文件系统 JAR 包](https://fluss.apache.org/downloads/#filesystem-jars)，并将其复制到 Flink 主目录的 `lib` 目录中。

- **启动本地集群**

要启动本地集群，请运行 Flink 自带的 bash 脚本：

```shell
<FLINK_HOME>/bin/start-cluster.sh
```

您可以在浏览器中访问 Web UI [localhost:8081](http://localhost:8081/) 查看 Flink 仪表板，确认集群已启动并正常运行。您也可以使用以下命令检查其状态：

```shell
ps aux | grep flink
```

- **启动 SQL Client**

要快速启动 SQL Client，可以使用提供的脚本：

```shell
<FLINK_HOME>/bin/sql-client.sh
```

- **停止集群**

要快速停止集群及所有正在运行的组件，可以使用提供的脚本：

```shell
<FLINK_HOME>/bin/stop-cluster.sh
```

## 创建 Catalog

您可以使用以下 SQL 语句创建一个 Catalog：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
  'type' = 'fluss',
  'bootstrap.servers' = 'localhost:9123'
);
```

> [!NOTE]
>
> 1. `bootstrap.servers` 表示 Fluss 服务端地址。在配置 `bootstrap.servers` 之前，应先启动 Fluss 服务端。有关如何搭建 Fluss 集群，请参阅[部署 Fluss](https://fluss.apache.org/docs/install-deploy/overview/#how-to-deploy-fluss)。此处假设您的本地机器上正在运行一个 Fluss 集群，且 CoordinatorServer 端口为 9123。
> 2. `bootstrap.servers` 配置用于发现 Fluss 集群中的所有节点。它可以设置为一个或多个（最多三个）以逗号分隔的 Fluss 服务端地址（CoordinatorServer 或 TabletServer 均可）。

## 创建表

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

**Flink SQL**

```sql
CREATE TABLE pk_table (
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT,
  PRIMARY KEY (shop_id, user_id) NOT ENFORCED
) WITH (
  'bucket.num' = '4'
);
```

## 数据写入

要向表中写入新数据，可以在批模式或流模式下使用 `INSERT INTO`：

**Flink SQL**

```sql
-- Execute the flink job in batch mode for current session context
SET 'execution.runtime-mode' = 'batch';
```

**Flink SQL**

```sql
-- use tableau result mode
SET 'sql-client.execution.result-mode' = 'tableau';
```

**Flink SQL**

```sql
INSERT INTO pk_table VALUES
  (1234, 1234, 1, 1),
  (12345, 12345, 2, 2),
  (123456, 123456, 3, 3);
```

要更新主键为 `(1234, 1234)` 的数据记录，请使用 `UPDATE` 语句。`UPDATE` 和 `DELETE FROM` 仅在批模式下受支持，且 `WHERE` 子句可以是任意条件（请参阅 [UPDATE](https://fluss.apache.org/docs/engine-flink/writes/#update) 和 [DELETE FROM](https://fluss.apache.org/docs/engine-flink/writes/#delete-from)）：

**Flink SQL**

```sql
-- should run in batch mode
UPDATE pk_table SET total_amount = 4 WHERE shop_id = 1234 and user_id = 1234;
```

要删除主键为 `(12345, 12345)` 的数据记录，请使用 `DELETE FROM`：

**Flink SQL**

```sql
-- should run in batch mode
DELETE FROM pk_table WHERE shop_id = 12345 and user_id = 12345;
```

## 数据读取

要查询主键为 `(1234, 1234)` 的数据，可以通过在主键上应用过滤条件来执行点查：

**Flink SQL**

```sql
-- should run in batch mode
SELECT * FROM pk_table WHERE shop_id = 1234 and user_id = 1234;
```

要预览表中的部分数据，可以使用 `LIMIT` 子句：

**Flink SQL**

```sql
-- should run in batch mode
SELECT * FROM pk_table LIMIT 10;
```

Fluss 支持在 Flink 流作业中进行增量数据读取：

**Flink SQL**

```sql
-- Submit the flink job in streaming mode for current session.
SET 'execution.runtime-mode' = 'streaming';
```

**Flink SQL**

```sql
-- reading changelogs from the primary-key table from beginning.
SELECT * FROM pk_table /*+ OPTIONS('scan.startup.mode' = 'earliest') */;
```

## 类型转换

Fluss 与 Flink 的集成会自动在 Flink 和 Fluss 数据类型之间进行转换。

### Fluss -> Apache Flink

| Fluss | Flink |
| --- | --- |
| BOOLEAN | BOOLEAN |
| TINYINT | TINYINT |
| SMALLINT | SMALLINT |
| INT | INT |
| BIGINT | BIGINT |
| FLOAT | FLOAT |
| DOUBLE | DOUBLE |
| CHAR | CHAR |
| STRING | STRING |
| DECIMAL | DECIMAL |
| DATE | DATE |
| TIME | TIME |
| TIMESTAMP | TIMESTAMP |
| TIMESTAMP_LTZ | TIMESTAMP_LTZ |
| BYTES | BYTES |
| ARRAY | ARRAY |
| MAP | MAP |
| ROW | ROW |

### Apache Flink -> Fluss

| Flink | Fluss |
| --- | --- |
| BOOLEAN | BOOLEAN |
| SMALLINT | SMALLINT |
| INT | INT |
| BIGINT | BIGINT |
| FLOAT | FLOAT |
| DOUBLE | DOUBLE |
| CHAR | CHAR |
| STRING | STRING |
| DECIMAL | DECIMAL |
| DATE | DATE |
| TIME | TIME |
| TIMESTAMP | TIMESTAMP |
| TIMESTAMP_LTZ | TIMESTAMP_LTZ |
| BYTES | BYTES |
| ARRAY | ARRAY |
| MAP | MAP |
| ROW | ROW |
| VARCHAR | 不支持，建议改用 STRING。 |
| VARBINARY | 不支持，建议改用 BYTES。 |
| INTERVAL | 不支持 |
| MULTISET | 不支持 |
| RAW | 不支持 |
