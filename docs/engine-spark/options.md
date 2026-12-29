<!-- Source: https://fluss.apache.org/docs/engine-spark/options/ -->

# Spark 连接器选项

本页面列出了 Fluss Spark 连接器的所有可用选项。

## 读取选项

以下 Spark 配置可用于控制批处理和流式读取的行为。这些选项可在 Spark SQL 中使用 `SET` 设置，或在 Spark 应用程序中通过 `spark.conf.set()` 设置。所有选项均以 `spark.sql.fluss.` 为前缀。

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `spark.sql.fluss.scan.startup.mode` | `full` | 读取 Fluss 表时的启动模式。支持的值：• `full`（默认）：对于主键表，读取完整 Snapshot 并与日志变更合并；对于日志表，从最早的 Offset 开始读取。• `earliest`：从最早的日志/Changelog Offset 开始读取。• `latest`：从最新的日志/Changelog Offset 开始读取。**注意：** 此选项仅影响 Structured Streaming 流式读取，且目前在流式读取中仅支持 `latest` 模式。批处理读取会忽略此选项：普通批处理读取始终读取全表，而时间范围批处理读取则是按单次查询指定的（见下文）。 |
| `spark.sql.fluss.read.optimized` | `false` | 若为 `true`，Spark 将仅从数据湖 Snapshot 或 KV Snapshot 中读取数据，而不合并日志变更。这可以提高读取性能，但对于主键表可能会返回略微滞后的数据。 |
| `spark.sql.fluss.scan.poll.timeout` | `10000ms` | 日志扫描器拉取记录的超时时间。 |
| `spark.sql.fluss.scan.maxRecordsPerPartition` | (无) | 批处理读取日志表时，每个 Spark 输入分区的最大记录数。接受正 `Long` 值。配置后，每个超出该值的有界 Fluss 分桶 Offset 范围会被拆分为多个 Spark 输入分区。默认禁用；它仅改变扫描并行度，不会改变返回的数据行。**注意：** 此选项目前不支持[联合读取 (Union Read)](https://fluss.apache.org/docs/engine-spark/reads/#lake-enabled-tables-union-read)模式，在该模式下会被忽略。 |

## 单次查询读取选项

以下选项仅配置单次读取，**不会**从会话配置中读取，因此时间窗口绝不会泄漏到后续读取中。在 SQL 中，它们通过 `fluss_incremental_between_timestamp(...)` 表值函数设置；在 DataFrame API 中，通过 `spark.read.option(...)` 设置（不带 `spark.sql.fluss.` 前缀）。完整语义请参阅[数据读取](https://fluss.apache.org/docs/engine-spark/reads/#time-range-batch-read)。

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `scan.incremental.start.timestamp` | (无) | 启用增量（时间范围）批处理读取，并设置窗口的**包含（左闭）**下界。接受毫秒级 Unix 时间戳（例如 `1678883047356`）或按 Spark 会话时区（`spark.sql.session.timeZone`）解析的 `yyyy-MM-dd HH:mm:ss` 日期时间（例如 `2023-12-09 23:09:12`）。空白或无法解析的值会快速失败，而不会回退为全表读取。仅适用于批处理读取，对流式读取无效。仅返回 Fluss 仍保留的数据（受限于 `table.log.ttl`），因此早于保留期的时间戳只会返回更少的行。 |
| `scan.incremental.end.timestamp` | (无) | 增量批处理读取的**不包含（右开）**上界，构成左闭右开的 `[start, end)` 窗口。值格式与 `scan.incremental.start.timestamp` 相同；未设置时读取至最新提交的数据。表值函数始终会写入一个具体时间戳，在语句解析时固定上界。未设置 `scan.incremental.start.timestamp` 却设置该选项会快速失败；起始时间未严格早于结束时间的窗口同样会快速失败。 |

读取时，上下边界都会与记录的提交时间戳进行比较，因此即使数据已分层至远程存储（此时将时间戳解析为日志 Offset 的精度仅取决于服务端时间索引），时间窗口依然精确。
