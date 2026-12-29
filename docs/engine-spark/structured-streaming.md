<!-- Source: https://fluss.apache.org/docs/engine-spark/structured-streaming/ -->

# Spark Structured Streaming

Fluss 支持通过 [Spark Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) 以流式方式读写数据，从而能够使用 Apache Spark 和 Fluss 构建实时数据流水线。

## 流式写入

Fluss 支持使用 Spark Structured Streaming 向 Fluss 表写入数据，非常适合从流式数据源持续向 Fluss 表摄取数据。

### 写入日志表

**Spark 应用程序**

```scala
// 这里使用 MemoryStream 模拟流式数据源。
val inputData = MemoryStream[(Int, String)]
val inputDF = inputData.toDS().toDF("k", "v")

val query = inputDF.writeStream
  .option("checkpointLocation", "/path/to/checkpoint")
  .toTable("fluss_catalog.fluss.log_table")

query.awaitTermination()
```

### 写入主键表

向主键表写入数据时，如果具有相同主键的记录已存在，则会更新该记录（Upsert 语义）：

**Spark 应用程序**

```scala
// 这里使用 MemoryStream 模拟流式数据源。
val inputData = MemoryStream[(Int, String)]
val inputDF = inputData.toDS().toDF("k", "v")

val query = inputDF.writeStream
  .option("checkpointLocation", "/path/to/checkpoint")
  .toTable("fluss_catalog.fluss.pk_table")

query.awaitTermination()
```

> [!NOTE]
>
> Fluss 通过 Spark 的 Checkpoint 机制为流式写入提供精确一次（Exactly-Once）语义。请务必指定 `checkpointLocation` 以确保容错能力。

## 流式读取

Fluss 支持使用 Spark Structured Streaming 从 Fluss 表读取数据。流式源会在新数据到达时持续读取。

> [!CAUTION]
>
> - 流式读取目前仅支持 `latest` 启动模式。其他模式（`full`、`earliest`）暂不支持，将在未来版本中提供。如需读取有界时间范围的数据，请改用增量批处理读取（参阅[数据读取](https://fluss.apache.org/docs/engine-spark/reads/#time-range-batch-read)）。

### 从日志表读取

**Spark 应用程序**

```scala
val df = spark.readStream
  .option("scan.startup.mode", "latest")
  .table("fluss_catalog.fluss.log_table")

val query = df.writeStream
  .format("console")
  .start()

query.awaitTermination()
```

### 从主键表读取

**Spark 应用程序**

```scala
val df = spark.readStream
  .option("scan.startup.mode", "latest")
  .table("fluss_catalog.fluss.pk_table")

val query = df.writeStream
  .format("console")
  .start()

query.awaitTermination()
```

## 触发模式（Trigger Modes）

Fluss Spark 流式源支持以下 Spark 触发模式：

| 触发模式 | 说明 |
| --- | --- |
| 默认（微批 / micro-batch） | 只要有新数据可用即立即处理。 |
| `Trigger.ProcessingTime(interval)` | 按固定时间间隔处理数据。 |

**示例：**

**Spark 应用程序**

```scala
import org.apache.spark.sql.streaming.Trigger

val df = spark.readStream
  .option("scan.startup.mode", "latest")
  .table("fluss_catalog.fluss.my_table")

// 处理时间触发器（每 5 秒触发一次）
val query = df.writeStream
  .format("console")
  .trigger(Trigger.ProcessingTime("5 seconds"))
  .start()

query.awaitTermination()
```

## 端到端示例

以下是一个完整示例，演示如何从一张 Fluss 表读取数据并写入另一张 Fluss 表：

**Spark 应用程序**

```scala
import org.apache.spark.sql.SparkSession

val spark = SparkSession.builder()
  .config("spark.sql.catalog.fluss_catalog", "org.apache.fluss.spark.SparkCatalog")
  .config("spark.sql.catalog.fluss_catalog.bootstrap.servers", "localhost:9123")
  .config("spark.sql.defaultCatalog", "fluss_catalog")
  .config("spark.sql.extensions", "org.apache.fluss.spark.FlussSparkSessionExtensions")
  .getOrCreate()

// 创建源表和目标表
spark.sql("CREATE TABLE IF NOT EXISTS source_table (id INT, data STRING)")
spark.sql("""
  CREATE TABLE IF NOT EXISTS sink_table (id INT, data STRING)
  TBLPROPERTIES ('primary.key' = 'id')
""")

// 从源表读取
val sourceDF = spark.readStream
  .option("scan.startup.mode", "latest")
  .table("fluss_catalog.fluss.source_table")

// 写入目标表
val query = sourceDF.writeStream
  .option("checkpointLocation", "/tmp/fluss-streaming-checkpoint")
  .toTable("fluss_catalog.fluss.sink_table")

query.awaitTermination()
```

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
