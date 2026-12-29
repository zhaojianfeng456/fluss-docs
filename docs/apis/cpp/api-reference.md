<!-- Source: https://fluss.apache.org/docs/apis/cpp/api-reference/ -->

# API 参考

Fluss C++ 客户端的完整 API 参考文档。

## `Result`

| 字段 / 方法 | 类型 | 说明 |
| --- | --- | --- |
| `error_code` | `int32_t` | 0 表示成功，非 0 表示错误 |
| `error_message` | `std::string` | 人类可读的错误描述 |
| `Ok()` | `bool` | 如果操作成功（`error_code == 0`）则返回 `true` |

## `Configuration`

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `bootstrap_servers` | `std::string` | `"127.0.0.1:9123"` | CoordinatorServer 地址 |
| `writer_request_max_size` | `int32_t` | `10485760` (10 MB) | 最大请求大小（字节） |
| `writer_acks` | `std::string` | `"all"` | 写入确认设置（`"all"`、`"0"`、`"1"` 或 `"-1"`） |
| `writer_retries` | `int32_t` | `INT32_MAX` | 失败时的重试次数 |
| `writer_batch_size` | `int32_t` | `2097152` (2 MB) | 写入批次大小（字节）。启用动态批次大小时作为上限；禁用时作为固定批次大小 |
| `writer_dynamic_batch_size_enabled` | `bool` | `true` | 启用表级动态批次大小调整：填充率超过 80% 时目标增大 10%，低于 50% 时缩小 5% |
| `writer_dynamic_batch_size_min` | `int32_t` | `262144` (256 KB) | 动态批次大小估算器的下限（禁用时忽略） |
| `writer_batch_timeout_ms` | `int64_t` | `100` | 发送前等待写入批次填满的最长时间（毫秒） |
| `writer_bucket_no_key_assigner` | `std::string` | `"sticky"` | 无分桶键表的分桶分配策略：`"sticky"` 或 `"round_robin"` |
| `scanner_remote_log_prefetch_num` | `size_t` | `4` | 预取的远程日志分段（segment）数量 |
| `remote_file_download_thread_num` | `size_t` | `3` | 远程日志下载线程数 |
| `scanner_remote_log_read_concurrency` | `size_t` | `4` | 单个远程日志文件内的流式读取并发度 |
| `scanner_log_max_poll_records` | `size_t` | `500` | 单次 `Poll()` 返回的最大记录数 |
| `scanner_log_fetch_max_bytes` | `int32_t` | `16777216` (16 MB) | `LogScanner` 每次拉取响应的最大字节数 |
| `scanner_log_fetch_min_bytes` | `int32_t` | `1` | 服务端返回拉取响应前必须累积的最小字节数 |
| `scanner_log_fetch_wait_max_time_ms` | `int32_t` | `500` | 服务端为满足最小字节数可等待的最长时间（毫秒） |
| `scanner_log_fetch_max_bytes_for_bucket` | `int32_t` | `1048576` (1 MB) | `LogScanner` 每次拉取响应中单个分桶的最大字节数 |
| `connect_timeout_ms` | `uint64_t` | `120000` | TCP 连接超时时间（毫秒） |
| `security_protocol` | `std::string` | `"PLAINTEXT"` | `"PLAINTEXT"`（默认）或 `"sasl"`（用于 SASL 认证） |
| `security_sasl_mechanism` | `std::string` | `"PLAIN"` | SASL 认证机制（仅支持 `"PLAIN"`） |
| `security_sasl_username` | `std::string` | （空） | SASL 用户名（当协议为 `"sasl"` 时必填） |
| `security_sasl_password` | `std::string` | （空） | SASL 密码（当协议为 `"sasl"` 时必填） |

## `Connection`

| 方法 | 说明 |
| --- | --- |
| `static Create(const Configuration& config, Connection& out) -> Result` | 创建到 Fluss 集群的连接 |
| `GetAdmin(Admin& out) -> Result` | 获取管理（Admin）接口 |
| `GetTable(const TablePath& table_path, Table& out) -> Result` | 获取用于读写操作的表对象 |
| `Available() -> bool` | 检查连接是否有效且已初始化 |

## `Admin`

### 数据库操作

| 方法 | 说明 |
| --- | --- |
| `CreateDatabase(const std::string& database_name, const DatabaseDescriptor& descriptor, bool ignore_if_exists) -> Result` | 创建数据库 |
| `DropDatabase(const std::string& name, bool ignore_if_not_exists, bool cascade) -> Result` | 删除数据库 |
| `ListDatabases(std::vector<std::string>& out) -> Result` | 列出所有数据库 |
| `DatabaseExists(const std::string& name, bool& out) -> Result` | 检查数据库是否存在 |
| `GetDatabaseInfo(const std::string& name, DatabaseInfo& out) -> Result` | 获取数据库元数据 |

### 表操作

| 方法 | 说明 |
| --- | --- |
| `CreateTable(const TablePath& path, const TableDescriptor& descriptor, bool ignore_if_exists) -> Result` | 创建表 |
| `DropTable(const TablePath& path, bool ignore_if_not_exists) -> Result` | 删除表 |
| `GetTableInfo(const TablePath& path, TableInfo& out) -> Result` | 获取表元数据 |
| `ListTables(const std::string& database_name, std::vector<std::string>& out) -> Result` | 列出数据库中的所有表 |
| `TableExists(const TablePath& path, bool& out) -> Result` | 检查表是否存在 |

### 分区操作

| 方法 | 说明 |
| --- | --- |
| `CreatePartition(const TablePath& path, const std::unordered_map<std::string, std::string>& partition_spec, bool ignore_if_exists) -> Result` | 创建分区 |
| `DropPartition(const TablePath& path, const std::unordered_map<std::string, std::string>& partition_spec, bool ignore_if_not_exists) -> Result` | 删除分区 |
| `ListPartitionInfos(const TablePath& path, std::vector<PartitionInfo>& out) -> Result` | 列出分区元数据 |

