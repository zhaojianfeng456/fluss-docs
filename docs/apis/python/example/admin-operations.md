<!-- Source: https://fluss.apache.org/docs/apis/python/example/admin-operations/ -->

# 管理操作

```python
admin = conn.get_admin()
```

## 数据库

```python
await admin.create_database("my_database", ignore_if_exists=True)
databases = await admin.list_databases()
exists = await admin.database_exists("my_database")
await admin.drop_database("my_database", ignore_if_not_exists=True, cascade=True)
```

## 表

Schema 使用 PyArrow 定义，并包装在 `fluss.Schema` 中：

```python
import pyarrow as pa

schema = fluss.Schema(pa.schema([
    pa.field("id", pa.int32()),
    pa.field("name", pa.string()),
    pa.field("amount", pa.int64()),
]))

table_path = fluss.TablePath("my_database", "my_table")
await admin.create_table(table_path, fluss.TableDescriptor(schema), ignore_if_exists=True)

table_info = await admin.get_table_info(table_path)
tables = await admin.list_tables("my_database")
await admin.drop_table(table_path, ignore_if_not_exists=True)
```

### TableDescriptor 选项

`TableDescriptor` 支持以下可选参数：

| 参数 | 说明 |
| --- | --- |
| `partition_keys` | 用于分区的列名列表（例如 `["region"]`） |
| `bucket_count` | 表的分桶数量（并行度单元） |
| `bucket_keys` | 用于决定分桶分配的列 |
| `comment` | 表注释 / 描述信息 |
| `log_format` | 日志存储格式：`"ARROW"` 或 `"INDEXED"` |
| `kv_format` | 主键表的 KV 存储格式：`"INDEXED"` 或 `"COMPACTED"` |
| `properties` | 以字典形式传入的表配置属性（例如 `{"table.replication.factor": "1"}`） |
| `custom_properties` | 以字典形式传入的用户自定义属性 |

## Offsets

```python
# 获取各分桶的最新 Offset
offsets = await admin.list_offsets(table_path, bucket_ids=[0, 1], offset_spec=fluss.OffsetSpec.latest())

# 按时间戳获取 Offset
offsets = await admin.list_offsets(table_path, bucket_ids=[0], offset_spec=fluss.OffsetSpec.timestamp(1704067200000))

# 按分区获取 Offset
offsets = await admin.list_partition_offsets(table_path, partition_name="US", bucket_ids=[0], offset_spec=fluss.OffsetSpec.latest())
```

## 数据湖快照（Lake Snapshot）

> [!NOTE]
>
> 获取数据湖 Snapshot 需要在服务端启用[数据湖集成](https://fluss.apache.org/docs/maintenance/tiered-storage/overview/)（例如 Paimon 或 Iceberg）。如果未启用，调用 `get_latest_lake_snapshot` 将抛出错误。

```python
snapshot = await admin.get_latest_lake_snapshot(table_path)
print(f"Snapshot ID: {snapshot.snapshot_id}")
print(f"Table buckets: {snapshot.get_table_buckets()}")

bucket = fluss.TableBucket(table_id=1, bucket=0)
offset = snapshot.get_bucket_offset(bucket)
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
