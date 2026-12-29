<!-- Source: https://fluss.apache.org/docs/apis/rust/api-reference/ -->

# API 参考

Fluss Rust 客户端的完整 API 参考。

## `Config`

| 字段 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `bootstrap_servers` | `String` | `"127.0.0.1:9123"` | CoordinatorServer 地址 |
| `writer_request_max_size` | `i32` | `10485760` (10 MB) | 最大请求大小（字节） |
| `writer_acks` | `String` | `"all"` | 确认设置（`"all"` 表示等待所有副本确认） |
| `writer_retries` | `i32` | `i32::MAX` | 失败时的重试次数 |
| `writer_batch_size` | `i32` | `2097152` (2 MB) | 写入批次大小（字节）。启用动态调整时为上限；关闭时为固定批次大小。 |
| `writer_dynamic_batch_size_enabled` | `bool` | `true` | 启用按表动态批次大小调整：填充率超过 80% 时目标增长 10%，低于 50% 时缩减 5%，并限制在 `[writer_dynamic_batch_size_min, writer_batch_size]` 范围内 |
| `writer_dynamic_batch_size_min` | `i32` | `262144` (256 KB) | 动态批次大小估算器的下限（当 `writer_dynamic_batch_size_enabled` 为 `false` 时忽略） |
| `writer_batch_timeout_ms` | `i64` | `100` | 发送前等待写入批次填满的最长时间（毫秒） |
| `writer_bucket_no_key_assigner` | `NoKeyAssigner` | `sticky` | 无分桶键表的分桶分配策略：`sticky` 或 `round_robin` |
| `scanner_remote_log_prefetch_num` | `usize` | `4` | 预取的远程日志段数量 |
| `remote_file_download_thread_num` | `usize` | `3` | 远程日志下载线程数 |
| `scanner_remote_log_read_concurrency` | `usize` | `4` | 单个远程日志文件内的流式读取并发度 |
| `scanner_log_max_poll_records` | `usize` | `500` | 单次 `poll()` 返回的最大记录数 |
| `scanner_log_fetch_max_bytes` | `i32` | `16777216` (16 MB) | `LogScanner` 每次拉取响应的最大字节数 |
| `scanner_log_fetch_min_bytes` | `i32` | `1` | 服务端返回拉取响应前必须累积的最小字节数 |
| `scanner_log_fetch_wait_max_time_ms` | `i32` | `500` | 服务端为满足最小字节数要求可等待的最长时间（毫秒） |
| `scanner_log_fetch_max_bytes_for_bucket` | `i32` | `1048576` (1 MB) | `LogScanner` 每个分桶单次拉取响应的最大字节数 |
| `connect_timeout_ms` | `u64` | `120000` | TCP 连接超时时间（毫秒） |
| `security_protocol` | `String` | `"PLAINTEXT"` | `PLAINTEXT`（默认）或用于 SASL 认证的 `sasl` |
| `security_sasl_mechanism` | `String` | `"PLAIN"` | SASL 认证机制（仅支持 `PLAIN`） |
| `security_sasl_username` | `String` | （空） | SASL 用户名（当协议为 `sasl` 时必填） |
| `security_sasl_password` | `String` | （空） | SASL 密码（当协议为 `sasl` 时必填） |

## `FlussConnection`

| 方法 | 描述 |
| --- | --- |
| `async fn new(config: Config) -> Result<Self>` | 创建到 Fluss 集群的新连接 |
| `fn get_admin(&self) -> Result<Arc<FlussAdmin>>` | 获取用于集群管理的 Admin 接口 |
| `async fn get_table(&self, table_path: &TablePath) -> Result<FlussTable<'_>>` | 获取用于读写操作的表句柄 |
| `fn config(&self) -> &Config` | 获取连接配置的引用 |

## `FlussAdmin`

### 数据库操作

| 方法 | 描述 |
| --- | --- |
| `async fn create_database(&self, name: &str, descriptor: Option<&DatabaseDescriptor>, ignore_if_exists: bool) -> Result<()>` | 创建数据库 |
| `async fn drop_database(&self, name: &str, ignore_if_not_exists: bool, cascade: bool) -> Result<()>` | 删除数据库 |
| `async fn list_databases(&self) -> Result<Vec<String>>` | 列出所有数据库 |
| `async fn database_exists(&self, name: &str) -> Result<bool>` | 检查数据库是否存在 |
| `async fn get_database_info(&self, name: &str) -> Result<DatabaseInfo>` | 获取数据库元数据 |

### 表操作

| 方法 | 描述 |
| --- | --- |
| `async fn create_table(&self, table_path: &TablePath, descriptor: &TableDescriptor, ignore_if_exists: bool) -> Result<()>` | 创建表 |
| `async fn drop_table(&self, table_path: &TablePath, ignore_if_not_exists: bool) -> Result<()>` | 删除表 |
| `async fn get_table_info(&self, table_path: &TablePath) -> Result<TableInfo>` | 获取表元数据 |
| `async fn get_table_schema(&self, table_path: &TablePath, schema_id: Option<i32>) -> Result<SchemaInfo>` | 按 ID 获取表的 Schema，当 `schema_id` 为 `None` 时获取最新 Schema |
| `async fn list_tables(&self, database_name: &str) -> Result<Vec<String>>` | 列出数据库中的所有表 |
| `async fn table_exists(&self, table_path: &TablePath) -> Result<bool>` | 检查表是否存在 |

