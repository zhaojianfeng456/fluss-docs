<!-- Source: https://fluss.apache.org/docs/apis/python/api-reference/ -->

# API 参考

Fluss Python 客户端的完整 API 参考文档。

## `Config`

| 方法 / 属性 | 配置键 | 说明 |
| --- | --- | --- |
| `Config(properties: dict = None)` |  | 从键值对字典创建配置 |
| `bootstrap_servers` | `bootstrap.servers` | 获取/设置 CoordinatorServer 地址 |
| `writer_request_max_size` | `writer.request-max-size` | 获取/设置最大请求大小（字节） |
| `writer_acks` | `writer.acks` | 获取/设置确认机制配置（`"all"` 表示所有副本） |
| `writer_retries` | `writer.retries` | 获取/设置失败重试次数 |
| `writer_batch_size` | `writer.batch-size` | 获取/设置写入批次大小（字节）。启用动态大小时为上限；禁用时为固定批次大小 |
| `writer_dynamic_batch_size_enabled` | `writer.dynamic-batch-size.enabled` | 获取/设置是否启用按表动态批次大小估算器（默认 `true`） |
| `writer_dynamic_batch_size_min` | `writer.dynamic-batch-size-min` | 获取/设置动态批次大小估算器的下限（默认 256 KB；禁用时忽略） |
| `writer_batch_timeout_ms` | `writer.batch-timeout-ms` | 获取/设置发送前等待写入批次填满的最大时间（毫秒） |
| `writer_bucket_no_key_assigner` | `writer.bucket.no-key-assigner` | 获取/设置分桶分配策略（`"sticky"` 或 `"round_robin"`） |
| `scanner_remote_log_prefetch_num` | `scanner.remote-log.prefetch-num` | 获取/设置预取的远程日志段数量 |
| `remote_file_download_thread_num` | `remote-file.download-thread-num` | 获取/设置远程日志下载的线程数 |
| `scanner_remote_log_read_concurrency` | `scanner.remote-log.read-concurrency` | 获取/设置单个远程日志文件内的流式读取并发度 |
| `scanner_log_max_poll_records` | `scanner.log.max-poll-records` | 获取/设置单次 `poll()` 返回的最大记录数 |
| `scanner_log_fetch_max_bytes` | `scanner.log.fetch.max-bytes` | 获取/设置 LogScanner 单次 fetch 响应的最大字节数 |
| `scanner_log_fetch_min_bytes` | `scanner.log.fetch.min-bytes` | 获取/设置服务端返回 fetch 响应前必须累积的最小字节数 |
| `scanner_log_fetch_wait_max_time_ms` | `scanner.log.fetch.wait-max-time-ms` | 获取/设置服务端为满足 min-bytes 可等待的最大时间（毫秒） |
| `scanner_log_fetch_max_bytes_for_bucket` | `scanner.log.fetch.max-bytes-for-bucket` | 获取/设置 LogScanner 单次 fetch 响应中每个分桶的最大字节数 |
| `connect_timeout_ms` | `connect-timeout` | 获取/设置 TCP 连接超时时间（毫秒） |
| `security_protocol` | `security.protocol` | 获取/设置安全协议（`"PLAINTEXT"` 或 `"sasl"`） |
| `security_sasl_mechanism` | `security.sasl.mechanism` | 获取/设置 SASL 机制（仅支持 `"PLAIN"`） |
| `security_sasl_username` | `security.sasl.username` | 获取/设置 SASL 用户名（当协议为 `"sasl"` 时必填） |
| `security_sasl_password` | `security.sasl.password` | 获取/设置 SASL 密码（当协议为 `"sasl"` 时必填） |

## `FlussConnection`

| 方法 | 说明 |
| --- | --- |
| `await FlussConnection.create(config) -> FlussConnection` | 连接到 Fluss 集群 |
| `conn.get_admin() -> FlussAdmin` | 获取管理接口 |
| `await conn.get_table(table_path) -> FlussTable` | 获取用于读写操作的表对象 |
| `await conn.close()` | 关闭连接 |

支持 `async with` 语句（异步上下文管理器）。

## `FlussAdmin`

