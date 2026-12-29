<!-- Source: https://fluss.apache.org/docs/apis/python/example/primary-key-tables/ -->

# 主键表

主键表支持 Upsert（更新插入）、Delete（删除）和点查（Point Lookup）操作。

## 创建主键表

向 `fluss.Schema` 传入 `primary_keys`：

```python
import pyarrow as pa

schema = fluss.Schema(
    pa.schema([
        pa.field("id", pa.int32()),
        pa.field("name", pa.string()),
        pa.field("age", pa.int64()),
    ]),
    primary_keys=["id"],
)
table_path = fluss.TablePath("fluss", "users")
await admin.create_table(table_path, fluss.TableDescriptor(schema, bucket_count=3), ignore_if_exists=True)
```

## Upsert、Delete 与 Lookup

```python
table = await conn.get_table(table_path)

# Upsert（发送即忘，最后统一 flush）
writer = table.new_upsert().create_writer()
writer.upsert({"id": 1, "name": "Alice", "age": 25})
writer.upsert({"id": 2, "name": "Bob", "age": 30})
await writer.flush()

# 逐条记录确认（用于写后即读）
handle = writer.upsert({"id": 3, "name": "Charlie", "age": 35})
await handle.wait()

# 按主键删除
handle = writer.delete({"id": 2})
await handle.wait()

# 点查
lookuper = table.new_lookup().create_lookuper()
result = await lookuper.lookup({"id": 1})
if result:
    print(f"Found: name={result['name']}, age={result['age']}")
```

## 部分列更新

仅更新指定列，同时保留其他列的值：

```python
partial_writer = table.new_upsert().partial_update_by_name(["id", "age"]).create_writer()
partial_writer.upsert({"id": 1, "age": 27})  # 仅更新 age
await partial_writer.flush()
```

## 订阅 Changelog（CDC）

每张主键表都会维护一份记录行级变更的 Changelog。可以使用记录模式扫描器——与[日志表](https://fluss.apache.org/docs/apis/python/example/log-tables/)相同的 API——来流式读取 CDC 事件。每条 `ScanRecord` 都带有 `change_type`：`+I`（插入）、`-U` / `+U`（更新前后的旧像与新像）以及 `-D`（删除，携带被删除的旧行）。

```python
table = await conn.get_table(table_path)
scanner = await table.new_scan().create_log_scanner()

# 从 Changelog 起始位置订阅所有分桶。
num_buckets = (await admin.get_table_info(table_path)).num_buckets
scanner.subscribe_buckets({i: fluss.EARLIEST_OFFSET for i in range(num_buckets)})

while True:
    records = await scanner.poll(3000)
    if records.is_empty():
        break
    for record in records:
        print(record.change_type.short_string(), record.row)  # +I / -U / +U / -D
```

在默认的 Changelog 模式（`'table.changelog.image' = 'FULL'`）下，更新一个键会发出一对 `-U`/`+U` 记录，删除则会发出 `-D`；而 `WAL` 模式在更新时仅发出 `+U`。若要从已提交的位置而非起始位置恢复消费，请在指定 Offset 处调用 `subscribe`。

## Limit 扫描

若要在不提供主键的情况下读取某个分桶当前状态的最多 `n` 行数据，请使用批次扫描器（`BatchScanner`）。服务端会以 Arrow 批次的形式返回去重后的当前行——非常适合数据预览或作为 DataFusion 数据源。

```python
bucket = fluss.TableBucket(table.get_table_info().table_id, 0)
scanner = table.new_scan().limit(10).create_bucket_batch_scanner(bucket)
arrow_table = await scanner.to_arrow()
```

Limit 是按分桶生效的；对于多分桶表，请扫描每个分桶以覆盖全表数据。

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