### 分区操作

| 方法 | 描述 |
| --- | --- |
| `async fn list_partition_infos(&self, table_path: &TablePath) -> Result<Vec<PartitionInfo>>` | 列出所有分区 |
| `async fn list_partition_infos_with_spec(&self, table_path: &TablePath, spec: Option<&PartitionSpec>) -> Result<Vec<PartitionInfo>>` | 列出匹配指定条件的分区 |
| `async fn create_partition(&self, table_path: &TablePath, spec: &PartitionSpec, ignore_if_exists: bool) -> Result<()>` | 创建分区 |
| `async fn drop_partition(&self, table_path: &TablePath, spec: &PartitionSpec, ignore_if_not_exists: bool) -> Result<()>` | 删除分区 |

### 偏移量操作

| 方法 | 描述 |
| --- | --- |
| `async fn list_offsets(&self, table_path: &TablePath, bucket_ids: &[i32], offset_spec: OffsetSpec) -> Result<HashMap<i32, i64>>` | 获取分桶的偏移量 |
| `async fn list_partition_offsets(&self, table_path: &TablePath, partition_name: &str, bucket_ids: &[i32], offset_spec: OffsetSpec) -> Result<HashMap<i32, i64>>` | 获取指定分区分桶的偏移量 |

### 数据湖操作

| 方法 | 描述 |
| --- | --- |
| `async fn get_latest_lake_snapshot(&self, table_path: &TablePath) -> Result<LakeSnapshot>` | 获取最新的数据湖快照 |

### 集群操作

| 方法 | 描述 |
| --- | --- |
| `async fn get_server_nodes(&self) -> Result<Vec<ServerNode>>` | 获取所有存活的服务器节点（CoordinatorServer + TabletServer） |

## `ServerNode`

| 方法 | 描述 |
| --- | --- |
| `fn id(&self) -> i32` | 服务器节点 ID |
| `fn host(&self) -> &str` | 服务器主机名 |
| `fn port(&self) -> u32` | 端口号 |
| `fn server_type(&self) -> &ServerType` | 服务器类型（`CoordinatorServer`、`TabletServer` 或 `Unknown`） |
| `fn uid(&self) -> &str` | 唯一标识符（例如 `"cs-0"`、`"ts-1"`） |

当客户端尚未确定端点类型（例如引导端点）时，使用 `ServerType::Unknown`。

## `FlussTable<'a>`

| 方法 | 描述 |
| --- | --- |
| `fn get_table_info(&self) -> &TableInfo` | 获取表元数据 |
| `fn new_append(&self) -> Result<TableAppend>` | 为日志表创建追加构建器 |
| `fn new_scan(&self) -> TableScan<'_>` | 创建扫描构建器 |
| `fn new_lookup(&self) -> Result<TableLookup>` | 为主键表创建查询构建器 |
| `fn new_upsert(&self) -> Result<TableUpsert>` | 为主键表创建更新插入构建器 |
| `fn has_primary_key(&self) -> bool` | 检查表是否具有主键 |
| `fn table_path(&self) -> &TablePath` | 获取表路径 |

## `TableAppend`

| 方法 | 描述 |
| --- | --- |
| `fn create_writer(&self) -> Result<AppendWriter>` | 创建追加写入器 |

## `AppendWriter`

| 方法 | 描述 |
| --- | --- |
| `fn append(&self, row: &impl InternalRow) -> Result<WriteResultFuture>` | 追加一行；返回用于确认的 Future |
| `fn append_arrow_batch(&self, batch: RecordBatch) -> Result<WriteResultFuture>` | 追加一个 Arrow RecordBatch |
| `async fn flush(&self) -> Result<()>` | 将所有待处理写入刷出到服务端 |

写入流水线会发出 `fluss.client.writer.*` 指标（发送延迟、批次排队时间、已发送记录数/字节数、重试次数、每批次大小以及缓冲池 Gauge）。与扫描器指标不同，这些指标**不带标签**（每个进程全局共享），与 Java 每个客户端单个 `WriterMetricGroup` 的设计一致（Java 仅按 `client_id` 区分作用域，而 Rust `metrics` 门面目前尚无此概念）。`AppendWriter`（日志表）和 `UpsertWriter`（主键表）共享同一套时间序列。

## `TableScan<'a>`