### Offset 操作

| 方法 | 说明 |
| --- | --- |
| `ListOffsets(const TablePath& path, const std::vector<int32_t>& bucket_ids, const OffsetSpec& query, std::unordered_map<int32_t, int64_t>& out) -> Result` | 获取指定分桶的 Offset |
| `ListPartitionOffsets(const TablePath& path, const std::string& partition_name, const std::vector<int32_t>& bucket_ids, const OffsetSpec& query, std::unordered_map<int32_t, int64_t>& out) -> Result` | 获取指定分区分桶的 Offset |

### 数据湖操作

| 方法 | 说明 |
| --- | --- |
| `GetLatestLakeSnapshot(const TablePath& path, LakeSnapshot& out) -> Result` | 获取最新的数据湖快照 |

### 集群操作

| 方法 | 说明 |
| --- | --- |
| `GetServerNodes(std::vector<ServerNode>& out) -> Result` | 获取所有存活的服务端节点（CoordinatorServer 与 TabletServer） |

## `ServerNode`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `int32_t` | 服务端节点 ID |
| `host` | `std::string` | 服务端主机名 |
| `port` | `uint32_t` | 端口号 |
| `server_type` | `std::string` | 服务端类型（`"CoordinatorServer"`、`"TabletServer"` 或 `"Unknown"`） |
| `uid` | `std::string` | 唯一标识符（例如 `"cs-0"`、`"ts-1"`） |

当客户端尚未确定端点类型时（例如引导端点 bootstrap endpoints），`server_type` 为 `"Unknown"`。

## `Table`

| 方法 | 说明 |
| --- | --- |
| `NewRow() -> GenericRow` | 为该表创建一个感知 Schema 的行对象 |
| `NewAppend() -> TableAppend` | 为日志表创建追加（append）构建器 |
| `NewUpsert() -> TableUpsert` | 为主键表创建 upsert 构建器 |
| `NewLookup() -> TableLookup` | 为主键表创建点查（lookup）构建器 |
| `NewPrefixLookup(std::vector<std::string> cols, PrefixLookuper& out) -> Result` | 创建前缀（分桶键）查询器 |
| `NewScan() -> TableScan` | 创建扫描构建器 |
| `GetTableInfo() -> TableInfo` | 获取表元数据 |
| `GetArrowSchema(std::shared_ptr<arrow::Schema>& out) -> Result` | 获取 `AppendArrowBatch` 所期望的 Arrow Schema |
| `GetTablePath() -> TablePath` | 获取表路径 |
| `HasPrimaryKey() -> bool` | 检查表是否包含主键 |

## `TableAppend`

| 方法 | 说明 |
| --- | --- |
| `CreateWriter(AppendWriter& out) -> Result` | 创建追加写入器（AppendWriter） |

## `TableUpsert`

| 方法 | 说明 |
| --- | --- |
| `PartialUpdateByIndex(std::vector<size_t> column_indices) -> TableUpsert&` | 按列索引配置部分列更新 |
| `PartialUpdateByName(std::vector<std::string> column_names) -> TableUpsert&` | 按列名配置部分列更新 |
| `CreateWriter(UpsertWriter& out) -> Result` | 创建 upsert 写入器（UpsertWriter） |

## `TableLookup`

| 方法 | 说明 |
| --- | --- |
| `CreateLookuper(Lookuper& out) -> Result` | 创建用于点查的查询器（Lookuper） |

## `TableScan`

| 方法 | 说明 |
| --- | --- |
| `ProjectByIndex(std::vector<size_t> column_indices) -> TableScan&` | 按列索引裁剪列 |
| `ProjectByName(std::vector<std::string> column_names) -> TableScan&` | 按列名裁剪列 |
| `Limit(int32_t row_number) -> TableScan&` | 设置正数行数上限（启用 `CreateBucketBatchScanner`；日志扫描器不支持） |
| `CreateLogScanner(LogScanner& out) -> Result` | 创建基于记录的日志扫描器；在主键表上订阅其 CDC Changelog（每条记录带 `change_type`） |
| `CreateRecordBatchLogScanner(LogScanner& out) -> Result` | 创建基于 Arrow RecordBatch 的日志扫描器（仅限日志表——不包含逐条记录的变更类型） |
| `CreateBucketBatchScanner(const TableBucket& bucket, BatchScanner& out) -> Result` | 对单个分桶执行有界扫描（需要配合 `Limit`） |

## `AppendWriter`

| 方法 | 说明 |
| --- | --- |
| `Append(const GenericRow& row) -> Result` | 追加一行（即发即忘模式） |
| `Append(const GenericRow& row, WriteResult& out) -> Result` | 追加一行并获取写入确认句柄 |
| `Flush() -> Result` | 刷新所有待发送的写入 |

## `UpsertWriter`

| 方法 | 说明 |
| --- | --- |
| `Upsert(const GenericRow& row) -> Result` | Upsert 一行（即发即忘模式） |
| `Upsert(const GenericRow& row, WriteResult& out) -> Result` | Upsert 一行并获取写入确认句柄 |
| `Delete(const GenericRow& row) -> Result` | 按主键删除一行（即发即忘模式） |
| `Delete(const GenericRow& row, WriteResult& out) -> Result` | 按主键删除一行并获取写入确认句柄 |
| `Flush() -> Result` | 刷新所有待处理操作 |

## `WriteResult`

| 方法 | 说明 |
| --- | --- |
| `Wait() -> Result` | 等待服务端确认写入 |

