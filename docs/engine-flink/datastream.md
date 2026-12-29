<!-- Source: https://fluss.apache.org/docs/engine-flink/datastream/ -->

# Flink DataStream API

## 概述

适用于 Apache Flink 的 Fluss DataStream 连接器提供了用于从 Fluss 表读取数据的 Flink DataStream Source 实现，以及用于向 Fluss 表写入数据的 Flink DataStream Sink 实现。它允许你将 Fluss 表与 Flink 的 DataStream API 无缝集成，从而在 Flink 应用程序中处理来自 Fluss 的数据。

Fluss DataStream 连接器的主要特性包括：

- 支持同时读取主键表和日志表
- 支持投影下推（projection pushdown）以选择特定字段
- 支持在 Arrow 日志表上进行过滤下推（filter pushdown）
- 灵活的 Offset 初始化策略
- 支持自定义反序列化/序列化 Schema，用于在 Fluss 记录与你的数据类型之间进行转换
- 支持同时写入主键表和日志表
- 支持不同的操作类型（`INSERT`、`UPDATE`、`DELETE`）
- 可通过自定义选项配置 Sink 行为
- 自动处理主键表的 Upsert 操作

## 依赖

要在 Flink DataStream API 中使用 Fluss DataStream 连接器，你需要根据所使用的 Flink 版本，在 `pom.xml` 文件中添加以下依赖。Fluss DataStream 连接器支持 Flink 1.18、1.19 和 1.20 版本。

**Tab: Flink 1.20**

```xml
<!-- https://mvnrepository.com/artifact/org.apache.fluss/fluss-flink-1.20 -->
<dependency>
    <groupId>org.apache.fluss</groupId>
    <artifactId>fluss-flink-1.20</artifactId>
    <version>1.0.0</version>
</dependency>
```

**Tab: Flink 1.19**

```xml
<!-- https://mvnrepository.com/artifact/org.apache.fluss/fluss-flink-1.19 -->
<dependency>
    <groupId>org.apache.fluss</groupId>
    <artifactId>fluss-flink-1.19</artifactId>
    <version>1.0.0</version>
</dependency>
```

**Tab: Flink 1.18**

```xml
<!-- https://mvnrepository.com/artifact/org.apache.fluss/fluss-flink-1.18 -->
<dependency>
    <groupId>org.apache.fluss</groupId>
    <artifactId>fluss-flink-1.18</artifactId>
    <version>1.0.0</version>
</dependency>
```

## DataStream Source

### 初始化

Fluss DataStream API 的主要入口点是 `FlussSource` 类。你可以使用构建器模式（builder pattern）创建 `FlussSource` 实例，从而逐步配置 Source 连接器。

```java
// 使用构建器模式创建 FlussSource
FlussSource<Order> flussSource = FlussSource.<Order>builder()
    .setBootstrapServers("localhost:9123")
    .setDatabase("mydb")
    .setTable("orders")
    .setProjectedFields("orderId", "amount")
    .setStartingOffsets(OffsetsInitializer.earliest())
    .setScanPartitionDiscoveryIntervalMs(1000L)
    .setDeserializationSchema(new OrderDeserializationSchema())
    .build();

DataStreamSource<Order> stream =
        env.fromSource(flussSource, WatermarkStrategy.noWatermarks(), "Fluss Orders Source");

stream.print();
```

### 配置选项

`FlussSourceBuilder` 提供了多个用于配置 Source 连接器的方法：

#### 必填参数

- **setBootstrapServers(String bootstrapServers):** 设置 Fluss Source 连接的 bootstrap servers
- **setDatabase(String database):** 设置 Fluss Source 的数据库名称
- **setTable(String table):** 设置 Fluss Source 的表名称
- **setDeserializationSchema(FlussDeserializationSchema<T> schema):** 设置用于将 Fluss 记录转换为输出记录的反序列化 Schema

#### 可选参数