| 方法 | 描述 |
| --- | --- |
| `fn project(self, indices: &[usize]) -> Result<Self>` | 按索引裁剪列 |
| `fn project_by_name(self, names: &[&str]) -> Result<Self>` | 按名称裁剪列 |
| `fn limit(self, n: i32) -> Result<Self>` | 设置行数上限（启用 `create_bucket_batch_scanner`；日志扫描器会拒绝该设置） |
| `fn create_log_scanner(self) -> Result<LogScanner>` | 创建基于记录的日志扫描器；在主键表上会订阅其 CDC Changelog（每条记录带 `ChangeType`） |
| `fn create_record_batch_log_scanner(self) -> Result<RecordBatchLogScanner>` | 创建基于 Arrow 批次的日志扫描器（仅支持日志表——无逐条记录变更类型） |
| `fn create_bucket_batch_scanner(self, bucket: TableBucket) -> Result<LimitBatchScanner>` | 单个分桶的有界扫描（需要设置 `limit`；在首次调用 `next_batch` 时执行） |

## `LogScanner`

单消费者约束：切勿在同一个扫描器上并发调用 `poll`（例如在 `tokio::join!` 中或由共享 `Arc` 的两个任务同时调用）。这与 Java 的 `LogScannerImpl.acquire()` 保护机制一致。Debug 构建会通过 `debug_assert!` 暴露重叠调用；Release 构建出于性能考虑会跳过该检查，若违反此约定，会导致轮询计时指标（`fluss.client.scanner.time_between_poll_ms`、`fluss.client.scanner.poll_idle_ratio`）失真。

所有 `fluss.client.scanner.*` 指标均带有 `database` 和 `table` 标签（与 Java 按 `TablePath` 划分的 `ScannerMetricGroup` 一致），因此多表消费者会为每张被扫描的表生成独立的时间序列。

| 方法 | 描述 |
| --- | --- |
| `async fn subscribe(&self, bucket_id: i32, start_offset: i64) -> Result<()>` | 订阅单个分桶 |
| `async fn subscribe_buckets(&self, bucket_offsets: &HashMap<i32, i64>) -> Result<()>` | 订阅多个分桶 |
| `async fn subscribe_partition(&self, partition_id: i64, bucket_id: i32, start_offset: i64) -> Result<()>` | 订阅单个分区分桶 |
| `async fn subscribe_partition_buckets(&self, offsets: &HashMap<(i64, i32), i64>) -> Result<()>` | 订阅多个分区-分桶对 |
| `async fn unsubscribe(&self, bucket_id: i32) -> Result<()>` | 取消订阅单个分桶（非分区表） |
| `async fn unsubscribe_partition(&self, partition_id: i64, bucket_id: i32) -> Result<()>` | 取消订阅单个分区分桶（分区表） |
| `async fn poll(&self, timeout: Duration) -> Result<ScanRecords>` | 轮询记录 |

## `RecordBatchLogScanner`

单消费者约束：不支持在共享状态的句柄上重叠调用 `poll`，也不支持与 `RecordBatchLogReader::next_batch` 并发调用 `poll`——每个底层扫描器状态同一时间只允许有一个活跃的轮询/消费调用。这与 Java 的 `LogScannerImpl.acquire()` 保护机制一致。Debug 构建会通过 `debug_assert!` 暴露重叠调用；Release 构建出于性能考虑会跳过该检查，若违反此约定，会导致轮询计时指标（`fluss.client.scanner.time_between_poll_ms`、`fluss.client.scanner.poll_idle_ratio`）失真。

| 方法 | 描述 |
| --- | --- |
| `async fn subscribe(&self, bucket_id: i32, start_offset: i64) -> Result<()>` | 订阅单个分桶 |
| `async fn subscribe_buckets(&self, bucket_offsets: &HashMap<i32, i64>) -> Result<()>` | 订阅多个分桶 |
| `async fn subscribe_partition(&self, partition_id: i64, bucket_id: i32, start_offset: i64) -> Result<()>` | 订阅单个分区分桶 |
| `async fn subscribe_partition_buckets(&self, offsets: &HashMap<(i64, i32), i64>) -> Result<()>` | 订阅多个分区-分桶对 |
| `async fn unsubscribe(&self, bucket_id: i32) -> Result<()>` | 取消订阅单个分桶（非分区表） |
| `async fn unsubscribe_partition(&self, partition_id: i64, bucket_id: i32) -> Result<()>` | 取消订阅单个分区分桶（分区表） |
| `async fn poll(&self, timeout: Duration) -> Result<Vec<ScanBatch>>` | 轮询 Arrow 记录批次 |
| `fn is_partitioned(&self) -> bool` | 检查表是否为分区表 |
| `fn get_subscribed_buckets(&self) -> Vec<(TableBucket, i64)>` | 获取所有当前订阅的（分桶, 偏移量）对 |
| `fn schema(&self) -> SchemaRef` | 获取该扫描器产出批次的 Arrow Schema |
| `fn table_path(&self) -> &TablePath` | 获取表路径 |
| `fn table_id(&self) -> TableId` | 获取表 ID |

## `RecordBatchLogReader`

有界日志读取器，消费数据直到指定的停止偏移量后终止。与无限轮询的 `RecordBatchLogScanner` 不同，该读取器会自动停止。