| 方法 | 说明 |
| --- | --- |
| `await create_database(name, database_descriptor=None, ignore_if_exists=False)` | 创建数据库 |
| `await drop_database(name, ignore_if_not_exists=False, cascade=True)` | 删除数据库 |
| `await list_databases() -> list[str]` | 列出所有数据库 |
| `await database_exists(name) -> bool` | 检查数据库是否存在 |
| `await get_database_info(name) -> DatabaseInfo` | 获取数据库元数据 |
| `await create_table(table_path, table_descriptor, ignore_if_exists=False)` | 创建表 |
| `await drop_table(table_path, ignore_if_not_exists=False)` | 删除表 |
| `await get_table_info(table_path) -> TableInfo` | 获取表元数据 |
| `await list_tables(database_name) -> list[str]` | 列出指定数据库中的所有表 |
| `await table_exists(table_path) -> bool` | 检查表是否存在 |
| `await list_offsets(table_path, bucket_ids, offset_spec) -> dict[int, int]` | 获取分桶的 Offset |
| `await list_partition_offsets(table_path, partition_name, bucket_ids, offset_spec) -> dict[int, int]` | 获取指定分区各分桶的 Offset |
| `await create_partition(table_path, partition_spec, ignore_if_exists=False)` | 创建分区 |
| `await drop_partition(table_path, partition_spec, ignore_if_not_exists=False)` | 删除分区 |
| `await list_partition_infos(table_path) -> list[PartitionInfo]` | 列出所有分区 |
| `await get_latest_lake_snapshot(table_path) -> LakeSnapshot` | 获取最新的数据湖 Snapshot |
| `await get_server_nodes() -> list[ServerNode]` | 获取所有存活的服务端节点 |

## `ServerNode`

| 属性 | 说明 |
| --- | --- |
| `.id -> int` | 服务端节点 ID |
| `.host -> str` | 服务端主机名 |
| `.port -> int` | 端口号 |
| `.server_type -> str` | 服务端类型（`"CoordinatorServer"`、`"TabletServer"` 或 `"Unknown"`） |
| `.uid -> str` | 唯一标识符（例如 `"cs-0"`、`"ts-1"`） |

当客户端尚未确定端点类型时（例如引导端点），会使用 `"Unknown"`。

## `FlussTable`

| 方法 | 说明 |
| --- | --- |
| `new_scan() -> TableScan` | 创建扫描构建器 |
| `new_append() -> TableAppend` | 为日志表创建追加写入构建器 |
| `new_upsert() -> TableUpsert` | 为主键表创建更新插入（Upsert）构建器 |
| `new_lookup() -> TableLookup` | 为主键表创建点查（Lookup）构建器 |
| `get_table_info() -> TableInfo` | 获取表元数据 |
| `get_table_path() -> TablePath` | 获取表路径 |
| `has_primary_key() -> bool` | 检查表是否包含主键 |

| 属性 | 说明 |
| --- | --- |
| `.arrow_schema -> pa.Schema` | `write_arrow_batch` 期望的 Arrow Schema |

## `TableScan`

