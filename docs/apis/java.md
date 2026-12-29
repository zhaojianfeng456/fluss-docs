<!-- Source: https://fluss.apache.org/docs/apis/java/ -->

# Fluss Java 客户端

## 概览

Fluss `Admin` API 支持用于管理和检查 Fluss 资源的异步操作。它与 Fluss 集群通信，并提供以下方法：

- 管理数据库（创建、删除、列出）
- 管理表（创建、删除、列出）
- 管理分区（创建、删除、列出）
- 获取元数据（Schema、Snapshot、服务器信息）

Fluss `Table` API 允许你与 Fluss 表交互，进行数据的读取和写入。

## 依赖配置

要使用该客户端，你需要在 `pom.xml` 文件中添加以下依赖。

```xml
<!-- https://mvnrepository.com/artifact/org.apache.fluss/fluss-client -->
<dependency>
    <groupId>org.apache.fluss</groupId>
    <artifactId>fluss-client</artifactId>
    <version>1.0.0</version>
</dependency>
```

## 初始化

`Connection` 是 Fluss Java 客户端的主入口，用于创建 `Admin` 和 `Table` 实例。`Connection` 对象通过 `ConnectionFactory` 类创建，该类接收一个 `Configuration` 对象作为参数。`Configuration` 对象包含连接 Fluss 集群所需的配置参数，例如 bootstrap servers。

`Connection` 对象是线程安全的，可以在多个线程间共享。建议每个应用程序创建一个 `Connection` 实例，并用它来创建多个 `Admin` 和 `Table` 实例。而 `Table` 和 `Admin` 实例不是线程安全的，应为每个需要访问它们的线程单独创建。不建议缓存或池化 `Table` 和 `Admin` 实例。

创建一个新的 `Admin` 实例：

```java
// 创建 Connection 对象以连接 Fluss 集群
Configuration conf = new Configuration(); 
conf.setString("bootstrap.servers", "localhost:9123");
Connection connection = ConnectionFactory.createConnection(conf);

// 从 Connection 获取 Admin 实例
Admin admin = connection.getAdmin();
admin.listDatabases().get().forEach(System.out::println);

// 从 Connection 获取 Table 实例
Table table = connection.getTable(TablePath.of("my_db", "my_table"));
System.out.println(table.getTableInfo());
```

如果使用 SASL 认证，你需要设置以下属性：

```java
// 创建 Connection 对象以连接 Fluss 集群
Configuration conf = new Configuration(); 
conf.setString("bootstrap.servers", "localhost:9123");
conf.setString("client.security.protocol", "sasl");
conf.setString("client.security.sasl.mechanism", "PLAIN");
conf.setString("client.security.sasl.username", "alice");
conf.setString("client.security.sasl.password", "alice-secret");
Connection connection = ConnectionFactory.createConnection(conf);

// 从 Connection 获取 Admin 实例
Admin admin = connection.getAdmin();
admin.listDatabases().get().forEach(System.out::println);

// 从 Connection 获取 Table 实例
Table table = connection.getTable(TablePath.of("my_db", "my_table"));
System.out.println(table.getTableInfo());
```

## 操作方式

`FlussAdmin` 中的所有方法都返回 `CompletableFuture` 对象。你可以通过以下两种方式处理它们：

### 阻塞操作

如需同步行为，请使用 `get()` 方法：

```java
// 阻塞调用
List<String> databases = admin.listDatabases().get();
```

### 异步操作

如需非阻塞行为，请使用 `thenAccept`、`thenApply` 或其他方法：

```java
admin.listDatabases()
    .thenAccept(databases -> {
        System.out.println("Available databases:");
        databases.forEach(System.out::println);
    })
    .exceptionally(ex -> {
        System.err.println("Failed to list databases: " + ex.getMessage());
        return null;
    });
```

## 创建数据库和表

### 创建数据库

```java

// 创建数据库描述符
DatabaseDescriptor descriptor = DatabaseDescriptor.builder()
    .comment("This is a test database")
    .customProperty("owner", "data-team")
    .build();

// 创建数据库（true 表示如果已存在则忽略）
admin.createDatabase("my_db", descriptor, true) // 非阻塞调用
    .thenAccept(unused -> System.out.println("Database created successfully"))
    .exceptionally(ex -> {
        System.err.println("Failed to create database: " + ex.getMessage());
        return null;
    });
```