| 方法 | 描述 |
| --- | --- |
| `async fn new_until_latest(scanner: RecordBatchLogScanner, admin: &FlussAdmin) -> Result<Self>` | 读取至创建时刻的最新偏移量 |
| `fn new_until_offsets(scanner: RecordBatchLogScanner, stopping_offsets: HashMap<TableBucket, i64>) -> Result<Self>` | 按分桶读取至自定义的停止偏移量 |
| `async fn next_batch(&mut self) -> Result<Option<ScanBatch>>` | 获取包含分桶/偏移量元数据的下一个批次，所有分桶追平时返回 `None` |
| `async fn collect_all_batches(&mut self) -> Result<Vec<ScanBatch>>` | 排空所有批次（带元数据），直至满足所有停止偏移量 |
| `fn schema(&self) -> SchemaRef` | 产出批次的 Arrow Schema |
| `fn to_record_batch_reader(self, handle: tokio::runtime::Handle) -> SyncRecordBatchLogReader` | 实现了 `arrow::RecordBatchReader` 的同步适配器（见下文） |

## `SyncRecordBatchLogReader`

`RecordBatchLogReader` 的同步适配器，通过 `RecordBatchLogReader::to_record_batch_reader(handle)` 创建。

同时实现了 [`Iterator`] 和 [`arrow::record_batch::RecordBatchReader`]，因此可以无缝接入更广泛的 Arrow 生态系统——包括 FFI、PyArrow 的 `pa.RecordBatchReader.from_batches`、C++ Arrow `RecordBatchReader` 接口、DataFusion 数据源等。

每次调用 `next()` 都会通过 `tokio::runtime::Handle::block_on` 驱动底层异步读取器。**切勿在属于同一运行时的 Tokio 工作线程内部调用**——嵌套 `block_on` 会触发 panic。在异步 Rust 代码中请优先使用 `RecordBatchLogReader::next_batch`；仅在同步/FFI 边界处使用此适配器。

`ScanBatch` 携带的分桶和偏移量元数据在此处会被**丢弃**，因为 Arrow trait 约定只产出普通的 `RecordBatch`。如果需要每个批次的偏移量或分桶标识，请改用 `next_batch`。

| 方法 | 描述 |
| --- | --- |
| `fn next(&mut self) -> Option<Result<RecordBatch, ArrowError>>` | 迭代器：返回下一个批次，追平时返回 `None` |
| `fn schema(&self) -> SchemaRef` | 产出批次的 Arrow Schema |

## `LimitBatchScanner`

由 `TableScan::limit(n).create_bucket_batch_scanner(bucket)` 创建的一次性有界扫描器。使用 `next_batch` 轮询直至返回 `None`（与 `RecordBatchLogReader` 一致）。同时支持日志表和主键表（主键表返回经服务端去重后的当前状态）；产出单个最多包含 `n` 行的批次。

| 方法 | 描述 |
| --- | --- |
| `async fn next_batch(&mut self) -> Result<Option<ScanBatch>>` | 首次调用返回行数据，之后返回 `None` |
| `async fn collect_all_batches(&mut self) -> Result<Vec<ScanBatch>>` | 排空为所有批次 |
| `fn bucket(&self) -> &TableBucket` | 被扫描的分桶 |

## `ScanRecord`

| 方法 | 描述 |
| --- | --- |
| `fn row(&self) -> &dyn InternalRow` | 获取行数据 |
| `fn offset(&self) -> i64` | 记录在日志中的偏移量 |
| `fn timestamp(&self) -> i64` | 记录时间戳 |
| `fn change_type(&self) -> &ChangeType` | 变更类型（AppendOnly、Insert 等） |

## `ChangeType`

表示一条 `ScanRecord` 所代表的变更种类。日志表（仅追加）始终产生 `AppendOnly`；扫描主键表的 Changelog 则产生以下 CDC 变体。

| 变体 | 符号 | 含义 |
| --- | --- | --- |
| `AppendOnly` | `+A` | 仅追加记录（日志表） |
| `Insert` | `+I` | 插入了新主键 |
| `UpdateBefore` | `-U` | 更新*之前*的行镜像 |
| `UpdateAfter` | `+U` | 更新*之后*的行镜像 |
| `Delete` | `-D` | 删除了主键（携带旧行数据） |

在默认的 `FULL` Changelog 模式（`table.changelog.image`）下，更新已有键会先发出 `-U` 再发出 `+U`；`WAL` 模式仅发出 `+U`。

## `ScanRecords`

| 方法 | 描述 |
| --- | --- |
| `fn count(&self) -> usize` | 记录总数 |
| `fn is_empty(&self) -> bool` | 结果集是否为空 |
| `fn records(&self, bucket: &TableBucket) -> &[ScanRecord]` | 获取特定分桶的记录 |
| `fn records_by_buckets(&self) -> &HashMap<TableBucket, Vec<ScanRecord>>` | 获取按分桶分组的所有记录 |

`ScanRecords` 还实现了 `IntoIterator`，因此可以直接遍历所有记录：

```rust
for record in records {
    println!("offset={}", record.offset());
}
```

## `ScanBatch`