| 方法 | 说明 |
| --- | --- |
| `.project(indices) -> TableScan` | 按列索引进行列裁剪（投影） |
| `.project_by_name(names) -> TableScan` | 按列名进行列裁剪（投影） |
| `.limit(n) -> TableScan` | 设置正整数行数限制（用于启用 `create_bucket_batch_scanner`；日志扫描器不支持此选项） |
| `.filter(predicate) -> TableScan` | 下推过滤条件以进行服务端批次裁剪（参见 [`col`](#col)） |
| `await .create_log_scanner() -> LogScanner` | 创建基于记录的扫描器（用于 `poll()`）；在主键表上，会订阅其 CDC Changelog（包含每条记录的 `change_type`） |
| `await .create_record_batch_log_scanner() -> LogScanner` | 创建基于批次的扫描器（用于 `poll_arrow()`、`to_arrow()` 等）；仅适用于日志表，不包含每条记录的变更类型 |
| `.create_bucket_batch_scanner(bucket) -> BatchScanner` | 对单个分桶执行有界扫描（需要配合 `limit` 使用；在首次调用 `next_batch()` 时执行） |

## `col`

`fluss.col(name)` 返回一个 `ColumnRef`，用于为 `TableScan.filter()` 构建过滤条件。裁剪是保守的：返回的批次中仍可能包含不匹配的行，因此需要在结果上再次应用过滤条件。

| 方法 | 说明 |
| --- | --- |
| `col(name) >= value` (`>`, `<`, `<=`, `==`, `!=`) | 比较谓词 |
| `.equal(v)`, `.not_equal(v)` | 与 `==` 和 `!=` 相同 |
| `.less_than(v)`, `.less_or_equal(v)` | 与 `<` 和 `<=` 相同 |
| `.greater_than(v)`, `.greater_or_equal(v)` | 与 `>` 和 `>=` 相同 |
| `.is_null()`, `.is_not_null()` | 根据批次的 null 计数进行裁剪 |
| `.starts_with(p)`, `.ends_with(s)`, `.contains(i)` | 字符串谓词 |
| `.is_in(values)`, `.not_in(values)` | 集合成员判断 |

谓词可使用 `&` 和 `|`（或 `and_()` 和 `or_()`）进行组合。

字面量使用普通 Python 值，列的实际类型决定其编码方式，因此 `col("id") >= 200` 适用于任意整数类型列，且超出范围的字面量会在创建扫描器时被拒绝：

| Python 类型 | Fluss 列类型 |
| --- | --- |
| `bool` | BOOLEAN |
| `int` | TINYINT, SMALLINT, INT, BIGINT（会进行范围检查） |
| `float` | DOUBLE，以及可精确表示时的 FLOAT |
| `str` | CHAR, STRING |
| `bytes` | BINARY, BYTES |
| `None` | 不可比较；请使用 `.is_null()` / `.is_not_null()` |
| `decimal.Decimal` | DECIMAL，如果列的小数位数（scale）无法精确容纳该值则会被拒绝 |
| `datetime.date` | DATE |
| `datetime.time` | TIME |
| `datetime.datetime` | 不带时区时为 TIMESTAMP，带时区时为 TIMESTAMP_LTZ |

```python
from fluss import col

hot = (col("id") >= 200) & col("name").starts_with("high")
scanner = await table.new_scan().filter(hot).create_log_scanner()
```

## `TableAppend`

用于创建 `AppendWriter` 的构建器。通过 `FlussTable.new_append()` 获取。

| 方法 | 说明 |
| --- | --- |
| `.create_writer() -> AppendWriter` | 创建追加写入器 |

## `TableUpsert`

用于创建 `UpsertWriter` 的构建器。通过 `FlussTable.new_upsert()` 获取。

| 方法 | 说明 |
| --- | --- |
| `.partial_update_by_name(columns) -> TableUpsert` | 按列名配置部分列更新 |
| `.partial_update_by_index(indices) -> TableUpsert` | 按列索引配置部分列更新 |
| `.create_writer() -> UpsertWriter` | 创建 Upsert 写入器 |

## `TableLookup`

用于创建 `Lookuper` 或 `PrefixLookuper` 的构建器。通过 `FlussTable.new_lookup()` 获取。

| 方法 | 说明 |
| --- | --- |
| `.create_lookuper() -> Lookuper` | 创建主键点查器 |
| `.lookup_by(column_names) -> TablePrefixLookup` | 针对指定列（分区键 + 分桶键）切换为前缀扫描模式 |

## `TablePrefixLookup`

用于创建 `PrefixLookuper` 的构建器。通过 `TableLookup.lookup_by(columns)` 获取。

| 方法 | 说明 |
| --- | --- |
| `.create_lookuper() -> PrefixLookuper` | 创建前缀点查器 |

## `AppendWriter`

| 方法 | 说明 |
| --- | --- |
| `.append(row) -> WriteResultHandle` | 追加一行数据（支持 dict、list 或 tuple） |
| `.write_arrow(table)` | 写入一个 PyArrow Table |
| `.write_arrow_batch(batch) -> WriteResultHandle` | 写入一个 PyArrow RecordBatch，其列类型必须与 `table.arrow_schema` 匹配 |
| `.write_pandas(df)` | 写入一个 Pandas DataFrame |
| `await .flush()` | 刷新所有待处理的写入 |

## `UpsertWriter`

| 方法 | 说明 |
| --- | --- |
| `.upsert(row) -> WriteResultHandle` | Upsert 一行数据（按主键插入或更新） |
| `.delete(pk) -> WriteResultHandle` | 按主键删除一行数据 |
| `await .flush()` | 刷新所有待处理的操作 |

## `WriteResultHandle`

| 方法 | 说明 |
| --- | --- |
| `await .wait()` | 等待服务端对该次写入的确认 |

## `Lookuper`

| 方法 | 说明 |
| --- | --- |
| `await .lookup(pk) -> dict \| None` | 按主键查找一行数据 |

## `PrefixLookuper`

| 方法 | 说明 |
| --- | --- |
| `await .lookup(prefix) -> list[dict]` | 查找所有匹配前缀键的行 |

## `LogScanner`

| 方法 | 说明 |
| --- | --- |
| `.subscribe(bucket_id, start_offset)` | 订阅单个分桶 |
| `.subscribe_buckets(bucket_offsets)` | 订阅多个分桶（`{bucket_id: offset}`） |
| `.subscribe_partition(partition_id, bucket_id, start_offset)` | 订阅单个分区内的分桶 |
| `.subscribe_partition_buckets(partition_bucket_offsets)` | 订阅多个分区+分桶组合（`{(part_id, bucket_id): offset}`） |
| `.unsubscribe(bucket_id)` | 取消订阅单个分桶（非分区表） |
| `.unsubscribe_partition(partition_id, bucket_id)` | 取消订阅单个分区内的分桶 |
| `await .poll(timeout_ms) -> ScanRecords` | 拉取单条记录（仅限记录扫描器） |
| `await .poll_arrow(timeout_ms) -> pa.Table` | 以 Arrow Table 形式拉取数据（仅限批次扫描器） |
| `await .poll_record_batch(timeout_ms) -> list[RecordBatch]` | 拉取包含元数据的批次（仅限批次扫描器） |
| `.to_arrow_batch_reader() -> pa.RecordBatchReader` | 返回惰性 Arrow RecordBatchReader，读取至最新 Offset 为止（仅限批次扫描器） |
| `await .to_arrow() -> pa.Table` | 将所有已订阅数据读取为 Arrow Table（仅限批次扫描器） |
| `await .to_pandas() -> pd.DataFrame` | 将所有已订阅数据读取为 DataFrame（仅限批次扫描器） |

>  
> **注意：** 不支持在同一个底层扫描器上重叠调用 `poll_*` / `to_arrow*` / `to_arrow_batch_reader`。同一时间请仅使用一种活动的拉取/消费路径。

## `BatchScanner`

对单个分桶的一次性有界扫描。通过 `table.new_scan().limit(n).create_bucket_batch_scanner(bucket)` 获取。扫描会在首次调用以下方法时执行，产出单个批次后即耗尽（如需再次扫描请创建新的扫描器）。

| 方法 | 说明 |
| --- | --- |
| `.bucket -> TableBucket` | 正在扫描的分桶（属性） |
| `await .next_batch() -> RecordBatch \| None` | 执行扫描；返回一次批次，之后返回 `None` |
| `await .collect_all_batches() -> list[RecordBatch]` | 读取所有批次并收集为列表 |
| `await .to_arrow() -> pa.Table` | 读取并转换为单个 Arrow Table |
| `await .to_pandas() -> pd.DataFrame` | 读取并转换为 Pandas DataFrame |

## `ScanRecords`

由 `LogScanner.poll()` 返回。记录按分桶分组。

>  
> **注意：** 扁平迭代和整数索引会以任意顺序遍历分桶；该顺序在单个 `ScanRecords` 实例内部保持一致，但在不同的 `poll()` 调用之间可能有所不同。如果分桶顺序很重要，请使用按分桶访问的方式（`.items()`、`.records(bucket)`）。

```python
scan_records = await scanner.poll(timeout_ms=5000)

# 序列访问
scan_records[0]                              # 第一条记录
scan_records[-1]                             # 最后一条记录
scan_records[:5]                             # 前 5 条记录

# 按分桶访问
for bucket, records in scan_records.items():
    for record in records:
        print(f"bucket={bucket.bucket_id}, offset={record.offset}, row={record.row}")

# 扁平迭代
for record in scan_records:
    print(record.row)
```

### 方法

| 方法 | 说明 |
| --- | --- |
| `.buckets() -> list[TableBucket]` | 不同分桶的列表 |
| `.records(bucket) -> list[ScanRecord]` | 指定分桶的记录列表（如果该分桶不存在则返回空列表） |
| `.count() -> int` | 所有分桶中的总记录数 |
| `.is_empty() -> bool` | 检查是否为空 |

### 索引

| 表达式 | 返回值 | 说明 |
| --- | --- | --- |
| `scan_records[0]` | `ScanRecord` | 按扁平索引获取记录 |
| `scan_records[-1]` | `ScanRecord` | 负数索引 |
| `scan_records[1:5]` | `list[ScanRecord]` | 切片 |
| `scan_records[bucket]` | `list[ScanRecord]` | 指定分桶的记录列表 |

### 映射协议

| 方法 / 协议 | 说明 |
| --- | --- |
| `.keys()` | 与 `.buckets()` 相同 |
| `.values()` | 按分桶返回记录列表的惰性迭代器 |
| `.items()` | 返回 `(bucket, records)` 对的惰性迭代器 |
| `len(scan_records)` | 与 `.count()` 相同 |
| `bucket in scan_records` | 成员判断 |
| `for record in scan_records` | 对所有记录进行扁平迭代 |

## `ScanRecord`

| 属性 | 说明 |
| --- | --- |
| `.offset -> int` | 记录在日志中的 Offset |
| `.timestamp -> int` | 记录时间戳 |
| `.change_type -> ChangeType` | 变更类型（AppendOnly、Insert、UpdateBefore、UpdateAfter、Delete） |
| `.row -> dict` | 以 `{column_name: value}` 形式表示的行数据 |

## `RecordBatch`

| 属性 | 说明 |
| --- | --- |
| `.batch -> pa.RecordBatch` | Arrow RecordBatch 数据 |
| `.bucket -> TableBucket` | 该批次所属的分桶 |
| `.base_offset -> int` | 第一条记录的 Offset |
| `.last_offset -> int` | 最后一条记录的 Offset |

## `Schema`

| 方法 | 说明 |
| --- | --- |
| `Schema(schema: pa.Schema, primary_keys=None, auto_increment_column=None)` | 从 PyArrow Schema 创建。保留字段的可空性（`pa.field(..., nullable=False)`）。`auto_increment_column` 必须指定主键表中的一个 `INT` 或 `BIGINT` 列，且该列本身不能是主键列。 |
| `.get_column_names() -> list[str]` | 获取列名列表 |
| `.get_column_types() -> list[str]` | 获取列类型名称。非空类型会包含 `" NOT NULL"` 后缀（例如 `"int NOT NULL"`）。 |
| `.get_columns() -> list[tuple[str, str]]` | 获取 `(name, type)` 对。类型字符串遵循与 `.get_column_types()` 相同的可空性格式。 |
| `.get_primary_keys() -> list[str]` | 获取主键列 |
| `.get_auto_increment_columns() -> list[str]` | 获取自增列，若无则返回空列表 |

## `TableDescriptor`

| 方法 | 说明 |
| --- | --- |
| `TableDescriptor(schema, *, partition_keys=None, bucket_count=None, bucket_keys=None, comment=None, log_format=None, kv_format=None, properties=None, custom_properties=None)` | 创建表描述符 |
| `.get_schema() -> Schema` | 获取 Schema |

## `TablePath`

| 方法 / 属性 | 说明 |
| --- | --- |
| `TablePath(database, table)` | 创建表路径 |
| `.database_name -> str` | 数据库名 |
| `.table_name -> str` | 表名 |

## `TableInfo`

| 属性 / 方法 | 说明 |
| --- | --- |
| `.table_id -> int` | 表 ID |
| `.table_path -> TablePath` | 表路径 |
| `.num_buckets -> int` | 分桶数量 |
| `.schema_id -> int` | Schema ID |
| `.comment -> str \| None` | 表注释 |
| `.created_time -> int` | 创建时间戳 |
| `.modified_time -> int` | 最后修改时间戳 |
| `.get_primary_keys() -> list[str]` | 主键列 |
| `.get_partition_keys() -> list[str]` | 分区列 |
| `.get_bucket_keys() -> list[str]` | 分桶键列 |
| `.has_primary_key() -> bool` | 是否包含主键 |
| `.is_partitioned() -> bool` | 是否为分区表 |
| `.get_schema() -> Schema` | 获取表 Schema |
| `.get_column_names() -> list[str]` | 列名列表 |
| `.get_column_count() -> int` | 列数量 |
| `.get_properties() -> dict` | 所有表属性 |
| `.get_custom_properties() -> dict` | 仅自定义属性 |

## `PartitionInfo`

| 属性 | 说明 |
| --- | --- |
| `.partition_id -> int` | 分区 ID |
| `.partition_name -> str` | 分区名称 |

## `DatabaseDescriptor`

| 方法 / 属性 | 说明 |
| --- | --- |
| `DatabaseDescriptor(comment=None, custom_properties=None)` | 创建数据库描述符 |
| `.comment -> str \| None` | 数据库注释 |
| `.get_custom_properties() -> dict` | 自定义属性 |

## `DatabaseInfo`

| 属性 / 方法 | 说明 |
| --- | --- |
| `.database_name -> str` | 数据库名 |
| `.created_time -> int` | 创建时间戳 |
| `.modified_time -> int` | 最后修改时间戳 |
| `.get_database_descriptor() -> DatabaseDescriptor` | 获取数据库描述符 |

## `LakeSnapshot`

| 属性 / 方法 | 说明 |
| --- | --- |
| `.snapshot_id -> int` | Snapshot ID |
| `.table_buckets_offset -> dict[TableBucket, int]` | 所有分桶的 Offset |
| `.get_bucket_offset(bucket) -> int \| None` | 获取指定分桶的 Offset |
| `.get_table_buckets() -> list[TableBucket]` | 获取所有分桶 |

## `TableBucket`

| 方法 / 属性 | 说明 |
| --- | --- |
| `TableBucket(table_id, bucket)` | 创建非分区表的分桶对象 |
| `TableBucket.with_partition(table_id, partition_id, bucket)` | 创建分区表的分桶对象 |
| `.table_id -> int` | 表 ID |
| `.bucket_id -> int` | 分桶 ID |
| `.partition_id -> int \| None` | 分区 ID（非分区表为 `None`） |

## `FlussError`

| 属性 | 说明 |
| --- | --- |
| `.message -> str` | 错误消息 |
| `.error_code -> int` | 错误码（客户端错误为 `ErrorCode.CLIENT_ERROR`，否则为服务端错误码） |

所有 Fluss 特定错误（连接失败、表不存在、Schema 不匹配等）都会抛出该异常。继承自 `Exception`。有关匹配特定错误码的详细信息，请参阅[错误处理](https://fluss.apache.org/docs/apis/python/error-handling/)。

## 常量

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `fluss.EARLIEST_OFFSET` | `-2` | 从最早可用的 Offset 开始读取 |

## `OffsetSpec`

| 方法 | 说明 |
| --- | --- |
| `OffsetSpec.earliest()` | 最早可用的 Offset |
| `OffsetSpec.latest()` | 最新的 Offset |
| `OffsetSpec.timestamp(ts)` | 位于或晚于给定时间戳（毫秒）的 Offset |

若要从最新的 Offset 开始读取（仅消费新记录），请在订阅前通过 `list_offsets` 解析当前 Offset：

```python
offsets = await admin.list_offsets(table_path, [0], fluss.OffsetSpec.latest())
scanner.subscribe(bucket_id=0, start_offset=offsets[0])
```

## `ChangeType`

| 值 | 简写字符串 | 说明 |
| --- | --- | --- |
| `ChangeType.AppendOnly` (0) | `+A` | 仅追加 |
| `ChangeType.Insert` (1) | `+I` | 插入 |
| `ChangeType.UpdateBefore` (2) | `-U` | 更新前的旧值 |
| `ChangeType.UpdateAfter` (3) | `+U` | 更新后的新值 |
| `ChangeType.Delete` (4) | `-D` | 删除 |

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
- [隐私](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation，采用 Apache License, Version 2.0 许可。

Apache、Apache 项目名称以及羽毛徽标是 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。提及的所有其他商标可能是其各自所有者的商标或注册商标。