### 创建表

```java
Schema schema = Schema.newBuilder()
        .column("id", DataTypes.STRING())
        .column("age", DataTypes.INT())
        .column("created_at", DataTypes.TIMESTAMP())
        .column("is_active", DataTypes.BOOLEAN())
        .primaryKey("id")
        .build();

// 在表描述符中使用该 Schema
TableDescriptor tableDescriptor = TableDescriptor.builder()
        .schema(schema)
        .distributedBy(1, "id")  // 按 id 列分桶，共 1 个分桶
//        .partitionedBy("")     // 按分区键分区
        .build();

TablePath tablePath = TablePath.of("my_db", "user_table");
admin.createTable(tablePath, tableDescriptor, false).get(); // 阻塞调用

TableInfo tableInfo = admin.getTableInfo(tablePath).get(); // 阻塞调用
System.out.println(tableInfo);
```

## 表统计信息

Admin API 提供了 `getTableStats` 方法用于获取表的统计信息，例如当前行数。

```java
TablePath tablePath = TablePath.of("my_db", "user_table");
TableStats stats = admin.getTableStats(tablePath).get();
System.out.println("Row count: " + stats.getRowCount());
```

> [!NOTE]
>
> 主键表的 `getTableStats` 要求表使用默认的 changelog 模式（`'table.changelog.image' = 'FULL'`）。配置为 `'table.changelog.image' = 'WAL'` 的表不支持此功能。

## Table API

### 写入器（Writers）

要向 Fluss 表写入数据，首先需要创建一个 `Table` 实例。

```java
TablePath tablePath = TablePath.of("my_db", "user_table");
Table table = connection.getTable(tablePath);
```

Fluss 同时支持主键表和日志表，因此客户端根据表类型提供了不同的功能。你可以使用 `UpsertWriter` 向主键表写入数据，使用 `AppendWriter` 向日志表写入数据。

```java
table.newUpsert().createWriter();
table.newAppend().createWriter();
```

下面我们来看看如何向主键表写入数据。

```java
List<User> users = List.of(
        new User("1", 20, LocalDateTime.now() , true),
        new User("2", 22, LocalDateTime.now() , true),
        new User("3", 23, LocalDateTime.now() , true),
        new User("4", 24, LocalDateTime.now() , true),
        new User("5", 25, LocalDateTime.now() , true)
);
```