| 方法 | 描述 |
| --- | --- |
| `fn bucket(&self) -> &TableBucket` | 该批次所属的分桶 |
| `fn batch(&self) -> &RecordBatch` | Arrow RecordBatch 数据 |
| `fn base_offset(&self) -> i64` | 首条记录偏移量 |
| `fn last_offset(&self) -> i64` | 末条记录偏移量 |
| `fn num_records(&self) -> usize` | 批次中的记录数 |

## `TableUpsert`

| 方法 | 描述 |
| --- | --- |
| `fn create_writer(&self) -> Result<UpsertWriter>` | 创建更新插入写入器 |
| `fn partial_update(&self, column_indices: Option<Vec<usize>>) -> Result<TableUpsert>` | 按列索引创建部分更新构建器 |
| `fn partial_update_with_column_names(&self, names: &[&str]) -> Result<TableUpsert>` | 按列名创建部分更新构建器 |

## `UpsertWriter`

| 方法 | 描述 |
| --- | --- |
| `fn upsert(&self, row: &impl InternalRow) -> Result<WriteResultFuture>` | 更新插入一行（按主键插入或更新） |
| `fn delete(&self, row: &impl InternalRow) -> Result<WriteResultFuture>` | 按主键删除一行 |
| `async fn flush(&self) -> Result<()>` | 刷出所有待处理操作 |

## `TableLookup`

| 方法 | 描述 |
| --- | --- |
| `fn create_lookuper(&self) -> Result<Lookuper>` | 创建用于点查的查询器 |

## `Lookuper`

| 方法 | 描述 |
| --- | --- |
| `async fn lookup(&mut self, key: &impl InternalRow) -> Result<LookupResult>` | 按主键查询一行 |

## `LookupResult`

| 方法 | 描述 |
| --- | --- |
| `fn get_single_row(&self) -> Result<Option<impl InternalRow>>` | 从结果中获取单行 |
| `fn get_rows(&self) -> Result<Vec<impl InternalRow>>` | 从结果中获取所有行 |
| `fn to_record_batch(&self) -> Result<RecordBatch>` | 将所有行转换为 Arrow `RecordBatch`，供 DataFusion 或其他基于 Arrow 的工具使用 |

## `WriteResultFuture`

| 描述 |
| --- |
| 实现了 `Future<Output = Result<(), Error>>`。`await` 以等待服务端确认。由 `append()`、`upsert()` 和 `delete()` 返回。 |

用法：

```rust
// 即发即忘（批处理）
writer.append(&row)?;
writer.flush().await?;

// 逐条记录确认
writer.append(&row)?.await?;
```

## `Schema`

| 方法 | 描述 |
| --- | --- |
| `fn builder() -> SchemaBuilder` | 创建 Schema 构建器 |
| `fn columns(&self) -> &[Column]` | 获取所有列 |
| `fn primary_key(&self) -> Option<&PrimaryKey>` | 获取主键（无主键时返回 `None`） |
| `fn column_names(&self) -> Vec<&str>` | 获取所有列名 |
| `fn primary_key_indexes(&self) -> Vec<usize>` | 获取主键列索引 |

## `SchemaBuilder`

| 方法 | 描述 |
| --- | --- |
| `fn column(name: &str, data_type: DataType) -> Self` | 添加列 |
| `fn primary_key(keys: Vec<&str>) -> Self` | 设置主键列 |
| `fn build() -> Result<Schema>` | 构建 Schema |

## `SchemaInfo`

