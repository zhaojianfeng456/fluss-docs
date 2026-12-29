<!-- Source: https://fluss.apache.org/docs/engine-spark/reads/ -->

# Spark 数据读取

Fluss 支持使用 [Apache Spark](https://spark.apache.org/) 的 SQL API 对日志表和主键表进行批处理读取。

> [!TIP]
>
> 如需了解流式读取，请参阅 [Structured Streaming 流式读取](https://fluss.apache.org/docs/engine-spark/structured-streaming/#streaming-read) 章节。

## 批处理读取

### 日志表

你可以使用 `SELECT` 语句从日志表中读取数据。

#### 示例

1. 创建表并准备数据：

**Spark SQL**

```sql
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
);
```

**Spark SQL**

```sql
INSERT INTO log_table VALUES
  (600, 21, 601, 'addr1'),
  (700, 22, 602, 'addr2'),
  (800, 23, 603, 'addr3'),
  (900, 24, 604, 'addr4'),
  (1000, 25, 605, 'addr5');
```

2. 查询数据：

**Spark SQL**

```sql
SELECT * FROM log_table ORDER BY order_id;
```

#### 列裁剪（Projection）

列裁剪通过仅读取查询中使用的列来最大程度地减少 I/O：

**Spark SQL**

```sql
SELECT address, item_id FROM log_table ORDER BY order_id;
```

#### 过滤（Filter）

应用过滤条件以减少读取的数据量：

**Spark SQL**

```sql
SELECT * FROM log_table WHERE amount % 2 = 0 ORDER BY order_id;
```

#### 列裁剪 + 过滤

列裁剪和过滤可以结合使用，以实现高效查询：

**Spark SQL**

```sql
SELECT order_id, item_id FROM log_table
WHERE order_id >= 900 ORDER BY order_id;
```

### 分区日志表

从分区日志表读取数据支持分区过滤：

**Spark SQL**

```sql
CREATE TABLE part_log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING,
  dt STRING
) PARTITIONED BY (dt);
```

**Spark SQL**

```sql
INSERT INTO part_log_table VALUES
  (600, 21, 601, 'addr1', '2026-01-01'),
  (700, 22, 602, 'addr2', '2026-01-01'),
  (800, 23, 603, 'addr3', '2026-01-02'),
  (900, 24, 604, 'addr4', '2026-01-02'),
  (1000, 25, 605, 'addr5', '2026-01-03');
```

**Spark SQL**

```sql
-- 带分区过滤的读取
SELECT * FROM part_log_table WHERE dt = '2026-01-01' ORDER BY order_id;
```

**Spark SQL**

```sql
-- 带多分区过滤的读取
SELECT order_id, address, dt FROM part_log_table
WHERE dt IN ('2026-01-01', '2026-01-02')
ORDER BY order_id;
```

### 主键表

Fluss Source 支持对主键表进行批处理读取。它会读取最新的 Snapshot 并与日志变更合并，从而提供最新的数据视图。

#### 示例

1. 创建表并准备数据：

**Spark SQL**

```sql
CREATE TABLE pk_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
) TBLPROPERTIES (
  'primary.key' = 'order_id',
  'bucket.num' = '1'
);
```

**Spark SQL**

```sql
INSERT INTO pk_table VALUES
  (600, 21, 601, 'addr1'),
  (700, 22, 602, 'addr2'),
  (800, 23, 603, 'addr3'),
  (900, 24, 604, 'addr4'),
  (1000, 25, 605, 'addr5');
```

2. 查询数据：

**Spark SQL**

```sql
SELECT * FROM pk_table ORDER BY order_id;
```

3. 执行 Upsert 后，查询会反映最新值：

**Spark SQL**

```sql
-- Upsert 数据
INSERT INTO pk_table VALUES
  (700, 220, 602, 'addr2'),
  (900, 240, 604, 'addr4'),
  (1100, 260, 606, 'addr6');
```

**Spark SQL**

```sql
-- 查询反映最新数据
SELECT order_id, item_id, address FROM pk_table
WHERE amount <= 603 ORDER BY order_id;
```

### 分区主键表

从分区主键表读取数据同样支持分区过滤：

**Spark SQL**

```sql
CREATE TABLE part_pk_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING,
  dt STRING
) PARTITIONED BY (dt) TBLPROPERTIES (
  'primary.key' = 'order_id,dt',
  'bucket.num' = '1'
);
```

**Spark SQL**

```sql
INSERT INTO part_pk_table VALUES
  (600, 21, 601, 'addr1', '2026-01-01'),
  (700, 22, 602, 'addr2', '2026-01-01'),
  (800, 23, 603, 'addr3', '2026-01-02'),
  (900, 24, 604, 'addr4', '2026-01-02'),
  (1000, 25, 605, 'addr5', '2026-01-03');
```

**Spark SQL**

```sql
-- 带分区过滤的读取
SELECT * FROM part_pk_table
WHERE dt = '2026-01-01'
ORDER BY order_id;
```

**Spark SQL**

```sql
-- 带多分区过滤的读取
SELECT * FROM part_pk_table
WHERE dt IN ('2026-01-01', '2026-01-02')
ORDER BY order_id;
```

### 启用数据湖的表（联合读取 / Union Read）

当表配置了 `table.datalake.enabled = 'true'` 时，其数据分布在两层中：

- **最新数据**保留在 Fluss 中（实时层，亚秒级新鲜度）
- **历史数据**分层存储至数据湖（如 Paimon、Iceberg、Hudi）

Fluss Spark 连接器支持**联合读取 (Union Read)**，将这两层数据结合起来，提供完整且最新的数据视图。这使得 Fluss 只需在集群中存储一小部分数据集（降低成本），同时由数据湖作为完整历史数据的存储源。

#### 联合读取 (Union Read)

要读取完整数据集，只需直接查询该表即可。Spark 连接器会自动联合来自 Fluss 和数据湖存储的数据：

**Spark SQL**

```sql
-- 查询将联合来自 Fluss 和数据湖的数据
SELECT SUM(total_price) AS total_revenue FROM fluss_order_with_lake;
```

联合读取同时适用于**日志表**和**主键表**：

- **日志表**：将 Fluss 日志数据与数据湖历史数据合并
- **主键表**：使用排序合并（Sort-Merge）将数据湖 Snapshot 数据与最近的 KV 日志变更结合，以提供最新的数据视图

#### 示例

1. 创建启用数据湖的表：

**Spark SQL**

```sql
CREATE TABLE fluss_order_with_lake (
  order_key BIGINT,
  cust_key INT NOT NULL,
  total_price DECIMAL(15, 2),
  order_date DATE,
  order_priority STRING,
  clerk STRING
) TBLPROPERTIES (
  'table.datalake.enabled' = 'true',
  'table.datalake.freshness' = '30s'
);
```

2. 插入数据（数据湖分层服务会持续将数据分层至数据湖）：

**Spark SQL**

```sql
INSERT INTO fluss_order_with_lake VALUES
  (1001, 101, 150.50, DATE '2026-01-01', 'HIGH', 'clerk_A'),
  (1002, 102, 250.75, DATE '2026-01-01', 'MEDIUM', 'clerk_B'),
  (1003, 103, 350.00, DATE '2026-01-02', 'LOW', 'clerk_C');
```

3. 使用联合读取进行查询：

**Spark SQL**

```sql
-- 返回结合了 Fluss 与数据湖数据的完整视图
SELECT SUM(total_price) AS total_revenue FROM fluss_order_with_lake;
```

## 时间范围批处理读取

时间范围批处理读取返回在 `[start, end)` 时间窗口内（按提交时间戳左闭右开）写入 Fluss 的数据。这是构建增量流水线的基础组件，例如每小时运行一次、仅读取过去一小时写入行的作业。

时间戳值可以是毫秒级 Unix 时间戳（Epoch Milliseconds），也可以是按 Spark 会话时区（`spark.sql.session.timeZone`）解析的 `yyyy-MM-dd HH:mm:ss` 日期时间字符串。

### 输出语义

| 表类型 | `[t1, t2)` 窗口读取的输出 |
| --- | --- |
| **日志表** | 在窗口内追加的每一条记录。 |
| **主键表** | 在窗口内**插入或更新**过主键的行，并折叠为截至 `t2` 时的最新值。在窗口内仅被删除的主键会被排除（即结果保留 `+I`/`+U` 后像，丢弃 `-U`/`-D`）。 |
| **启用数据湖的表** | 与底层日志表或主键表相同，但**仅从 Fluss 读取**。时间范围读取永远不会联合数据湖 Snapshot，因此受限于 Fluss 中仍保留的数据（见下文）。 |

### 使用表值函数（SQL 推荐）

`fluss_incremental_between_timestamp(table, start[, end])` 可在单条语句中读取一个时间窗口。省略 `end` 则读取到语句解析（Analyze）时刻为止。

**Spark SQL**

```sql
-- 读取日志表过去一小时的数据（毫秒级时间戳形式）
SELECT * FROM fluss_incremental_between_timestamp('log_table', '1767225600000', '1767312000000')
ORDER BY order_id;
```

**Spark SQL**

```sql
-- 主键表的增量变更（日期时间形式）
-- 返回窗口内发生变更的每个主键的最新值；已删除的主键会被排除
SELECT * FROM fluss_incremental_between_timestamp(
  'pk_table', '2026-01-01 00:00:00', '2026-01-02 00:00:00')
ORDER BY order_id;
```

**Spark SQL**

```sql
-- 省略结束时间，从起始时间戳读取至语句解析时刻
SELECT * FROM fluss_incremental_between_timestamp('log_table', '2026-01-01 00:00:00');
```

start/end 参数可以是任意常量表达式，因此无需在 SQL 外部计算滚动窗口：

**Spark SQL**

```sql
-- 过去一小时，毫秒级时间戳形式（unix_timestamp() 返回秒）
SELECT * FROM fluss_incremental_between_timestamp(
  'log_table',
  CAST((unix_timestamp() - 3600) * 1000 AS STRING),
  CAST(unix_timestamp() * 1000 AS STRING));

-- 过去一小时，日期时间字符串形式
SELECT * FROM fluss_incremental_between_timestamp(
  'log_table',
  date_format(now() - INTERVAL 1 HOUR, 'yyyy-MM-dd HH:mm:ss'),
  date_format(now(), 'yyyy-MM-dd HH:mm:ss'));
```

`table` 参数为字符串，支持 `table`、`database.table` 或 `catalog.database.table`；未限定名称会根据当前 Catalog 和数据库进行解析。`start`/`end` 参数支持字符串（毫秒级时间戳或 `yyyy-MM-dd HH:mm:ss`）、整数毫秒级时间戳、`DATE`（当天起始时刻）或 `TIMESTAMP`/`TIMESTAMP_NTZ` 字面量——均按 Spark 会话时区解析——且可由上述日期时间函数等常量表达式生成（不允许引用列）。返回结果为普通关系表，因此列裁剪、过滤和关联（Join）均可照常使用。

> [!NOTE]
>
> 该函数由 Fluss Spark 会话扩展提供，因此必须配置 `spark.sql.extensions=org.apache.fluss.spark.FlussSparkSessionExtensions`（参阅[快速上手](https://fluss.apache.org/docs/engine-spark/getting-started/)）。其选项仅作用于该次查询。
> Fluss 使用 `[start, end)`（包含起始，不包含结束）。这与 Paimon 中名称相似的 `paimon_incremental_between_timestamp` 不同，后者是左开右闭（不包含起始，包含结束）。

### 使用 DataFrame API

同样的时间窗口也可以通过扫描选项表达，这也是在 DataFrame API 中的配置方式。设置 `scan.incremental.start.timestamp` 会将批处理读取转为增量读取；`scan.incremental.end.timestamp` 为可选项，未设置时将读取至最新提交的数据：

**Spark Scala**

```scala
spark.read
  .option("scan.incremental.start.timestamp", "2026-01-01 00:00:00")
  .option("scan.incremental.end.timestamp", "2026-01-02 00:00:00")
  .table("fluss_catalog.fluss.log_table")
```

> [!NOTE]
>
> `scan.incremental.*` 选项仅为单次查询级读取选项。与[连接器选项](https://fluss.apache.org/docs/engine-spark/options/)中的选项不同，它们**不会**从会话配置中读取（`SET spark.sql.fluss.scan.incremental...` 无效），从而避免时间窗口无意中影响到同一会话中的后续读取。

> [!WARNING]
>
> 时间范围读取仅返回 Fluss 仍保留的数据，受限于 `table.log.ttl`（默认 7 天）。时间窗口早于保留期**不会**报错：已清理的部分只会返回更少的行，甚至不返回任何行，因此结果始终是所请求窗口的子集。如需回溯更早的数据，请调大 `table.log.ttl`。仅存在于分层数据湖存储中的数据不会被此模式读取。
> 起始时间戳通过服务端的时间戳到 Offset 查询来定位扫描起点，随后在读取时对每条记录的提交时间戳应用起止边界条件，因此即使数据已分层至远程存储，时间窗口依然精确。
> 当窗口起点早于表的保证保留期时，查询规划阶段会在 Driver 端记录一条 `WARN` 日志。这是基于表当前 `table.log.ttl` 推导出的保守提示，并非关于数据是否已被删除的精确判断：它可能误报（过期段是延迟删除的，数据可能仍可读），也可能漏报（无法感知窗口早于建表时间，或整批分区已被 `table.auto-partition.num-retention` 清理），且仅反映 `table.log.ttl` 的当前值，而不考虑其历史变更。

> [!NOTE]
>
> 格式错误的窗口定义会被直接拒绝，而不会静默改变语义：空白或无法解析的起始时间戳、未设置起始时间戳却设置了结束时间戳（结束时间戳不能单独截断普通批处理读取），以及起始时间未严格早于结束时间的窗口——无论是通过表值函数（在语句解析阶段即被拒绝）还是通过 DataFrame 选项传入。在有效窗口内没有数据的分桶会返回空结果。

## 所有数据类型

Fluss Spark 连接器支持读取所有 Fluss 数据类型，包括嵌套类型：

> [!NOTE]
>
> `MAP` 类型目前**暂不支持**读取操作。完整的 MAP 类型读取支持即将推出。

**Spark SQL**

```sql
CREATE TABLE all_types_table (
  id INT,
  flag BOOLEAN,
  small SHORT,
  value INT,
  big BIGINT,
  real FLOAT,
  amount DOUBLE,
  name STRING,
  decimal_val DECIMAL(10, 2),
  date_val DATE,
  timestamp_ntz_val TIMESTAMP,
  timestamp_ltz_val TIMESTAMP_LTZ,
  arr ARRAY<INT>,
  struct_col STRUCT<col1: INT, col2: STRING>
);
```

**Spark SQL**

```sql
INSERT INTO all_types_table VALUES
  (1, true, 100, 1000, 10000, 12.34, 56.78, 'string_val',
   123.45, DATE '2026-01-01', TIMESTAMP '2026-01-01 12:00:00', TIMESTAMP '2026-01-01 12:00:00',
   ARRAY(1, 2, 3), STRUCT(100, 'nested_value')),
  (2, false, 200, 2000, 20000, 23.45, 67.89, 'another_str',
   223.45, DATE '2026-01-02', TIMESTAMP '2026-01-02 12:00:00', TIMESTAMP '2026-01-02 12:00:00',
   ARRAY(4, 5, 6), STRUCT(200, 'nested_value2'));
```

**Spark SQL**

```sql
SELECT * FROM all_types_table;
```

## 读优化模式（Read Optimized Mode）

对于主键表，Fluss 默认读取最新的 Snapshot 并与日志变更合并，以返回最新数据。你可以启用**读优化模式**来跳过合并步骤，仅读取 Snapshot 数据，以牺牲数据新鲜度换取更高的查询性能。

**Spark SQL**

```sql
-- 为主键表启用读优化模式
SET spark.sql.fluss.read.optimized=true;

-- 查询仅返回 Snapshot 数据（可能略微滞后）
SELECT * FROM pk_table;
```

有关所有可用读取选项的更多详情，请参阅[连接器选项](https://fluss.apache.org/docs/engine-spark/options/#read-options)页面。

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