## `Lookuper`

| 方法 | 说明 |
| --- | --- |
| `Lookup(const GenericRow& pk_row, LookupResult& out) -> Result` | 按主键查询一行 |

## `PrefixLookuper`

执行前缀（分桶键）查询，返回主键以给定前缀开头的所有行。通过 `Table::NewPrefixLookup()` 获取。参见[前缀查询示例](https://fluss.apache.org/docs/apis/cpp/example/prefix-lookup/)。

| 方法 | 说明 |
| --- | --- |
| `PrefixLookup(const GenericRow& prefix_row, PrefixLookupResult& out) -> Result` | 查询匹配前缀列的所有行 |

## `LogScanner`

| 方法 | 说明 |
| --- | --- |
| `Subscribe(int32_t bucket_id, int64_t offset) -> Result` | 从指定 Offset 订阅单个分桶 |
| `Subscribe(const std::vector<BucketSubscription>& bucket_offsets) -> Result` | 订阅多个分桶 |
| `SubscribePartitionBuckets(int64_t partition_id, int32_t bucket_id, int64_t start_offset) -> Result` | 订阅单个分区分桶 |
| `SubscribePartitionBuckets(const std::vector<PartitionBucketSubscription>& subscriptions) -> Result` | 订阅多个分区分桶 |
| `Unsubscribe(int32_t bucket_id) -> Result` | 取消订阅非分区表的分桶 |
| `UnsubscribePartition(int64_t partition_id, int32_t bucket_id) -> Result` | 取消订阅分区分桶 |
| `Poll(int64_t timeout_ms, ScanRecords& out) -> Result` | 轮询单条记录 |
| `PollRecordBatch(int64_t timeout_ms, ArrowRecordBatches& out) -> Result` | 轮询 Arrow RecordBatch |

## `BatchScanner`

对单个分桶的一次性有界扫描器。通过 `TableScan::CreateBucketBatchScanner()` 获取。扫描在首次调用下方方法时执行，返回单次批次后即耗尽。

| 方法 | 说明 |
| --- | --- |
| `NextBatch(ArrowRecordBatches& out) -> Result` | 执行扫描；返回一次批次，之后返回空 |
| `CollectAllBatches(ArrowRecordBatches& out) -> Result` | 将扫描器的所有批次一次性收集完毕 |

## `GenericRow`

`GenericRow` 是**只写**的行对象，用于 append、upsert、delete 以及构造查询键。如需从扫描或查询结果中读取字段值，请参见 [`RowView`](#rowview) 和 [`LookupResult`](#lookupresult)。

### 基于索引的 Setter

| 方法 | 说明 |
| --- | --- |
| `SetNull(size_t idx)` | 将字段设为 null |
| `SetBool(size_t idx, bool value)` | 设置布尔值 |
| `SetInt32(size_t idx, int32_t value)` | 设置 32 位整数 |
| `SetInt64(size_t idx, int64_t value)` | 设置 64 位整数 |
| `SetFloat32(size_t idx, float value)` | 设置 32 位浮点数 |
| `SetFloat64(size_t idx, double value)` | 设置 64 位浮点数 |
| `SetString(size_t idx, const std::string& value)` | 设置字符串值 |
| `SetBytes(size_t idx, const std::vector<uint8_t>& value)` | 设置二进制数据 |
| `SetDate(size_t idx, const Date& value)` | 设置日期值 |
| `SetTime(size_t idx, const Time& value)` | 设置时间值 |
| `SetTimestampNtz(size_t idx, const Timestamp& value)` | 设置不带时区的时间戳 |
| `SetTimestampLtz(size_t idx, const Timestamp& value)` | 设置带时区的时间戳 |
| `SetDecimal(size_t idx, const std::string& value)` | 从字符串设置十进制数 |
| `SetArray(size_t idx, ArrayWriter&& writer)` | 设置数组值（消耗该 writer） |
| `SetMap(size_t idx, MapWriter&& writer)` | 设置映射值（消耗该 writer） |
| `SetRow(size_t idx, GenericRow&& nested)` | 从嵌套行设置 ROW 值（消耗该行） |

### 基于列名的 Setter

使用 `table.NewRow()` 时，`Set()` 方法会根据 Schema 自动路由到正确的类型：

| 方法 | 说明 |
| --- | --- |
| `Set(const std::string& name, std::nullptr_t)` | 按列名将字段设为 null |
| `Set(const std::string& name, bool value)` | 按列名设置布尔值 |
| `Set(const std::string& name, int32_t value)` | 按列名设置整数 |
| `Set(const std::string& name, int64_t value)` | 按列名设置长整数 |
| `Set(const std::string& name, float value)` | 按列名设置单精度浮点数 |
| `Set(const std::string& name, double value)` | 按列名设置双精度浮点数 |
| `Set(const std::string& name, const std::string& value)` | 按列名设置字符串/十进制数 |
| `Set(const std::string& name, const Date& value)` | 按列名设置日期 |
| `Set(const std::string& name, const Time& value)` | 按列名设置时间 |
| `Set(const std::string& name, const Timestamp& value)` | 按列名设置时间戳 |
| `Set(const std::string& name, ArrayWriter&& writer)` | 按列名设置数组值 |
| `Set(const std::string& name, MapWriter&& writer)` | 按列名设置映射值 |
| `Set(const std::string& name, GenericRow&& nested)` | 按列名设置 ROW 值 |

## `RowView`

扫描结果的只读行视图。提供对字符串和字节数据的零拷贝访问。`RowView` 通过引用计数共享底层扫描数据的所有权，因此其生命周期可以安全地超过产生它的 `ScanRecords`。

> [!NOTE]
>
> `GetString()` 返回借用自底层数据的 `std::string_view`。只要引用同一轮询结果的任意 `RowView`（或 `ScanRecord`）仍存活，该 `string_view` 就有效。如果需要在所有引用销毁后继续使用该值，请复制到 `std::string`。

### 基于索引的 Getter

| 方法 | 说明 |
| --- | --- |
| `FieldCount() -> size_t` | 获取字段数量 |
| `GetType(size_t idx) -> TypeId` | 获取指定索引处的类型 |
| `IsNull(size_t idx) -> bool` | 检查字段是否为 null |
| `GetBool(size_t idx) -> bool` | 获取指定索引处的布尔值 |
| `GetInt32(size_t idx) -> int32_t` | 获取指定索引处的 32 位整数 |
| `GetInt64(size_t idx) -> int64_t` | 获取指定索引处的 64 位整数 |
| `GetFloat32(size_t idx) -> float` | 获取指定索引处的 32 位浮点数 |
| `GetFloat64(size_t idx) -> double` | 获取指定索引处的 64 位浮点数 |
| `GetString(size_t idx) -> std::string_view` | 获取指定索引处的字符串（零拷贝） |
| `GetBytes(size_t idx) -> std::pair<const uint8_t*, size_t>` | 获取指定索引处的二进制数据（零拷贝） |
| `GetDate(size_t idx) -> Date` | 获取指定索引处的日期 |
| `GetTime(size_t idx) -> Time` | 获取指定索引处的时间 |
| `GetTimestamp(size_t idx) -> Timestamp` | 获取指定索引处的时间戳 |
| `IsDecimal(size_t idx) -> bool` | 检查字段是否为十进制类型 |
| `GetDecimalString(size_t idx) -> std::string` | 以字符串形式获取指定索引处的十进制数 |

### 复杂类型 Getter（ARRAY / MAP / ROW）

| 方法 | 说明 |
| --- | --- |
| `GetValue(size_t idx) -> Value` | 获取复杂列的递归 [`Value`](#value) 句柄 |
| `GetValue(const std::string& name) -> Value` | 同上，按列名获取 |

使用 `At` / `KeyAt` / `ValueAt` / `Field` 遍历返回的 [`Value`](#value)，并使用其 `Get*()` 方法读取叶子值。

### 基于列名的 Getter

| 方法 | 说明 |
| --- | --- |
| `IsNull(const std::string& name) -> bool` | 按列名检查字段是否为 null |
| `GetBool(const std::string& name) -> bool` | 按列名获取布尔值 |
| `GetInt32(const std::string& name) -> int32_t` | 按列名获取 32 位整数 |
| `GetInt64(const std::string& name) -> int64_t` | 按列名获取 64 位整数 |
| `GetFloat32(const std::string& name) -> float` | 按列名获取 32 位浮点数 |
| `GetFloat64(const std::string& name) -> double` | 按列名获取 64 位浮点数 |
| `GetString(const std::string& name) -> std::string_view` | 按列名获取字符串 |
| `GetBytes(const std::string& name) -> std::pair<const uint8_t*, size_t>` | 按列名获取二进制数据 |
| `GetDate(const std::string& name) -> Date` | 按列名获取日期 |
| `GetTime(const std::string& name) -> Time` | 按列名获取时间 |
| `GetTimestamp(const std::string& name) -> Timestamp` | 按列名获取时间戳 |
| `GetDecimalString(const std::string& name) -> std::string` | 按列名以字符串形式获取十进制数 |

## `ScanRecord`

`ScanRecord` 是值类型，可以自由复制、存储并在多次 `Poll()` 调用之间累积。它通过引用计数共享底层扫描数据的所有权。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `offset` | `int64_t` | 记录在日志中的 Offset |
| `timestamp` | `int64_t` | 记录时间戳 |
| `change_type` | `ChangeType` | 变更类型（AppendOnly、Insert、UpdateBefore、UpdateAfter、Delete） |
| `row` | `RowView` | 行数据（值类型，通过引用计数共享所有权） |

## `ScanRecords`

### 扁平访问（Flat Access）

| 方法 | 说明 |
| --- | --- |
| `Count() -> size_t` | 所有分桶中的记录总数 |
| `IsEmpty() -> bool` | 检查是否为空 |
| `begin() / end()` | 迭代器支持，用于范围 for 循环 |

对所有记录进行扁平遍历（不区分分桶）：

```cpp
for (const auto& rec : records) {
    std::cout << "offset=" << rec.offset << std::endl;
}
```

### 按分桶访问（Per-Bucket Access）

| 方法 | 说明 |
| --- | --- |
| `BucketCount() -> size_t` | 不同分桶的数量 |
| `Buckets() -> std::vector<TableBucket>` | 不同分桶的列表 |
| `Records(const TableBucket& bucket) -> BucketRecords` | 获取特定分桶的记录（若分桶不存在则为空） |
| `BucketAt(size_t idx) -> BucketRecords` | 按分桶索引获取记录（从 0 开始，O(1)） |

## `BucketRecords`

属于单个分桶的一组扫描记录。通过 `ScanRecords::Records()` 或 `ScanRecords::BucketAt()` 获取。`BucketRecords` 是值类型——它通过引用计数共享底层扫描数据的所有权，因此其生命周期可以安全地超过产生它的 `ScanRecords`。

| 方法 | 说明 |
| --- | --- |
| `Size() -> size_t` | 该分桶中的记录数 |
| `Empty() -> bool` | 检查是否为空 |
| `Bucket() -> const TableBucket&` | 获取分桶信息 |
| `operator[](size_t idx) -> ScanRecord` | 按索引访问该分桶内的记录 |
| `begin() / end()` | 迭代器支持，用于范围 for 循环 |

## `TableBucket`

| 字段 / 方法 | 说明 |
| --- | --- |
| `table_id -> int64_t` | 表 ID |
| `bucket_id -> int32_t` | 分桶 ID |
| `partition_id -> std::optional<int64_t>` | 分区 ID（非分区表为空） |
| `operator==(const TableBucket&) -> bool` | 相等比较 |

## `LookupResult`

查询操作的只读结果。提供对字段值的零拷贝访问。

### 元数据

| 方法 | 说明 |
| --- | --- |
| `Found() -> bool` | 是否找到匹配的行 |
| `FieldCount() -> size_t` | 获取字段数量 |

### 基于索引的 Getter

| 方法 | 说明 |
| --- | --- |
| `GetType(size_t idx) -> TypeId` | 获取指定索引处的类型 |
| `IsNull(size_t idx) -> bool` | 检查字段是否为 null |
| `GetBool(size_t idx) -> bool` | 获取指定索引处的布尔值 |
| `GetInt32(size_t idx) -> int32_t` | 获取指定索引处的 32 位整数 |
| `GetInt64(size_t idx) -> int64_t` | 获取指定索引处的 64 位整数 |
| `GetFloat32(size_t idx) -> float` | 获取指定索引处的 32 位浮点数 |
| `GetFloat64(size_t idx) -> double` | 获取指定索引处的 64 位浮点数 |
| `GetString(size_t idx) -> std::string_view` | 获取指定索引处的字符串（零拷贝） |
| `GetBytes(size_t idx) -> std::pair<const uint8_t*, size_t>` | 获取指定索引处的二进制数据（零拷贝） |
| `GetDate(size_t idx) -> Date` | 获取指定索引处的日期 |
| `GetTime(size_t idx) -> Time` | 获取指定索引处的时间 |
| `GetTimestamp(size_t idx) -> Timestamp` | 获取指定索引处的时间戳 |
| `IsDecimal(size_t idx) -> bool` | 检查字段是否为十进制类型 |
| `GetDecimalString(size_t idx) -> std::string` | 以字符串形式获取指定索引处的十进制数 |

### 复杂类型 Getter（ARRAY / MAP / ROW）

`GetValue(size_t idx) -> Value` 与 `GetValue(const std::string& name) -> Value`，用法与 [`RowView`](#rowview) 相同。遍历返回的 [`Value`](#value)。

### 基于列名的 Getter

| 方法 | 说明 |
| --- | --- |
| `IsNull(const std::string& name) -> bool` | 按列名检查字段是否为 null |
| `GetBool(const std::string& name) -> bool` | 按列名获取布尔值 |
| `GetInt32(const std::string& name) -> int32_t` | 按列名获取 32 位整数 |
| `GetInt64(const std::string& name) -> int64_t` | 按列名获取 64 位整数 |
| `GetFloat32(const std::string& name) -> float` | 按列名获取 32 位浮点数 |
| `GetFloat64(const std::string& name) -> double` | 按列名获取 64 位浮点数 |
| `GetString(const std::string& name) -> std::string_view` | 按列名获取字符串 |
| `GetBytes(const std::string& name) -> std::pair<const uint8_t*, size_t>` | 按列名获取二进制数据 |
| `GetDate(const std::string& name) -> Date` | 按列名获取日期 |
| `GetTime(const std::string& name) -> Time` | 按列名获取时间 |
| `GetTimestamp(const std::string& name) -> Timestamp` | 按列名获取时间戳 |
| `GetDecimalString(const std::string& name) -> std::string` | 按列名以字符串形式获取十进制数 |

## `PrefixLookupResult`

前缀查询的只读结果——包含零行或多行匹配记录。每一行都是一个 `PrefixRowView`，暴露与 [`RowView`](#rowview) 相同的标量 getter（基于索引和基于列名），以及用于复杂列（ARRAY / MAP / ROW）的 `GetValue(...)`。

| 方法 | 说明 |
| --- | --- |
| `Size() -> size_t` | 匹配的行数 |
| `IsEmpty() -> bool` | 结果是否为空 |
| `GetRow(size_t index) -> PrefixRowView` | 获取位于 `index` 处的行（越界时抛出异常） |

## `ArrowRecordBatch`

| 方法 | 说明 |
| --- | --- |
| `GetArrowRecordBatch() -> std::shared_ptr<arrow::RecordBatch>` | 获取底层的 Arrow RecordBatch |
| `Available() -> bool` | 检查批次是否有效 |
| `NumRows() -> int64_t` | 批次中的行数 |
| `GetTableId() -> int64_t` | 表 ID |
| `GetPartitionId() -> int64_t` | 分区 ID |
| `GetBucketId() -> int32_t` | 分桶 ID |
| `GetBaseOffset() -> int64_t` | 首条记录的 Offset |
| `GetLastOffset() -> int64_t` | 末条记录的 Offset |

## `ArrowRecordBatches`

| 方法 | 说明 |
| --- | --- |
| `Size() -> size_t` | 批次数量 |
| `Empty() -> bool` | 检查是否为空 |
| `operator[](size_t idx)` | 按索引访问批次 |
| `begin() / end()` | 迭代器支持，用于范围 for 循环 |

## `Schema`

| 方法 | 说明 |
| --- | --- |
| `NewBuilder() -> Schema::Builder` | 创建新的 Schema 构建器 |
| `FromArrow(std::shared_ptr<arrow::Schema> schema, std::vector<std::string> primary_keys = {}) -> Schema` | 从已有的 Arrow Schema 构建 Schema（逃生通道；优先使用 `DataType::Map` / `DataType::Row`） |

## `Schema::Builder`

| 方法 | 说明 |
| --- | --- |
| `AddColumn(const std::string& name, const DataType& type) -> Builder&` | 添加列 |
| `SetPrimaryKeys(const std::vector<std::string>& keys) -> Builder&` | 设置主键列 |
| `SetAutoIncrementColumn(std::string column) -> Builder&` | 设置自增列。必须是主键表的 `INT` 或 `BIGINT` 列，且其本身不能是主键列。 |
| `Build() -> Schema` | 构建 Schema |

## `TableDescriptor`

| 方法 | 说明 |
| --- | --- |
| `NewBuilder() -> TableDescriptor::Builder` | 创建新的表描述符构建器 |

## `TableDescriptor::Builder`

| 方法 | 说明 |
| --- | --- |
| `SetSchema(const Schema& schema) -> Builder&` | 设置表 Schema |
| `SetPartitionKeys(const std::vector<std::string>& keys) -> Builder&` | 设置分区键列 |
| `SetBucketCount(int32_t count) -> Builder&` | 设置分桶数量 |
| `SetBucketKeys(const std::vector<std::string>& keys) -> Builder&` | 设置分桶键列 |
| `SetProperty(const std::string& key, const std::string& value) -> Builder&` | 设置表属性 |
| `SetCustomProperty(const std::string& key, const std::string& value) -> Builder&` | 设置自定义属性 |
| `SetComment(const std::string& comment) -> Builder&` | 设置表注释 |
| `Build() -> TableDescriptor` | 构建表描述符 |

## `DataType`

### 工厂方法

| 方法 | 说明 |
| --- | --- |
| `DataType::Boolean()` | 布尔类型 |
| `DataType::TinyInt()` | 8 位有符号整数 |
| `DataType::SmallInt()` | 16 位有符号整数 |
| `DataType::Int()` | 32 位有符号整数 |
| `DataType::BigInt()` | 64 位有符号整数 |
| `DataType::Float()` | 32 位浮点数 |
| `DataType::Double()` | 64 位浮点数 |
| `DataType::String()` | UTF-8 字符串 |
| `DataType::Bytes()` | 二进制数据 |
| `DataType::Date()` | 日期（自纪元起的天数） |
| `DataType::Time()` | 时间（自午夜起的毫秒数） |
| `DataType::Timestamp(int precision)` | 不带时区的时间戳 |
| `DataType::TimestampLtz(int precision)` | 带时区的时间戳 |
| `DataType::Decimal(int precision, int scale)` | 指定精度和标度的十进制数 |
| `DataType::Array(DataType element)` | 指定元素类型的数组 |
| `DataType::Map(DataType key, DataType value)` | 指定键值类型的映射（键或值均可为复杂类型） |
| `DataType::Row(std::vector<std::pair<std::string, DataType>> fields)` | 命名字段组成的行（字段类型可为复杂类型） |

`MAP` / `ROW`（以及嵌套它们的数组）可按任意深度组合；绑定层会在创建表或构建写入器时在内部将其转换为 Arrow 类型。

### 访问器

| 方法 | 说明 |
| --- | --- |
| `id() -> TypeId` | 获取类型 ID |
| `precision() -> int` | 获取精度（用于 Decimal/Timestamp 类型） |
| `scale() -> int` | 获取标度（用于 Decimal 类型） |
| `nullable() -> bool` | 如果该类型可空（默认）返回 `true`，如果是 `NOT NULL` 返回 `false` |
| `element_type() -> const DataType*` | 获取元素类型（仅用于 Array 类型，否则为 nullptr） |
| `key_type() / value_type() -> const DataType*` | 获取 MAP 的键 / 值类型（否则为 nullptr） |
| `field_count() -> size_t` | 获取 ROW 的字段数量（否则为 0） |
| `field_name(size_t i) -> const std::string&` | 获取索引 `i` 处的 ROW 字段名 |
| `field_type(size_t i) -> const DataType*` | 获取索引 `i` 处的 ROW 字段类型 |
| `NotNull() -> DataType` | 返回将 nullable 设为 `false` 的类型副本 |

## `ArrayWriter`

用于数组列值的只写构建器。使用固定大小和元素类型构造，然后逐个元素填充。仅支持移动（move-only）——会被 `GenericRow::SetArray()` 或嵌套数组时的 `ArrayWriter::SetArray()` 消耗。对于元素为 `ROW` / `MAP` 的数组，也可以从 Arrow 元素类型（`arrow::struct_(...)` / `arrow::map(...)`）构造。

| 方法 | 说明 |
| --- | --- |
| `ArrayWriter(size_t size, DataType element_type)` | 创建数组写入器；元素可为复杂类型（`DataType::Map`/`Row`） |
| `ArrayWriter(size_t size, std::shared_ptr<arrow::DataType> element_type)` | 元素类型的 Arrow 逃生通道 |
| `SetNull(size_t idx)` | 将元素设为 null |
| `SetBool(size_t idx, bool value)` | 设置布尔元素 |
| `SetInt32(size_t idx, int32_t value)` | 设置 32 位整数元素 |
| `SetInt64(size_t idx, int64_t value)` | 设置 64 位整数元素 |
| `SetFloat32(size_t idx, float value)` | 设置 32 位浮点数元素 |
| `SetFloat64(size_t idx, double value)` | 设置 64 位浮点数元素 |
| `SetString(size_t idx, const std::string& value)` | 设置字符串元素 |
| `SetBytes(size_t idx, const std::vector<uint8_t>& value)` | 设置二进制元素 |
| `SetDate(size_t idx, const Date& value)` | 设置日期元素 |
| `SetTime(size_t idx, const Time& value)` | 设置时间元素 |
| `SetTimestampNtz(size_t idx, const Timestamp& value)` | 设置不带时区的时间戳元素 |
| `SetTimestampLtz(size_t idx, const Timestamp& value)` | 设置带时区的时间戳元素 |
| `SetDecimal(size_t idx, const std::string& value)` | 从字符串设置十进制元素 |
| `SetArray(size_t idx, ArrayWriter&& nested)` | 设置嵌套数组元素（消耗 nested） |
| `SetRow(size_t idx, GenericRow&& row)` | 设置 ROW 元素（消耗该行） |
| `SetMap(size_t idx, MapWriter&& map)` | 设置 MAP 元素（消耗该 map） |

## `MapWriter`

用于映射（map）列值的只写构建器。使用键/值类型构造，然后对每个条目设置键和值并调用 `Commit()`。键不能为 null；未设置的值默认为 null。仅支持移动（move-only）——会被 `GenericRow::SetMap()`、`ArrayWriter::SetMap()` 和 `MapWriter::SetValueMap()` 消耗。对于键或值本身为 `ROW` / `MAP` / `ARRAY` 的情况，也可以从 Arrow 类型构造并使用 `SetValue{Row,Map,Array}` setter。

| 方法 | 说明 |
| --- | --- |
| `MapWriter(size_t capacity, DataType key_type, DataType value_type)` | 创建映射写入器；键/值可为复杂类型（`DataType::Map`/`Row`/`Array`） |
| `MapWriter(size_t capacity, std::shared_ptr<arrow::DataType> key_type, std::shared_ptr<arrow::DataType> value_type)` | 键/值类型的 Arrow 逃生通道 |
| `SetKey{Bool,Int32,Int64,Float32,Float64,String,Bytes,Date,Time,Timestamp,Decimal}(...)` | 暂存条目键（NTZ 与 LTZ 根据声明的键类型自动选择） |
| `SetValueNull()` | 暂存 null 条目值 |
| `SetValue{Bool,Int32,Int64,Float32,Float64,String,Bytes,Date,Time,Timestamp,Decimal}(...)` | 暂存条目值（NTZ 与 LTZ 根据声明的值类型自动选择） |
| `SetValueRow(GenericRow&&)` / `SetValueMap(MapWriter&&)` / `SetValueArray(ArrayWriter&&)` | 暂存复合条目值（消耗该 writer） |
| `Commit()` | 将暂存的键/值作为一条映射条目追加 |

## `Value`

复杂（`ARRAY` / `MAP` / `ROW`）列值的只读句柄，通过 `RowView::GetValue()`、`LookupResult::GetValue()` 或 `PrefixRowView::GetValue()` 获取。使用 `At` / `KeyAt` / `ValueAt` / `Field` **遍历**子节点（每个方法返回一个子 `Value`）；使用 `Get*()` 方法**读取**叶子值。对 null 值或类型不匹配的值执行带类型读取将抛出异常。仅支持移动（move-only）；拥有在析构时释放的 Rust 句柄。

### 叶子值读取

| 方法 | 说明 |
| --- | --- |
| `Type() -> TypeId` | 该值的类型 |
| `IsNull() -> bool` | 该值是否为 null |
| `GetBool() -> bool` | 读取布尔叶子值 |
| `GetInt32() -> int32_t` | 读取 32 位整数叶子值 |
| `GetInt64() -> int64_t` | 读取 64 位整数叶子值 |
| `GetFloat32() -> float` | 读取 32 位浮点数叶子值 |
| `GetFloat64() -> double` | 读取 64 位浮点数叶子值 |
| `GetString() -> std::string` | 读取字符串叶子值 |
| `GetBytes() -> std::vector<uint8_t>` | 读取二进制叶子值 |
| `GetDate() -> Date` | 读取日期叶子值 |
| `GetTime() -> Time` | 读取时间叶子值 |
| `GetTimestamp() -> Timestamp` | 读取时间戳叶子值 |
| `GetDecimalString() -> std::string` | 以字符串形式读取十进制叶子值 |

### 结构遍历

| 方法 | 说明 |
| --- | --- |
| `Size() -> size_t` | 元素数量（ARRAY）/ 条目数量（MAP） |
| `FieldCount() -> size_t` | 字段数量（ROW） |
| `At(size_t i) -> Value` | ARRAY 的第 `i` 个元素 |
| `KeyAt(size_t i) -> Value` | MAP 第 `i` 个条目的键 |
| `ValueAt(size_t i) -> Value` | MAP 第 `i` 个条目的值 |
| `Field(size_t i) -> Value` | ROW 的第 `i` 个字段 |
| `Field(const std::string& name) -> Value` | 按名称获取 ROW 字段 |

## `TablePath`

| 方法 / 字段 | 说明 |
| --- | --- |
| `TablePath(const std::string& database, const std::string& table)` | 创建表路径 |
| `database_name -> std::string` | 数据库名 |
| `table_name -> std::string` | 表名 |
| `ToString() -> std::string` | 字符串表示 |

## `TableInfo`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `table_id` | `int64_t` | 表 ID |
| `schema_id` | `int32_t` | Schema ID |
| `table_path` | `TablePath` | 表路径 |
| `created_time` | `int64_t` | 创建时间戳 |
| `modified_time` | `int64_t` | 最后修改时间戳 |
| `primary_keys` | `std::vector<std::string>` | 主键列 |
| `bucket_keys` | `std::vector<std::string>` | 分桶键列 |
| `partition_keys` | `std::vector<std::string>` | 分区键列 |
| `num_buckets` | `int32_t` | 分桶数量 |
| `has_primary_key` | `bool` | 表是否包含主键 |
| `is_partitioned` | `bool` | 表是否为分区表 |
| `properties` | `std::unordered_map<std::string, std::string>` | 表属性 |
| `custom_properties` | `std::unordered_map<std::string, std::string>` | 自定义属性 |
| `comment` | `std::string` | 表注释 |
| `schema` | `Schema` | 表 Schema |

## 时间类型（Temporal Types）

### `Date`

| 方法 | 说明 |
| --- | --- |
| `Date::FromDays(int32_t days)` | 从自纪元起的天数创建 |
| `Date::FromYMD(int year, int month, int day)` | 从年、月、日创建 |
| `Year() -> int` | 获取年份 |
| `Month() -> int` | 获取月份 |
| `Day() -> int` | 获取日期 |

### `Time`

| 方法 | 说明 |
| --- | --- |
| `Time::FromMillis(int32_t millis)` | 从自午夜起的毫秒数创建 |
| `Time::FromHMS(int hour, int minute, int second)` | 从时、分、秒创建 |
| `Hour() -> int` | 获取小时 |
| `Minute() -> int` | 获取分钟 |
| `Second() -> int` | 获取秒 |
| `Millis() -> int64_t` | 获取亚秒级毫秒分量（0-999） |

### `Timestamp`

| 方法 | 说明 |
| --- | --- |
| `Timestamp::FromMillis(int64_t millis)` | 从自纪元起的毫秒数创建 |
| `Timestamp::FromMillisNanos(int64_t millis, int32_t nanos)` | 从毫秒数和纳秒数创建 |
| `Timestamp::FromTimePoint(std::chrono::system_clock::time_point tp)` | 从时间点（time_point）创建 |

## `PartitionInfo`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `partition_id` | `int64_t` | 分区 ID |
| `partition_name` | `std::string` | 分区名称 |

## `DatabaseDescriptor`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `comment` | `std::string` | 数据库注释 |
| `properties` | `std::unordered_map<std::string, std::string>` | 自定义属性 |

## `DatabaseInfo`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `database_name` | `std::string` | 数据库名称 |
| `comment` | `std::string` | 数据库注释 |
| `properties` | `std::unordered_map<std::string, std::string>` | 自定义属性 |
| `created_time` | `int64_t` | 创建时间戳 |
| `modified_time` | `int64_t` | 最后修改时间戳 |

## `LakeSnapshot`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `snapshot_id` | `int64_t` | 快照 ID |
| `bucket_offsets` | `std::vector<BucketOffset>` | 所有分桶的 Offset |

## `BucketOffset`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `table_id` | `int64_t` | 表 ID |
| `partition_id` | `int64_t` | 分区 ID |
| `bucket_id` | `int32_t` | 分桶 ID |
| `offset` | `int64_t` | Offset 值 |

## `OffsetSpec`

| 方法 | 说明 |
| --- | --- |
| `OffsetSpec::Earliest()` | 查询最早可用的 Offset |
| `OffsetSpec::Latest()` | 查询最新的 Offset |
| `OffsetSpec::Timestamp(int64_t timestamp_ms)` | 查询指定时间戳对应的 Offset |

## 常量

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `fluss::EARLIEST_OFFSET` | `-2` | 从最早可用的 Offset 开始读取 |

如需从最新 Offset 开始读取（仅读取新记录），请先通过 `ListOffsets` 解析当前 Offset 再订阅：

```cpp
std::unordered_map<int32_t, int64_t> offsets;
admin.ListOffsets(table_path, {0}, fluss::OffsetSpec::Latest(), offsets);
scanner.Subscribe(0, offsets[0]);
```

## 枚举

### `ChangeType`

| 值 | 简短字符串 | 说明 |
| --- | --- | --- |
| `AppendOnly` | `+A` | 仅追加记录 |
| `Insert` | `+I` | 插入的行 |
| `UpdateBefore` | `-U` | 更新前的旧行值 |
| `UpdateAfter` | `+U` | 更新后的新行值 |
| `Delete` | `-D` | 删除的行 |

您可以参考以下示例将 `ChangeType` 枚举转换为其简短字符串表示：

```cpp
inline const char* ChangeTypeShortString(ChangeType ct) {
    switch (ct) {
        case ChangeType::AppendOnly: return "+A";
        case ChangeType::Insert: return "+I";
        case ChangeType::UpdateBefore: return "-U";
        case ChangeType::UpdateAfter: return "+U";
        case ChangeType::Delete: return "-D";
    }
    throw std::invalid_argument("Unknown ChangeType");
}
```

### `TypeId`

| 值 | 说明 |
| --- | --- |
| `Boolean` | 布尔类型 |
| `TinyInt` | 8 位有符号整数 |
| `SmallInt` | 16 位有符号整数 |
| `Int` | 32 位有符号整数 |
| `BigInt` | 64 位有符号整数 |
| `Float` | 32 位浮点数 |
| `Double` | 64 位浮点数 |
| `String` | UTF-8 字符串 |
| `Bytes` | 二进制数据 |
| `Date` | 日期 |
| `Time` | 时间 |
| `Timestamp` | 不带时区的时间戳 |
| `TimestampLtz` | 带时区的时间戳 |
| `Decimal` | 十进制数 |
| `Array` | 元素数组 |
| `Map` | 键值对映射 |
| `Row` | 字段组成的行（结构体） |

### `ChangeType`

| 值 | 说明 |
| --- | --- |
| `AppendOnly` | 仅追加记录（日志表） |
| `Insert` | 插入的行（主键表） |
| `UpdateBefore` | 更新前的行值（主键表） |
| `UpdateAfter` | 更新后的行值（主键表） |
| `Delete` | 删除的行（主键表） |

### `OffsetSpec`

| 值 | 说明 |
| --- | --- |
| `Earliest` | 最早可用的 Offset |
| `Latest` | 最新的 Offset |
| `Timestamp` | 指定时间戳对应的 Offset |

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
- [Issues](https://github.com/apache/fluss/issues)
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

Apache、Apache 项目名称及羽毛徽标是 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他商标均归其各自所有者所有。