Schema 及其由服务端分配的版本 ID。由 [`FlussAdmin::get_table_schema`](#flussadmin) 返回。

| 方法 | 描述 |
| --- | --- |
| `fn new(schema: Schema, schema_id: i32) -> Self` | 根据 Schema 和 ID 构造 |
| `fn schema(&self) -> &Schema` | 借用 Schema |
| `fn schema_id(&self) -> i32` | 获取服务端分配的 Schema ID |
| `fn into_parts(self) -> (Schema, i32)` | 消费自身并返回 `(schema, schema_id)` |

## `TableDescriptor`

| 方法 | 描述 |
| --- | --- |
| `fn builder() -> TableDescriptorBuilder` | 创建表描述符构建器 |
| `fn schema(&self) -> &Schema` | 获取表 Schema |
| `fn partition_keys(&self) -> &[String]` | 获取分区键列名 |
| `fn has_primary_key(&self) -> bool` | 检查表是否具有主键 |
| `fn properties(&self) -> &HashMap<String, String>` | 获取所有表属性 |
| `fn custom_properties(&self) -> &HashMap<String, String>` | 获取自定义属性 |
| `fn comment(&self) -> Option<&str>` | 获取表注释 |

## `TableDescriptorBuilder`

| 方法 | 描述 |
| --- | --- |
| `fn schema(schema: Schema) -> Self` | 设置 Schema |
| `fn log_format(format: LogFormat) -> Self` | 设置日志格式（例如 `LogFormat::ARROW`） |
| `fn kv_format(format: KvFormat) -> Self` | 设置 KV 格式（例如 `KvFormat::COMPACTED`） |
| `fn property(key: &str, value: &str) -> Self` | 设置单个表属性 |
| `fn custom_property(key: impl Into<String>, value: impl Into<String>) -> Self` | 设置单个自定义属性 |
| `fn custom_properties(properties: HashMap<impl Into<String>, impl Into<String>>) -> Self` | 批量设置自定义属性 |
| `fn partitioned_by(keys: Vec<&str>) -> Self` | 设置分区列 |
| `fn distributed_by(bucket_count: Option<i32>, bucket_keys: Vec<String>) -> Self` | 设置分桶分布 |
| `fn comment(comment: &str) -> Self` | 设置表注释 |
| `fn build() -> Result<TableDescriptor>` | 构建表描述符 |

## `TablePath`

| 方法 | 描述 |
| --- | --- |
| `TablePath::new(database: &str, table: &str) -> Self` | 创建表路径 |
| `fn database(&self) -> &str` | 获取数据库名称 |
| `fn table(&self) -> &str` | 获取表名称 |

## `TableInfo`

| 字段 / 方法 | 描述 |
| --- | --- |
| `.table_path` | `TablePath` -- 表路径 |
| `.table_id` | `i64` -- 表 ID |
| `.schema_id` | `i32` -- Schema ID |
| `.schema` | `Schema` -- 表 Schema |
| `.primary_keys` | `Vec<String>` -- 主键列名 |
| `.partition_keys` | `Vec<String>` -- 分区键列名 |
| `.num_buckets` | `i32` -- 分桶数 |
| `.properties` | `HashMap<String, String>` -- 所有表属性 |
| `.custom_properties` | `HashMap<String, String>` -- 仅自定义属性 |
| `.comment` | `Option<String>` -- 表注释 |
| `.created_time` | `i64` -- 创建时间戳 |
| `.modified_time` | `i64` -- 最后修改时间戳 |

## `TableBucket`

| 方法 | 描述 |
| --- | --- |
| `TableBucket::new(table_id: i64, bucket_id: i32) -> Self` | 创建非分区表的分桶 |
| `TableBucket::new_with_partition(table_id: i64, partition_id: Option<i64>, bucket_id: i32) -> Self` | 创建分区表的分桶 |
| `fn table_id(&self) -> i64` | 获取表 ID |
| `fn partition_id(&self) -> Option<i64>` | 获取分区 ID（非分区表返回 `None`） |
| `fn bucket_id(&self) -> i32` | 获取分桶 ID |

## `PartitionSpec`

| 方法 | 描述 |
| --- | --- |
| `PartitionSpec::new(spec_map: HashMap<&str, &str>) -> Self` | 根据分区列名到值的映射创建 |
| `fn get_spec_map(&self) -> &HashMap<String, String>` | 获取分区规格映射 |

## `PartitionInfo`

| 方法 | 描述 |
| --- | --- |
| `fn get_partition_id(&self) -> i64` | 获取分区 ID |
| `fn get_partition_name(&self) -> String` | 获取分区名称 |

## `DatabaseDescriptor`

| 方法 | 描述 |
| --- | --- |
| `fn builder() -> DatabaseDescriptorBuilder` | 创建数据库描述符构建器 |
| `fn comment(&self) -> Option<&str>` | 获取数据库注释 |
| `fn custom_properties(&self) -> &HashMap<String, String>` | 获取自定义属性 |

## `DatabaseDescriptorBuilder`

| 方法 | 描述 |
| --- | --- |
| `fn comment(comment: impl Into<String>) -> Self` | 设置数据库注释 |
| `fn custom_properties(properties: HashMap<impl Into<String>, impl Into<String>>) -> Self` | 批量设置自定义属性 |
| `fn custom_property(key: impl Into<String>, value: impl Into<String>) -> Self` | 设置单个自定义属性 |
| `fn build() -> DatabaseDescriptor` | 构建数据库描述符 |

## `DatabaseInfo`

| 方法 | 描述 |
| --- | --- |
| `fn database_name(&self) -> &str` | 获取数据库名称 |
| `fn created_time(&self) -> i64` | 获取创建时间戳 |
| `fn modified_time(&self) -> i64` | 获取最后修改时间戳 |
| `fn database_descriptor(&self) -> &DatabaseDescriptor` | 获取数据库描述符 |

## `LakeSnapshot`

| 字段 | 描述 |
| --- | --- |
| `.snapshot_id` | `i64` -- 快照 ID |
| `.table_buckets_offset` | `HashMap<TableBucket, i64>` -- 所有分桶的偏移量 |

## `GenericRow<'a>`

| 方法 | 描述 |
| --- | --- |
| `GenericRow::new(field_count: usize) -> Self` | 创建具有指定字段数的新行 |
| `fn set_field(&mut self, pos: usize, value: impl Into<Datum<'a>>)` | 按位置设置字段值 |
| `GenericRow::from_data(data: Vec<impl Into<Datum<'a>>>) -> Self` | 从已有字段数据创建行 |

实现了 `InternalRow` trait（见下文）。

## `InternalRow` trait

| 方法 | 描述 |
| --- | --- |
| `fn is_null_at(&self, idx: usize) -> Result<bool>` | 检查字段是否为 null |
| `fn get_boolean(&self, idx: usize) -> Result<bool>` | 获取 boolean 值 |
| `fn get_byte(&self, idx: usize) -> Result<i8>` | 获取 tinyint 值 |
| `fn get_short(&self, idx: usize) -> Result<i16>` | 获取 smallint 值 |
| `fn get_int(&self, idx: usize) -> Result<i32>` | 获取 int 值 |
| `fn get_long(&self, idx: usize) -> Result<i64>` | 获取 bigint 值 |
| `fn get_float(&self, idx: usize) -> Result<f32>` | 获取 float 值 |
| `fn get_double(&self, idx: usize) -> Result<f64>` | 获取 double 值 |
| `fn get_string(&self, idx: usize) -> Result<&str>` | 获取 string 值 |
| `fn get_decimal(&self, idx: usize, precision: usize, scale: usize) -> Result<Decimal>` | 获取 decimal 值 |
| `fn get_date(&self, idx: usize) -> Result<Date>` | 获取 date 值 |
| `fn get_time(&self, idx: usize) -> Result<Time>` | 获取 time 值 |
| `fn get_timestamp_ntz(&self, idx: usize, precision: u32) -> Result<TimestampNtz>` | 获取不带时区的 timestamp 值 |
| `fn get_timestamp_ltz(&self, idx: usize, precision: u32) -> Result<TimestampLtz>` | 获取带本地时区的 timestamp 值 |
| `fn get_bytes(&self, idx: usize) -> Result<&[u8]>` | 获取 bytes 值 |
| `fn get_binary(&self, idx: usize, length: usize) -> Result<&[u8]>` | 获取定长 binary 值 |
| `fn get_char(&self, idx: usize, length: usize) -> Result<&str>` | 获取定长 char 值 |
| `fn get_array(&self, idx: usize) -> Result<ArrayView<'_>>` | 获取 array 值（零拷贝视图） |
| `fn get_map(&self, idx: usize) -> Result<MapView<'_>>` | 获取 map 值（零拷贝视图） |
| `fn get_row(&self, idx: usize) -> Result<RowView<'_>>` | 获取嵌套 row 值（零拷贝视图） |

嵌套类型的 getter 返回借用视图——`ArrayView`、`MapView`、`RowView`。可以直接通过 `DataGetters` 访问器读取元素，或调用 `try_into_binary()`（行类型调用 `try_into_generic()`）获取拥有所有权的二进制形式。

## `ArrayView<'a>`

由 `get_array()` 返回。实现了 `InternalArray` + `DataGetters`，因此可以通过类型化的 getter（`get_int()`、`get_string()`、嵌套的 `get_array()` / `get_map()` 等）原地读取元素。

| 方法 | 描述 |
| --- | --- |
| `fn try_into_binary(self) -> Result<FlussArray>` | 物化为拥有所有权的二进制 `FlussArray`，必要时会重新编码列式切片 |

## `MapView<'a>`

由 `get_map()` 返回。实现了 `InternalMap`。

| 方法 | 描述 |
| --- | --- |
| `fn try_into_binary(self) -> Result<FlussMap>` | 物化为拥有所有权的二进制 `FlussMap`，必要时会重新编码列式切片 |

## `RowView<'a>`

由 `get_row()` 返回。实现了 `InternalRow`，因此可以通过类型化的 getter 原地读取嵌套字段。

| 方法 | 描述 |
| --- | --- |
| `fn try_into_generic(self, row_type: &RowType) -> Result<GenericRow<'static>>` | 物化为拥有所有权的 `GenericRow`，必要时会逐字段遍历列式游标 |

## `FlussArray`

`FlussArray` 是 `ARRAY` 值的拥有所有权的二进制行表示形式，可通过 `ArrayView::try_into_binary()` 获取。

| 方法 | 描述 |
| --- | --- |
| `fn size(&self) -> usize` | 数组中的元素数量 |
| `fn is_null_at(&self, pos: usize) -> bool` | 检查指定位置的元素是否为 null |
| `fn as_bytes(&self) -> &[u8]` | 获取数组的编码字节切片 |

元素 getter 与 `InternalRow` 的类型化 getter 对应，均返回 `Result<T>`。例如，对基础类型元素使用 `get_int()`、`get_long()` 和 `get_double()`，对变长或嵌套元素使用 `get_string()`、`get_binary()`、`get_decimal()`、`get_timestamp_ntz()`、`get_timestamp_ltz()` 和 `get_array()`。

## `FlussMap`

`FlussMap` 是 `MAP` 值的拥有所有权的二进制行表示形式，可通过 `MapView::try_into_binary()` 获取。

| 方法 | 描述 |
| --- | --- |
| `fn size(&self) -> usize` | 映射中的条目数量 |
| `fn as_bytes(&self) -> &[u8]` | 获取映射的编码字节切片 |
| `fn key_type(&self) -> &DataType` | Schema 声明的键类型 |
| `fn value_type(&self) -> &DataType` | Schema 声明的值类型 |
| `fn entries(&self) -> Entries<'_>` | 产出 `Result<(Datum, Datum)>` 对的迭代器 |
| `fn get(&self, key: &Datum) -> Result<Option<Datum>>` | 按键执行线性扫描查询（`O(n)`） |
| `fn key_array(&self) -> &FlussArray` | 并行键数组（零拷贝视图） |
| `fn value_array(&self) -> &FlussArray` | 并行值数组（零拷贝视图） |

大多数用户代码应优先使用 `entries()`（迭代）和 `get()`（查询）。`key_array()` / `value_array()` 视图面向需要零拷贝访问底层并行数组布局的序列化/反序列化器和 Arrow 适配器代码。

## `FlussMapWriter`

`FlussMapWriter` 用于在写入路径上构建 `FlussMap`。

| 方法 | 描述 |
| --- | --- |
| `fn new(capacity: usize, key_type: &DataType, value_type: &DataType) -> Self` | 创建容量为 `capacity` 个条目的写入器 |
| `fn write_entry(&mut self, key: Datum, value: Datum) -> Result<()>` | 追加单个条目；拒绝 null 键和类型不匹配 |
| `fn extend<I, K, V>(&mut self, entries: I) -> Result<()>` | 追加来自 `entries: IntoIterator<Item = (K, V)>` 的所有键值对 |
| `fn complete(self) -> Result<FlussMap>` | 完成写入器并生成 `FlussMap` |

## `ChangeType`

| 值 | 短字符串 | 描述 |
| --- | --- | --- |
| `ChangeType::AppendOnly` | `+A` | 仅追加记录 |
| `ChangeType::Insert` | `+I` | 插入的行 |
| `ChangeType::UpdateBefore` | `-U` | 更新前的行旧值 |
| `ChangeType::UpdateAfter` | `+U` | 更新后的行新值 |
| `ChangeType::Delete` | `-D` | 删除的行 |

| 方法 | 描述 |
| --- | --- |
| `fn short_string(&self) -> &str` | 获取短字符串表示形式 |

## `OffsetSpec`

| 变体 | 描述 |
| --- | --- |
| `OffsetSpec::Earliest` | 从最早可用偏移量开始 |
| `OffsetSpec::Latest` | 从最新偏移量开始（仅读取新记录） |
| `OffsetSpec::Timestamp(i64)` | 从指定的毫秒时间戳开始 |

## 常量

| 常量 | 值 | 描述 |
| --- | --- | --- |
| `fluss::client::EARLIEST_OFFSET` | `-2` | 从最早可用偏移量开始读取 |

要从最新偏移量开始读取（仅读取新记录），请先在订阅前通过 `list_offsets` 获取当前偏移量：

```rust
use fluss::rpc::message::OffsetSpec;

let offsets = admin.list_offsets(&table_path, &[0], OffsetSpec::Latest).await?;
let latest = offsets[&0];
log_scanner.subscribe(0, latest).await?;
```

## `DataTypes` 工厂

| 方法 | 返回类型 | 描述 |
| --- | --- | --- |
| `DataTypes::boolean()` | `DataType` | 布尔类型 |
| `DataTypes::tinyint()` | `DataType` | 8 位有符号整数 |
| `DataTypes::smallint()` | `DataType` | 16 位有符号整数 |
| `DataTypes::int()` | `DataType` | 32 位有符号整数 |
| `DataTypes::bigint()` | `DataType` | 64 位有符号整数 |
| `DataTypes::float()` | `DataType` | 32 位浮点数 |
| `DataTypes::double()` | `DataType` | 64 位浮点数 |
| `DataTypes::string()` | `DataType` | 变长字符串 |
| `DataTypes::bytes()` | `DataType` | 变长字节数组 |
| `DataTypes::date()` | `DataType` | 日期（自纪元以来的天数） |
| `DataTypes::time()` | `DataType` | 时间（自午夜以来的毫秒数） |
| `DataTypes::timestamp()` | `DataType` | 不带时区的时间戳 |
| `DataTypes::timestamp_ltz()` | `DataType` | 带本地时区的时间戳 |
| `DataTypes::decimal(precision: u32, scale: u32)` | `DataType` | 定点小数 |
| `DataTypes::char(length: u32)` | `DataType` | 定长字符串 |
| `DataTypes::binary(length: usize)` | `DataType` | 定长字节数组 |
| `DataTypes::array(element: DataType)` | `DataType` | 元素数组 |
| `DataTypes::map(key: DataType, value: DataType)` | `DataType` | 键值对映射 |
| `DataTypes::row(fields: Vec<DataField>)` | `DataType` | 嵌套行类型 |

## `DataField`

| 方法 | 描述 |
| --- | --- |
| `DataField::new(name: impl Into<String>, data_type: DataType, description: Option<String>) -> DataField` | 创建数据字段 |
| `fn name(&self) -> &str` | 获取字段名称 |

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