- **setProjectedFields(String... projectedFieldNames):** 设置要从表中投影的字段（如果未指定，则包含所有字段）
- **setFilter(Predicate filter):** 设置用于服务端记录批次过滤的谓词（predicate）
- **setScanPartitionDiscoveryIntervalMs(long intervalMs):** 设置发现新分区的时间间隔（默认：来自配置）
- **setStartingOffsets(OffsetsInitializer initializer):** 设置确定起始 Offset 的策略（默认：`OffsetsInitializer.full()`）
- **setBatch():** 选择 Fluss 批读取路径；如果未指定结束 Offset，Source 将在启动时捕获的最新 Offset 处停止
- **setStoppingOffsets(OffsetsInitializer initializer):** 设置确定结束 Offset 的策略（参见 [读取模式与 Offset 范围](#读取模式与-offset-范围)）
- **setFlussConfig(Configuration flussConf):** 设置自定义的 Fluss 配置属性

### Offset 初始化器（Offset Initializers）

`OffsetsInitializer` 接口提供了多个工厂方法，用于创建不同类型的初始化器：

- **OffsetsInitializer.earliest():** 将 Offset 初始化为每个分桶最早可用的 Offset
- **OffsetsInitializer.latest():** 将 Offset 初始化为每个分桶最新的 Offset
- **OffsetsInitializer.full():** 在首次启动时对表执行全量快照读取：
  - 对于**日志表：** 从最早的日志 Offset 开始读取（等同于 `earliest()`）
  - 对于**主键表：** 读取最新的快照，该快照物化了表上的所有变更
- **OffsetsInitializer.timestamp(long timestamp):** 根据给定的时间戳初始化 Offset

**示例：**

```java
// 从最早可用的 Offset 开始读取
FlussSource<Order> source = FlussSource.<Order>builder()
    .setStartingOffsets(OffsetsInitializer.earliest())
    // 其他配置...
    .build();

// 从最新的 Offset 开始读取
FlussSource<Order> source = FlussSource.<Order>builder()
    .setStartingOffsets(OffsetsInitializer.latest())
    // 其他配置...
    .build();

// 从特定时间戳开始读取
FlussSource<Order> source = FlussSource.<Order>builder()
    .setStartingOffsets(OffsetsInitializer.timestamp(System.currentTimeMillis() - 3600 * 1000))
    // 其他配置...
    .build();
```

### 读取模式与 Offset 范围

读取模式与 Offset 范围是相互独立配置的：

- `setBatch()` 选择 Fluss 批读取路径。如果未指定结束 Offset，批读取将在 Source 启动时捕获的最新 Offset 处停止。
- `setStartingOffsets(OffsetsInitializer)` 设置 Offset 范围的起点。
- `setStoppingOffsets(OffsetsInitializer)` 设置 Offset 范围的终点。在流模式下，配置结束 Offset 会使 Source 变为有界（bounded）。在批模式下，它会覆盖日志表读取默认的最新结束 Offset。

已弃用的 `setBounded()` 方法作为 `setBatch()` 的兼容别名保留。

支持的结束 Offset 初始化器包括 `OffsetsInitializer.latest()` 和 `OffsetsInitializer.timestamp(long)`。显式结束 Offset 支持日志表以及主键表的 Changelog（使用 earliest/latest/timestamp 起始 Offset），但不支持主键表的全量启动模式或数据湖联合读取（Union Read）。

**示例：**

```java
// 在流模式下回放有界时间范围
FlussSource<Order> timeRangeSource = FlussSource.<Order>builder()
    .setStartingOffsets(OffsetsInitializer.timestamp(System.currentTimeMillis() - 3600 * 1000))
    .setStoppingOffsets(OffsetsInitializer.timestamp(System.currentTimeMillis()))
    // 其他配置...
    .build();

// 通过 Fluss 批读取路径读取同类型的 Offset 范围
FlussSource<Order> batchRangeSource = FlussSource.<Order>builder()
    .setBatch()
    .setStartingOffsets(OffsetsInitializer.earliest())
    .setStoppingOffsets(OffsetsInitializer.timestamp(System.currentTimeMillis()))
    // 其他配置...
    .build();
```

### 反序列化 Schema（Deserialization Schemas）

`FlussDeserializationSchema` 接口用于将 Fluss 记录转换为你期望的输出类型。Fluss 提供了一些内置实现：

- **RowDataDeserializationSchema** - 将 Fluss 记录转换为 Flink 的 `RowData` 对象
- **JsonStringDeserializationSchema** - 将 Fluss 记录转换为 JSON 字符串

你也可以通过实现 `FlussDeserializationSchema` 接口来编写自定义的反序列化 Schema：

```java
public class OrderDeserializationSchema implements FlussDeserializationSchema<Order> {
    @Override
    public void open(InitializationContext context) throws Exception {
        // 如有需要，在此编写初始化代码
    }

    @Override
    public Order deserialize(LogRecord record) throws Exception {
        InternalRow row = record.getRow();

        // 从行中提取字段
        long orderId = row.getLong(0);
        long itemId = row.getLong(1);
        int amount = row.getInt(2);
        String address = row.getString(3).toString();

        // 创建并返回你的自定义对象
        return new Order(orderId, itemId, amount, address);
    }

    @Override
    public TypeInformation<Order> getProducedType(RowType rowSchema) {
        return TypeInformation.of(Order.class);
    }
}
```

### 示例

#### 读取主键表

读取主键表时，Fluss DataStream 连接器会自动处理数据的更新。对于每次更新，它都会输出记录更新前和更新后的两个版本，并附带相应的 `RowKind`（`INSERT`、`UPDATE_BEFORE`、`UPDATE_AFTER`、`DELETE`）。

```java
// 为主键表创建 FlussSource
FlussSource<RowData> flussSource = FlussSource.<RowData>builder()
    .setBootstrapServers("localhost:9123")
    .setDatabase("mydb")
    .setTable("orders_pk")
    .setStartingOffsets(OffsetsInitializer.earliest())
    .setDeserializationSchema(new RowDataDeserializationSchema())
    .build();

// 从 FlussSource 创建 DataStream
DataStreamSource<RowData> stream = env.fromSource(
    flussSource,
    WatermarkStrategy.noWatermarks(),
    "Fluss PK Source"
);

// 处理流以应对不同的 RowKind
// 处理 INSERT、UPDATE_BEFORE、UPDATE_AFTER、DELETE 事件
```

**注意：** 如果你要将 `RowData` 映射为 POJO 对象，可能需要一并包含行的操作类型（row kind）。

#### 读取日志表

读取日志表时，由于日志表仅支持追加（append），所有记录均以 `RowKind.INSERT` 发出。

```java
// 为日志表创建 FlussSource
FlussSource<RowData> flussSource = FlussSource.<RowData>builder()
    .setBootstrapServers("localhost:9123")
    .setDatabase("mydb")
    .setTable("orders_log")
    .setStartingOffsets(OffsetsInitializer.earliest())
    .setDeserializationSchema(new RowDataDeserializationSchema())
    .build();

// 从 FlussSource 创建 DataStream
DataStreamSource<RowData> stream = env.fromSource(
    flussSource,
    WatermarkStrategy.noWatermarks(),
    "Fluss Log Source"
);
```

#### 使用投影下推

投影下推允许你仅选择所需的字段，通过减少传输的数据量来提升性能。

```java
// 创建带投影下推的 FlussSource
FlussSource<OrderPartial> flussSource = FlussSource.<OrderPartial>builder()
    .setBootstrapServers("localhost:9123")
    .setDatabase("mydb")
    .setTable("orders")
    .setProjectedFields("orderId", "amount")  // 仅选择这些字段
    .setStartingOffsets(OffsetsInitializer.earliest())
    .setDeserializationSchema(new OrderPartialDeserializationSchema())
    .build();

// 从 FlussSource 创建 DataStream
DataStreamSource<OrderPartial> stream = env.fromSource(
    flussSource,
    WatermarkStrategy.noWatermarks(),
    "Fluss Source with Projection"
);
```

在此示例中，`OrderPartial` 是一个仅包含 `orderId` 和 `amount` 字段的类，而 `OrderPartialDeserializationSchema` 是一个知道如何将投影字段转换为 `OrderPartial` 对象的反序列化 Schema。

#### 使用过滤下推

过滤下推利用列统计信息跳过不可能包含匹配行的记录批次。根据表的 `RowType` 构建一个 Fluss 谓词，并将其传递给 `FlussSourceBuilder#setFilter`：

```java
PredicateBuilder predicateBuilder = new PredicateBuilder(orderRowType);
int amountIndex = predicateBuilder.indexOf("amount");
Predicate predicate = predicateBuilder.greaterOrEqual(amountIndex, 100);

FlussSource<Order> flussSource = FlussSource.<Order>builder()
    .setBootstrapServers("localhost:9123")
    .setDatabase("mydb")
    .setTable("orders_log")
    .setFilter(predicate)
    .setDeserializationSchema(new OrderDeserializationSchema())
    .build();

DataStream<Order> orders = env.fromSource(
        flussSource,
        WatermarkStrategy.noWatermarks(),
        "Filtered Fluss Source")
    // 批次级下推可能会产生误报（false positives），因此请保留精确过滤条件。
    .filter(order -> order.getAmount() >= 100);
```

在此示例中，`orderRowType` 是 Fluss 表的 `RowType`。过滤下推仅适用于使用 Arrow 日志格式的日志表，且每个过滤列都必须在表的 `table.statistics.columns` 属性中配置。有关支持的谓词及配置详情，请参阅 [过滤下推（Filter Pushdown）](https://fluss.apache.org/docs/engine-flink/reads/#filter-pushdown)。

## DataStream Sink

### 初始化

Fluss DataStream Sink API 的主要入口点是 `FlussSink` 类。你可以使用 `FlussSinkBuilder` 创建 `FlussSink` 实例，从而逐步配置 Sink 连接器。

```java
FlussSink<RowData> flussSink =
        FlussSink.<RowData>builder()
                .setBootstrapServers("localhost:9123")
                .setDatabase("mydb")
                .setTable("orders")
                .setSerializationSchema(new RowDataSerializationSchema(false, true))
                .build();

stream.sinkTo(flussSink).name("Fluss Sink");
```

### 配置选项

`FlussSinkBuilder` 提供了多个用于配置 Sink 连接器的方法：

#### 必填参数

- **setBootstrapServers(String bootstrapServers):** 设置 Fluss Sink 连接的 bootstrap servers
- **setDatabase(String database):** 设置 Fluss Sink 的数据库名称
- **setTable(String table):** 设置 Fluss Sink 的表名称
- **setSerializationSchema(FlussSerializationSchema<T> schema):** 设置用于将输入记录转换为 Fluss 记录的序列化 Schema

#### 可选参数

- **setShuffleByBucketId(boolean shuffleByBucketId):** 设置是否按分桶 ID 进行 Shuffle（默认：true）
- **setOption(String key, String value):** 设置单个配置选项
- **setOptions(Map<String, String> options):** 一次性设置多个配置选项

**注意：** `FlussSerializationSchema` 需要向下游传递发生的操作类型。示例请参见 [RowDataSerializationSchema](https://github.com/apache/fluss/blob/main/fluss-flink/fluss-flink-common/src/main/java/org/apache/fluss/flink/sink/serializer/RowDataSerializationSchema.java)。

### 示例

#### 写入主键表

写入主键表时，Fluss DataStream 连接器会根据主键自动处理 Upsert 操作。

```java
// 为主键表创建 FlussSink
FlussSink<Order> flussSink = FlussSink.<Order>builder()
                .setBootstrapServers("localhost:9123")
                .setDatabase("mydb")
                .setTable("orders_pk")
                .setSerializationSchema(new OrderSerializationSchema())
                .build();

// 将 Sink 添加到你的 DataStream
dataStream.sinkTo(flussSink);
```

#### 写入日志表

写入日志表时，所有记录都会被追加写入。

```java
// 为日志表创建 FlussSink
FlussSink<Order> flussSink = FlussSink.<Order>builder()
                .setBootstrapServers("localhost:9123")
                .setDatabase("mydb")
                .setTable("orders_log")
                .setSerializationSchema(new OrderSerializationSchema())
                .build();

// 将 Sink 添加到你的 DataStream
dataStream.sinkTo(flussSink);
```

#### 设置自定义配置选项

你可以为 Fluss Sink 设置自定义配置选项。

```java
// 创建带自定义配置选项的 FlussSink
FlussSink<Order> flussSink = FlussSink.<Order>builder()
                .setBootstrapServers("localhost:9123")
                .setDatabase("mydb")
                .setTable("orders")
                .setOption("custom.key", "custom.value")
                .setSerializationSchema(new OrderSerializationSchema())
                .build();

// 或者一次性设置多个选项
Map<String, String> options = new HashMap<>();
options.put("option1", "value1");
options.put("option2", "value2");

FlussSink<Order> flussSink = FlussSink.<Order>builder()
        .setBootstrapServers("localhost:9123")
        .setDatabase("mydb")
        .setTable("orders")
        .setOptions(options)
        .setSerializationSchema(new OrderSerializationSchema())
        .build();
```

### 序列化 Schema（Serialization Schemas）

`FlussSerializationSchema` 接口用于将你的数据对象转换为 Fluss 的内部行格式，以便写入 Fluss 表。Fluss 提供了以下内置实现：

- **RowDataSerializationSchema** - 将 Flink 的 `RowData` 对象转换为 Fluss 行
- **JsonStringSerializationSchema** - 将 JSON 字符串转换为 Fluss 行

使用 Fluss Sink 向 Fluss 表写入数据时需要使用序列化 Schema。配置 Fluss Sink 时，你需要提供一个序列化 Schema，将你的数据对象转换为 Fluss 的内部行格式。序列化 Schema 通过 Sink 构建器的 `setSerializationSchema()` 方法进行设置。

你也可以通过实现 `FlussSerializationSchema` 接口来编写自定义的序列化 Schema：

```java
private static class Order implements Serializable {
  private static final long serialVersionUID = 1L;
  private final long orderId;
  private final long itemId;
  private final int amount;
  private final String address;
  private final RowKind rowKind; // 保存行操作类型

  ...
}

private static class OrderSerializationSchema
            implements FlussSerializationSchema<Order> {
        private static final long serialVersionUID = 1L;

        @Override
        public void open(InitializationContext context) throws Exception {}

        @Override
        public RowWithOp serialize(Order value) throws Exception {
            GenericRow row = new GenericRow(4);
            row.setField(0, value.orderId);
            row.setField(1, value.itemId);
            row.setField(2, value.amount);
            row.setField(3, BinaryString.fromString(value.address));

            RowKind rowKind = value.rowKind;
            switch (rowKind) {
                case INSERT:
                case UPDATE_AFTER:
                    return new RowWithOp(row, OperationType.UPSERT);
                case UPDATE_BEFORE:
                case DELETE:
                    return new RowWithOp(row, OperationType.DELETE);
                default:
                    throw new IllegalArgumentException("Unsupported row kind: " + rowKind);
            }
        }
    }
```

默认情况下，你可以使用 [RowDataSerializationSchema](https://github.com/apache/fluss/blob/main/fluss-flink/fluss-flink-common/src/main/java/org/apache/fluss/flink/sink/serializer/RowDataSerializationSchema.java)。

`RowDataSerializationSchema` 提供了额外的配置选项：

- **isAppendOnly** - Schema 是否以仅追加模式运行（仅支持 INSERT 操作）
- **ignoreDelete** - 是否忽略 `DELETE` 和 `UPDATE_BEFORE` 操作

```java
// 创建用于仅追加操作的序列化 Schema
RowDataSerializationSchema schema = new RowDataSerializationSchema(true, false);

// 创建处理所有操作类型的序列化 Schema
RowDataSerializationSchema schema = new RowDataSerializationSchema(false, false);

// 创建忽略 DELETE 操作的序列化 Schema
RowDataSerializationSchema schema = new RowDataSerializationSchema(false, true);
```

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
- [欢迎](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)

资源

- [演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [发布版本](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称以及羽毛徽标均为 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。提及的所有其他标志可能是其各自所有者的商标或注册商标。