**注意：** 目前 Fluss 中的数据是以 `rows` 的形式写入的，因此需要将 POJO 转换为 `GenericRow`。如需更友好的数据写入 API，请参阅下文的 [Java Typed API](#java-typed-api) 章节。

```java
Table table = connection.getTable(tablePath);

List<GenericRow> rows = users.stream().map(user -> {
    GenericRow row = new GenericRow(4);
    row.setField(0, BinaryString.fromString(user.getId()));
    row.setField(1, user.getAge());
    row.setField(2, TimestampNtz.fromLocalDateTime(user.getCreatedAt()));
    row.setField(3, user.isActive());
    return row;
}).collect(Collectors.toList());
        
System.out.println("Upserting rows to the table");
UpsertWriter writer = table.newUpsert().createWriter();

// upsert() 是非阻塞调用，会以批处理和超时机制将数据发送到 Fluss 服务端
rows.forEach(writer::upsert);

// 调用 flush() 阻塞当前线程，直到所有数据写入成功
writer.flush();
```

对于日志表，可以使用 `AppendWriter` API 写入数据。

```java
table.newAppend().createWriter().append(row);
```

### 扫描器（Scanner）

要从 Fluss 表读取数据，首先需要创建一个 Scanner 实例，然后订阅表的分桶并开始轮询（poll）记录。

```java
LogScanner logScanner = table.newScan()
        .createLogScanner();

int numBuckets = table.getTableInfo().getNumBuckets();
System.out.println("Number of buckets: " + numBuckets);
for (int i = 0; i < numBuckets; i++) {     
    System.out.println("Subscribing to bucket " + i);
    logScanner.subscribeFromBeginning(i);
}

long scanned = 0;
Map<Integer, List<String>> rowsMap = new HashMap<>();

while (true) {     
    System.out.println("Polling for records...");
    ScanRecords scanRecords = logScanner.poll(Duration.ofSeconds(1));
    for (TableBucket bucket : scanRecords.buckets()) {
        for (ScanRecord record : scanRecords.records(bucket)) {
            InternalRow row = record.getRow();
            // 处理行数据
            ...
        }
    }
    scanned += scanRecords.count();
}
```

#### 谓词下推（Filter Pushdown）

谓词下推可以减少 `LogScanner` 读取的数据量。Fluss 会根据每个记录批次中存储的列统计信息评估谓词，并跳过不可能包含匹配行的批次。

结合表的 `RowType` 使用 `PredicateBuilder` 构建谓词，并在创建扫描器前将其传递给 `Scan#filter(Predicate)`：

```java
TableInfo tableInfo = table.getTableInfo();
PredicateBuilder predicateBuilder = new PredicateBuilder(tableInfo.getRowType());

int ageIndex = predicateBuilder.indexOf("age");
int activeIndex = predicateBuilder.indexOf("is_active");
Predicate predicate = PredicateBuilder.and(
        predicateBuilder.greaterOrEqual(ageIndex, 18),
        predicateBuilder.equal(activeIndex, true));

LogScanner logScanner = table.newScan()
        .filter(predicate)
        .createLogScanner();
```

该构建器支持比较谓词（`equal`、`notEqual`、`lessThan`、`lessOrEqual`、`greaterThan` 和 `greaterOrEqual`）、空值检查、`in`、`notIn`、`between`、字符串谓词（`startsWith`、`endsWith` 和 `contains`）以及 `and`/`or` 组合。

> [!NOTE]
>
> - 谓词下推仅支持使用 Arrow 日志格式的日志表（`'table.log.format' = 'arrow'`）。
> - 每个被过滤的列都必须在表的 `table.statistics.columns` 属性中配置。只有在启用统计信息之后写入的记录才能受益于此优化。
> - 过滤是在记录批次粒度上执行的，可能会产生误报（false positives）。它不会剔除单个不匹配的行，因此当需要精确过滤时，应用程序仍必须对返回的每一行评估谓词（例如使用 `predicate.test(row)`）。
> - `BatchScanner`（包括快照扫描）不支持谓词下推。

### 批量扫描 — 全量主键表

对于主键表，`BatchScanner` 会一次性读取表中的所有有效行并停止。每个分桶均由其 TabletServer 上的时间点 RocksDB 快照提供服务：来自指定分桶的行反映的是该分桶扫描打开时刻的 KV 状态，打开之后写入该分桶的数据对正在运行的扫描不可见。

> [!CAUTION]
>
> 对于多分桶表和分区表，`createBatchScanner()` 会在首次轮询每个分桶时独立打开该分桶的快照。所有分桶之间**不存在单一的全局表级时间点视图**——并发写入可能会落入尚未打开扫描器的分桶中。如果你需要严格的表级快照，请使用命名快照路径：结合 `Admin#getLatestKvSnapshots(...)` 返回的快照 ID，调用 `createBatchScanner(TableBucket, long snapshotId)`。

这是周期性全量状态读取的基础构建模块，适用于以下场景：

- **仪表盘 / 物化视图** — 按计划重新读取主键表的全部当前状态以刷新派生视图。
- **缓存或搜索索引预热** — 在启动时将主键表的每一行加载到外部系统中，并提供单分桶一致性快照保障。
- **批量导出到 OLAP / 数据湖** — 定期对表进行全量快照以供下游分析，与通过 `LogScanner` 读取流式 Changelog 形成互补。

无参数的 `createBatchScanner()` 会扫描整张表；对于分区表，它会自动展开到所有分区 × 分桶。使用 `createBatchScanner(TableBucket)` 可扫描单个分桶，适用于在并行引擎中将扫描工作分发给各个工作节点。

```java
try (BatchScanner scanner = table.newScan().createBatchScanner()) {
    while (true) {
        CloseableIterator<InternalRow> batch = scanner.pollBatch(Duration.ofSeconds(5));
        if (batch == null) {
            break; // 扫描结束
        }
        try {
            while (batch.hasNext()) {
                InternalRow row = batch.next();
                // 处理行数据
            }
        } finally {
            batch.close();
        }
    }
}
```

你还可以通过 `project(...)` 限制返回的列：

```java
try (BatchScanner scanner = table.newScan()
        .project(new int[] {0, 2})        // 或 .project(Arrays.asList("id", "status"))
        .createBatchScanner()) {
    // ...
}
```

单次 RPC 的负载大小由 `client.scanner.kv.fetch.max-bytes`（默认 `4mb`）控制；服务端会通过 `kv.scanner.max-batch-size` 进一步限制上限。请注意，`BatchScanner` 不是线程安全的，切勿跨线程共享实例。

### 查询（Lookup）

你也可以使用 Fluss API 对表执行查询（lookup），适用于根据主键或前缀键检索特定记录。

```java
// 按主键查询
LookupResult lookup = table.newLookup()
                .createLookuper()
                .lookup(rowKey)
                .get();
// 按前缀键查询
LookupResult prefixLookup = table.newLookup()
        .lookupBy(prefixKeys)
        .createLookuper()
        .lookup(rowKey)
        .get();
```

### 多表扫描器与写入器

通过 `connection.getMultiTable()` 获取的 `MultiTable` 允许单个扫描器或写入器跨多张表工作，而无需为每张表创建单独的 `Table` 实例。与 `Table` 类似，`MultiTable` 实例非常轻量，但不是线程安全的。

`MultiTableLogScanner` 按表路径订阅分桶，每次轮询都会返回来自所有已订阅表的记录。每条 `MultiTableRecord` 都携带表路径、写入时使用的 Schema 及 Schema ID、变更类型以及底层的 `ScanRecord`。多表扫描器不支持列裁剪（projection）和谓词下推，每条记录均包含完整行。

```java
MultiTable multiTable = connection.getMultiTable();
TablePath ordersPath = TablePath.of("my_db", "orders");
TablePath eventsPath = TablePath.of("my_db", "events");

try (MultiTableLogScanner scanner = multiTable.newMultiTableScan().createLogScanner()) {
    // 非分区表：(tablePath, bucket)
    scanner.subscribeFromBeginning(ordersPath, 0);
    // 分区表：(tablePath, partitionId, bucket)；对表使用错误的重载方法会抛出异常
    for (PartitionInfo partition : admin.listPartitionInfos(eventsPath).get()) {
        scanner.subscribeFromBeginning(eventsPath, partition.getPartitionId(), 0);
    }

    while (true) {
        MultiTableRecords records = scanner.poll(Duration.ofSeconds(1));
        for (MultiTableRecord record : records) {
            TablePath tablePath = record.getTablePath();
            Schema schema = record.getSchema();
            InternalRow row = record.getRow();
            // 处理行数据
            ...
        }
        // 可按表和分桶获取已消费的偏移量
        for (TablePath tablePath : records.tablePaths()) {
            for (TableBucket bucket : records.buckets(tablePath)) {
                Long nextOffset = records.consumedUpToOffset(tablePath, bucket);
                ...
            }
        }
    }
}
```

如果已订阅的表被删除并重新创建，在取消订阅其过期分桶之前，对该表的后续订阅将会失败。

`MultiTableWriter` 将每条记录路由到 `MultiTableWriteRecord` 中指定的表。日志表接受 `forAppend`，主键表接受 `forUpsert` 和 `forDelete`，且每条记录必须携带该行编码所依据的 Schema ID。每个写入器都拥有自己的缓冲区和发送线程，因此应为每条流水线创建一个实例并始终关闭它；`close()` 会刷出待处理的记录。被拒绝的记录（未知表、表类型不支持的操作、行与 Schema 不匹配）仅通过返回的 Future 报告，绝不会由 `write()` 或 `flush()` 直接抛出。

```java
int ordersSchemaId = admin.getTableInfo(ordersPath).get().getSchemaId();
int usersSchemaId = admin.getTableInfo(usersPath).get().getSchemaId();

try (MultiTableWriter writer = multiTable.newMultiTableWrite().createWriter()) {
    // write() 会缓冲记录并立即返回；首次写入某张表时会阻塞进行元数据查找。
    // 当服务端确认记录后 Future 完成，若记录被拒绝则 Future 失败。
    CompletableFuture<WriteResult> f1 =
            writer.write(MultiTableWriteRecord.forAppend(ordersPath, orderRow, ordersSchemaId));
    CompletableFuture<WriteResult> f2 =
            writer.write(MultiTableWriteRecord.forUpsert(usersPath, userRow, usersSchemaId));
    CompletableFuture<WriteResult> f3 =
            writer.write(MultiTableWriteRecord.forDelete(usersPath, userRow, usersSchemaId));

    // 阻塞直到所有缓冲的记录都得到确认
    writer.flush();
    // 暴露任何被拒绝或失败的记录
    CompletableFuture.allOf(f1, f2, f3).get();
}
```

一个常见模式是在日志表之间转发记录，复用扫描得到的行和 Schema ID。Schema ID 是相对于目标表解析的，因此仅当目标表与源表共享相同的 Schema 历史（同一张表，或使用完全相同 DDL 创建的镜像表）时，复用 `record.getSchemaId()` 才有效；否则应传入布局与该行匹配的目标表 Schema ID。当源表为主键表时，需将 `record.getChangeType()` 映射为 `forUpsert` 或 `forDelete`，并跳过 `UPDATE_BEFORE` 记录。

```java
for (MultiTableRecord record : scanner.poll(Duration.ofSeconds(1))) {
    writer.write(MultiTableWriteRecord.forAppend(targetPath, record.getRow(), record.getSchemaId()))
            .whenComplete((result, error) -> { if (error != null) { /* 处理被拒绝的记录 */ } });
}
```

## Java Typed API

Fluss 提供了 Typed API，允许你直接使用 Java POJO（Plain Old Java Objects）而非 `InternalRow` 对象。这通过自动将 Java 类映射到 Fluss 表 Schema 简化了开发工作。

> [!NOTE]
>
> Typed API 提供了更友好的开发体验，但由于在 POJO 与内部行格式之间转换存在开销，会带来一定的性能损耗。对于高性能场景，建议考虑使用更底层的 `InternalRow` API。

### 定义 POJO

要使用 Typed API，请定义一个字段名和类型与 Fluss 表 Schema 匹配的 Java 类。你可以使用 `@ColumnName` 来正确映射列名。

```java
public class User {
    public Integer id;
    @ColumnName("first_name")
    public String firstName;
    @ColumnName("last_name")
    public String lastName;

    public User() {}

    public User(Integer id, String firstName, String lastName) {
        this.id = id;
        this.firstName = firstName;
        this.lastName = lastName;
    }
    
    // Getters, setters, equals, hashCode, toString...
}
```

支持的类型映射如下：

| Fluss 类型 | Java 类型 |
| --- | --- |
| INT | Integer |
| BIGINT | Long |
| STRING | String |
| BOOLEAN | Boolean |
| FLOAT | Float |
| DOUBLE | Double |
| DECIMAL | BigDecimal |
| DATE | LocalDate |
| TIME | LocalTime |
| TIMESTAMP | LocalDateTime |
| TIMESTAMP_LTZ | Instant |
| BINARY / BYTES | byte[] |
| ARRAY | T[] / Collection |
| MAP | Map |
| ROW | 嵌套 POJO |

#### 嵌套 POJO（ROW 类型）

Fluss `ROW` 类型映射为嵌套 POJO。例如，如果表包含类型为 `ROW<city STRING, zipCode INT>` 的列，你可以定义如下对应的 POJO：

```java
public class Address {
    public String city;
    public Integer zipCode;

    public Address() {}
}

public class User {
    public Integer id;
    public String name;
    public Address address;  // 映射到 ROW<city STRING, zipCode INT>

    public User() {}
}
```

嵌套 POJO 支持任意深度，也可以用作 `ARRAY` 的元素类型和 `MAP` 的值类型：

```java
public class Order {
    public Integer orderId;
    public Address[] shippingAddresses;      // ARRAY<ROW<...>>
    public Map<String, Address> addressMap;  // MAP<STRING, ROW<...>>

    public Order() {}
}
```

### 写入数据

#### Append Writer

对于仅追加表（日志表），请使用 `TypedAppendWriter`。

```java
TablePath path = TablePath.of("my_db", "users_log");
try (Table table = conn.getTable(path)) {
    TypedAppendWriter<User> writer = table.newAppend().createTypedWriter(User.class);
    
    writer.append(new User(1, "Alice", 30));
    writer.append(new User(2, "Bob", 25));
    
    writer.flush();
}
```

#### Upsert Writer

对于主键表，请使用 `TypedUpsertWriter`。

```java
TablePath path = TablePath.of("my_db", "users_pk");
try (Table table = conn.getTable(path)) {
    TypedUpsertWriter<User> writer = table.newUpsert().createTypedWriter(User.class);
    
    // 插入或更新
    writer.upsert(new User(1, "Alice", 31));
    
    // 删除
    writer.delete(new User(1, null, null)); // 删除时仅需提供主键字段
    
    writer.flush();
}
```

#### 部分更新（Partial Updates）

你可以通过指定要更新的列来执行部分更新。

```java
// 仅更新 id 为 1 的用户的 'name' 和 'age'
Upsert upsert = table.newUpsert().partialUpdate("name", "age");
TypedUpsertWriter<User> writer = upsert.createTypedWriter(User.class);

User partialUser = new User();
partialUser.id = 1;
partialUser.name = "Alice Updated";
partialUser.age = 32;

writer.upsert(partialUser);
writer.flush();
```

### 读取数据

使用 `TypedLogScanner` 将数据读取为 POJO。

```java
Scan scan = table.newScan();
TypedLogScanner<User> scanner = scan.createTypedLogScanner(User.class);

try (CloseableIterator<TypedScanRecord<User>> iterator = scanner.subscribeFromBeginning()) {
    while (iterator.hasNext()) {
        TypedScanRecord<User> record = iterator.next();
        ChangeType changeType = record.getChangeType();
        User user = record.getValue();
        
        System.out.println(changeType + ": " + user);
    }
}
```

#### 列裁剪（Projections）

你也可以在 Typed API 中使用列裁剪。不在裁剪列表中的 POJO 字段将为 `null`。

```java
// 仅读取 'id' 和 'name'
TypedLogScanner<User> scanner = table.newScan()
    .project("id", "name")
    .createTypedLogScanner(User.class);
```

### 查询（Lookups）

对于主键表，你可以使用表示主键的 POJO 执行查询。

```java
// 定义表示主键的 POJO
public class UserId {
    public Integer id;
    
    public UserId(Integer id) { this.id = id; }
}

// 创建 TypedLookuper
TypedLookuper<UserId> lookuper = table.newLookup().createTypedLookuper(UserId.class);

// 执行查询
CompletableFuture<LookupResult> resultFuture = lookuper.lookup(new UserId(1));
LookupResult result = resultFuture.get();

if (result != null) {
    // 如有需要，可将结果行转换回 User POJO
    // 注意：如需完整的 User 对象，可能需要使用 RowToPojoConverter，
    // 或者直接从 InternalRow 中访问字段。
}
```

### 性能考量

虽然 Typed API 提供了便利性和类型安全性，但它在 POJO 与 Fluss 内部二进制行格式（`InternalRow`）之间引入了额外的转换层。该转换过程（序列化与反序列化）会带来一定的 CPU 开销。

基准测试表明，在读写操作中，使用 Typed API 的速度大约比直接使用 `InternalRow` API 慢 **2 倍**。

**建议：**

- 当追求易用性、快速开发，且类型安全优先于极致性能时，使用 **Typed API**。
- 对于高吞吐、延迟敏感且性能至关重要的应用程序，使用 **InternalRow API**。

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
- [问题反馈](https://github.com/apache/fluss/issues)
- [发布版本](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称以及羽毛标志均为 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。提及的所有其他商标均为其各自所有者的商标或注册商标。
