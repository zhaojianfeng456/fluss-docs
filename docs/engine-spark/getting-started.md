<!-- Source: https://fluss.apache.org/docs/engine-spark/getting-started/ -->

# Spark 引擎快速上手

## 依赖项

Apache Fluss 在 Maven Central 上发布了以下 JAR 包：

| Artifact | JAR 包 |
| --- | --- |
| 适用于 Spark 3.5（Scala 2.12）的 Fluss 连接器 | [fluss-spark-3.5_2.12-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-spark-3.5_2.12/1.0.0/fluss-spark-3.5_2.12-1.0.0.jar) |
| 适用于 Spark 3.4（Scala 2.12）的 Fluss 连接器 | [fluss-spark-3.4_2.12-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-spark-3.4_2.12/1.0.0/fluss-spark-3.4_2.12-1.0.0.jar) |

Maven 坐标（以 Spark 3.5 为例）：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-spark-3.5_2.12</artifactId>
  <version>1.0.0</version>
</dependency>
```

请使用[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验已下载的 JAR 包。

## 支持的 Spark 版本

| Fluss 连接器版本 | 支持的 Spark 版本 |
| --- | --- |
| 1.0 | 3.4, 3.5 |

## 功能支持

Fluss 支持 Apache Spark 的 SQL API 和 Spark Structured Streaming。

| 功能支持 | Spark | 说明 |
| --- | --- | --- |
| [SQL 创建 Catalog](https://fluss.apache.org/docs/engine-spark/ddl/#create-catalog) | ✔️ |  |
| [SQL 创建数据库](https://fluss.apache.org/docs/engine-spark/ddl/#create-database) | ✔️ |  |
| [SQL 删除数据库](https://fluss.apache.org/docs/engine-spark/ddl/#drop-database) | ✔️ |  |
| [SQL 创建表](https://fluss.apache.org/docs/engine-spark/ddl/#create-table) | ✔️ |  |
| [SQL 删除表](https://fluss.apache.org/docs/engine-spark/ddl/#drop-table) | ✔️ |  |
| [SQL 查看表结构](https://fluss.apache.org/docs/engine-spark/ddl/#describe-table) | ✔️ |  |
| [SQL 列出表](https://fluss.apache.org/docs/engine-spark/ddl/#show-tables) | ✔️ |  |
| [SQL 修改表](https://fluss.apache.org/docs/engine-spark/ddl/#alter-table) | ✔️ | SET/UNSET TBLPROPERTIES |
| [SQL 列出分区](https://fluss.apache.org/docs/engine-spark/ddl/#show-partitions) | ✔️ |  |
| [SQL 添加分区](https://fluss.apache.org/docs/engine-spark/ddl/#add-partition) | ✔️ |  |
| [SQL 删除分区](https://fluss.apache.org/docs/engine-spark/ddl/#drop-partition) | ✔️ |  |
| [SQL 查询（批处理）](https://fluss.apache.org/docs/engine-spark/reads/) | ✔️ | 日志表和主键表；启用数据湖后两者均支持联合读取 (Union Read) |
| [SQL 插入数据](https://fluss.apache.org/docs/engine-spark/writes/) | ✔️ | 日志表和主键表 |
| [Structured Streaming 流式读取](https://fluss.apache.org/docs/engine-spark/structured-streaming/#streaming-read) | ✔️ | 日志表和主键表 |
| [Structured Streaming 流式写入](https://fluss.apache.org/docs/engine-spark/structured-streaming/#streaming-write) | ✔️ | 日志表和主键表 |

## 使用 Spark SQL 的准备工作

- **下载 Spark**

Spark 可运行在所有类 UNIX 环境中，即 Linux 和 Mac OS X。你可以从 [Apache Spark 下载](https://spark.apache.org/downloads.html)页面下载 Spark 二进制发行版，然后解压压缩包：

```shell
tar -xzf spark-3.5.7-bin-hadoop3.tgz
```

- **复制 Fluss Spark 打包 JAR**

从上方的[依赖项](#依赖项)部分下载 Fluss Spark 连接器 JAR 包，并将其复制到 Spark 安装目录下的 `jars` 目录中。

```shell
cp fluss-spark-3.5_2.12-1.0.0.jar <SPARK_HOME>/jars/
```

- **启动 Spark SQL**

要快速启动 Spark SQL CLI，可以使用提供的脚本：

```shell
<SPARK_HOME>/bin/spark-sql \
  --conf spark.sql.catalog.fluss_catalog=org.apache.fluss.spark.SparkCatalog \
  --conf spark.sql.catalog.fluss_catalog.bootstrap.servers=localhost:9123 \
  --conf spark.sql.extensions=org.apache.fluss.spark.FlussSparkSessionExtensions
