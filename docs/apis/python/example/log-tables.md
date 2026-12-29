<!-- Source: https://fluss.apache.org/docs/apis/python/example/log-tables/ -->

# 日志表

日志表是不包含主键的仅追加（append-only）表，适用于事件流场景。

## 创建日志表

```python
import pyarrow as pa

schema = fluss.Schema(pa.schema([
    pa.field("id", pa.int32()),
    pa.field("name", pa.string()),
    pa.field("score", pa.float32()),
]))

table_path = fluss.TablePath("fluss", "events")
await admin.create_table(table_path, fluss.TableDescriptor(schema), ignore_if_exists=True)
```

## 写入

行数据可以以字典（dict）、列表（list）或元组（tuple）形式追加写入。对于批量写入，请使用 `write_arrow()`、`write_arrow_batch()` 或 `write_pandas()`。

`append()` 和 `write_arrow_batch()` 等写入方法会返回一个 `WriteResultHandle`。你可以忽略它以采用发送即忘（fire-and-forget）语义（在最后统一 `flush`），或者调用 `await handle.wait()` 阻塞等待服务端确认该次具体写入。

```python
table = await conn.get_table(table_path)
writer = table.new_append().create_writer()

# 发送即忘（fire-and-forget）：将写入加入队列，最后统一 flush
writer.append({"id": 1, "name": "Alice", "score": 95.5})
writer.append([2, "Bob", 87.0])
await writer.flush()

# 逐条记录确认
handle = writer.append({"id": 3, "name": "Charlie", "score": 91.0})
await handle.wait()

# 批量写入
writer.write_arrow(pa_table)          # PyArrow Table
writer.write_arrow_batch(record_batch) # PyArrow RecordBatch
writer.write_pandas(df)                # Pandas DataFrame
await writer.flush()
```

## 读取

提供两种扫描器类型：

- **批次扫描器**（`create_record_batch_log_scanner()`）：返回 Arrow Table 或 DataFrame，最适合分析场景
- **记录扫描器**（`create_log_scanner()`）：返回带元数据（Offset、时间戳、变更类型）的单条记录，最适合流式处理场景

以及两种读取模式：

- **`to_arrow()` / `to_pandas()`**：从已订阅的分桶读取直至当前最新 Offset 的所有数据，然后返回。最适合一次性批量读取。
- **`poll_arrow()` / `poll()` / `poll_record_batch()`**：在超时时间内返回当前可用的所有数据，然后返回。在循环中调用即可实现持续流式消费。

### 批量读取（一次性）

```python
num_buckets = (await admin.get_table_info(table_path)).num_buckets

scanner = await table.new_scan().create_record_batch_log_scanner()
scanner.subscribe_buckets({i: fluss.EARLIEST_OFFSET for i in range(num_buckets)})

# 读取直至当前最新 Offset 的所有数据，然后返回
arrow_table = await scanner.to_arrow()
df = await scanner.to_pandas()
```

### 持续轮询

在循环中使用 `poll_arrow()` 或 `poll()` 进行流式消费：

```python
# 批次扫描器：以 Arrow Table 形式轮询
scanner = await table.new_scan().create_record_batch_log_scanner()
scanner.subscribe(bucket_id=0, start_offset=fluss.EARLIEST_OFFSET)

while True:
    result = await scanner.poll_arrow(timeout_ms=5000)
    if result.num_rows > 0:
        print(result.to_pandas())

# 记录扫描器：轮询单条记录
scanner = await table.new_scan().create_log_scanner()
scanner.subscribe_buckets({i: fluss.EARLIEST_OFFSET for i in range(num_buckets)})

while True:
    scan_records = await scanner.poll(timeout_ms=5000)

    for record in scan_records:
        print(f"offset={record.offset}, change={record.change_type.short_string()}, row={record.row}")

    # 或按分桶访问（类似字典）
    for bucket, records in scan_records.items():
        for record in records:
            print(f"bucket={bucket.bucket_id}, offset={record.offset}, row={record.row}")
```

### 取消订阅

要停止消费某个分桶，请使用 `unsubscribe()`：

```python
scanner.unsubscribe(bucket_id=0)
```

### 从最新 Offset 订阅

若只想消费新记录（跳过已有数据），请先通过 `list_offsets` 解析当前最新的 Offset，再从该 Offset 开始订阅：

```python
admin = conn.get_admin()
offsets = await admin.list_offsets(table_path, [0], fluss.OffsetSpec.latest())
latest = offsets[0]

scanner = await table.new_scan().create_record_batch_log_scanner()
scanner.subscribe(bucket_id=0, start_offset=latest)
```

## 列裁剪（投影）

```python
scanner = await table.new_scan().project([0, 2]).create_record_batch_log_scanner()
# 或按列名
scanner = await table.new_scan().project_by_name(["id", "score"]).create_record_batch_log_scanner()
```

## 过滤下推

过滤条件会被下推到服务端，服务端会利用每个批次的统计信息跳过不可能匹配的批次。请先在表上启用统计信息：

```python
descriptor = fluss.TableDescriptor(
    fluss.Schema(schema),
    properties={"table.statistics.columns": "*"},
)
```

然后使用 `fluss.col(...)` 构建谓词并传递给扫描器：

```python
from fluss import col

predicate = (col("id") >= 200) & col("name").starts_with("high")
scanner = await table.new_scan().filter(predicate).create_log_scanner()
scanner.subscribe_buckets({0: fluss.EARLIEST_OFFSET})

records = await scanner.poll(1000)
# 裁剪是按批次粒度的，因此保留下来的批次中仍可能包含不匹配的行。
# 请对收到的行再次应用过滤条件。
matching = [r.row for r in records if r.row["id"] >= 200]
```

过滤条件可与列裁剪配合使用，甚至可以过滤未被投影出来的列：

```python
scanner = await (
    table.new_scan()
    .project_by_name(["name"])
    .filter(col("id") >= 200)
    .create_log_scanner()
)
```

空值计数（null count）用于驱动 `is_null()` 和 `is_not_null()`（直接与 `None` 比较会被拒绝），而 `decimal.Decimal`、`datetime.date`、`datetime.time` 和 `datetime.datetime` 则用于过滤各自对应的列类型。完整的字面量类型映射请参阅 [`col` 参考](https://fluss.apache.org/docs/apis/python/api-reference/#col)。

## Limit 扫描

若要从单个分桶执行最多 `n` 行的有界读取，请使用批次扫描器（`BatchScanner`）而不是订阅模式。它仅发起一次请求；通过循环调用 `next_batch()` 拉取数据，直到返回 `None`。

```python
bucket = fluss.TableBucket(table.get_table_info().table_id, 0)
scanner = table.new_scan().limit(10).create_bucket_batch_scanner(bucket)

while (batch := await scanner.next_batch()) is not None:
    print(f"rows: {batch.batch.num_rows}")
```

也可以使用 `to_arrow()`、`to_pandas()` 和 `collect_all_batches()` 在一次调用中读取全部结果。Limit 是按分桶生效的；对于多分桶表，请扫描每个分桶以覆盖全表数据。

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