```

或者启动 Spark Shell：

```shell
<SPARK_HOME>/bin/spark-shell \
  --conf spark.sql.catalog.fluss_catalog=org.apache.fluss.spark.SparkCatalog \
  --conf spark.sql.catalog.fluss_catalog.bootstrap.servers=localhost:9123 \
  --conf spark.sql.extensions=org.apache.fluss.spark.FlussSparkSessionExtensions
```

## 创建 Catalog

Fluss Catalog 可以在 `spark-defaults.conf` 中配置，也可以作为命令行参数传入。

使用 `spark-defaults.conf`：

```properties
spark.sql.catalog.fluss_catalog=org.apache.fluss.spark.SparkCatalog
spark.sql.catalog.fluss_catalog.bootstrap.servers=localhost:9123
spark.sql.extensions=org.apache.fluss.spark.FlussSparkSessionExtensions
```

或者在 Scala/Python 中以编程方式配置：

```scala
val spark = SparkSession.builder()
  .config("spark.sql.catalog.fluss_catalog", "org.apache.fluss.spark.SparkCatalog")
  .config("spark.sql.catalog.fluss_catalog.bootstrap.servers", "localhost:9123")
  .config("spark.sql.extensions", "org.apache.fluss.spark.FlussSparkSessionExtensions")
  .getOrCreate()
```

> [!NOTE]
>
> 1. `spark.sql.catalog.fluss_catalog.bootstrap.servers` 表示 Fluss 服务端地址。在配置 `bootstrap.servers` 之前，应先启动 Fluss 服务端。有关如何搭建 Fluss 集群，请参阅[部署 Fluss](https://fluss.apache.org/docs/install-deploy/overview/#how-to-deploy-fluss)。此处假设本机已运行一个 Fluss 集群，且 CoordinatorServer 端口为 9123。
> 2. `spark.sql.catalog.fluss_catalog.bootstrap.servers` 配置用于发现 Fluss 集群中的所有节点。它可以设置为一个或多个（最多三个）以逗号分隔的 Fluss 服务端地址（CoordinatorServer 或 TabletServer 均可）。

## 创建数据库

**Spark SQL**

```sql
USE fluss_catalog;
```

**Spark SQL**

```sql
CREATE DATABASE fluss_db;
USE fluss_db;
```

## 创建表

**Spark SQL**

```sql
CREATE TABLE pk_table (
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT
) TBLPROPERTIES (
  'primary.key' = 'shop_id,user_id',
  'bucket.num' = '4'
);
```

## 数据写入

要向表中追加新数据，可以使用 `INSERT INTO`：

**Spark SQL**

```sql
INSERT INTO pk_table VALUES
  (1234, 1234, 1, 1),
  (12345, 12345, 2, 2),
  (123456, 123456, 3, 3);
```

## 数据读取

要检索数据，可以使用 `SELECT` 语句：

**Spark SQL**

```sql
SELECT * FROM pk_table ORDER BY shop_id;
```

通过列裁剪和过滤预览表中的部分数据：

**Spark SQL**

```sql
SELECT shop_id, total_amount FROM pk_table WHERE num_orders > 1;
```

## 类型转换

Fluss 的 Spark 集成会自动在 Spark 和 Fluss 数据类型之间进行转换。

### Fluss -> Apache Spark

| Fluss | Spark |
| --- | --- |
| BOOLEAN | BooleanType |
| TINYINT | ByteType |
| SMALLINT | ShortType |
| INT | IntegerType |
| BIGINT | LongType |
| FLOAT | FloatType |
| DOUBLE | DoubleType |
| CHAR | CharType |
| STRING | StringType |
| DECIMAL | DecimalType |
| DATE | DateType |
| TIMESTAMP | TimestampNTZType |
| TIMESTAMP_LTZ | TimestampType |
| BYTES | BinaryType |
| ARRAY | ArrayType |
| MAP | MapType |
| ROW | StructType |

> [!NOTE]
>
> `MAP` 类型目前已支持建表和 Schema 映射，但**暂不支持对 MAP 列进行读写操作**。完整的 MAP 类型读写支持即将推出。

### Apache Spark -> Fluss

| Spark | Fluss |
| --- | --- |
| BooleanType | BOOLEAN |
| ByteType | TINYINT |
| ShortType | SMALLINT |
| IntegerType | INT |
| LongType | BIGINT |
| FloatType | FLOAT |
| DoubleType | DOUBLE |
| CharType | CHAR |
| StringType | STRING |
| VarcharType | STRING |
| DecimalType | DECIMAL |
| DateType | DATE |
| TimestampType | TIMESTAMP_LTZ |
| TimestampNTZType | TIMESTAMP |
| BinaryType | BYTES |
| ArrayType | ARRAY |
| MapType | MAP（暂不支持读写） |
| StructType | ROW |

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速上手](https://fluss.apache.org/docs/quickstart/flink/)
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

- [演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [发行版](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称及羽毛徽标均为 Apache 软件基金会（Apache Software Foundation）在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他标志可能是其各自所有者的商标或注册商标。
