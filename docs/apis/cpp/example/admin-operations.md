<!-- Source: https://fluss.apache.org/docs/apis/cpp/example/admin-operations/ -->

# 管理操作（Admin Operations）

## 获取 Admin 接口

```cpp
fluss::Admin admin;
conn.GetAdmin(admin);
```

## 数据库操作

```cpp
// 创建数据库
fluss::DatabaseDescriptor db_descriptor;
db_descriptor.comment = "My database";
admin.CreateDatabase("my_database", db_descriptor, true);

// 列出所有数据库
std::vector<std::string> databases;
admin.ListDatabases(databases);
for (const auto& db : databases) {
    std::cout << "Database: " << db << std::endl;
}

// 检查数据库是否存在
bool exists = false;
admin.DatabaseExists("my_database", exists);

// 获取数据库信息
fluss::DatabaseInfo db_info;
admin.GetDatabaseInfo("my_database", db_info);
std::cout << "Database: " << db_info.database_name << std::endl;

// 删除数据库
admin.DropDatabase("my_database", true, false);
```

## 表操作

```cpp
fluss::TablePath table_path("fluss", "my_table");

auto schema = fluss::Schema::NewBuilder()
    .AddColumn("id", fluss::DataType::Int())
    .AddColumn("name", fluss::DataType::String())
    .AddColumn("score", fluss::DataType::Float())
    .AddColumn("age", fluss::DataType::Int())
    .Build();

auto descriptor = fluss::TableDescriptor::NewBuilder()
    .SetSchema(schema)
    .SetBucketCount(3)
    .SetComment("Example table")
    .Build();

// 创建表
admin.CreateTable(table_path, descriptor, true);

// 获取表信息
fluss::TableInfo table_info;
admin.GetTableInfo(table_path, table_info);
std::cout << "Table ID: " << table_info.table_id << std::endl;
std::cout << "Number of buckets: " << table_info.num_buckets << std::endl;
std::cout << "Has primary key: " << table_info.has_primary_key << std::endl;
std::cout << "Is partitioned: " << table_info.is_partitioned << std::endl;

// 删除表
admin.DropTable(table_path, true);
```

## Schema 构建器选项

```cpp
// 带主键的 Schema
auto pk_schema = fluss::Schema::NewBuilder()
    .AddColumn("id", fluss::DataType::Int())
    .AddColumn("name", fluss::DataType::String())
    .AddColumn("value", fluss::DataType::Double())
    .SetPrimaryKeys({"id"})
    .Build();

// 带分区的表描述符
auto descriptor = fluss::TableDescriptor::NewBuilder()
    .SetSchema(schema)
    .SetPartitionKeys({"date"})
    .SetBucketCount(3)
    .SetBucketKeys({"user_id"})
    .SetProperty("retention_days", "7")
    .SetComment("Sample table")
    .Build();
```

## 分区操作

```cpp
// 创建分区
std::unordered_map<std::string, std::string> partition_spec = {{"region", "US"}};
admin.CreatePartition(table_path, partition_spec, true);

// 列出所有分区
std::vector<fluss::PartitionInfo> partitions;
admin.ListPartitionInfos(table_path, partitions);
for (const auto& p : partitions) {
    std::cout << "Partition: id=" << p.partition_id
              << ", name=" << p.partition_name << std::endl;
}

// 删除分区
admin.DropPartition(table_path, partition_spec, true);
```

## Offset 操作

```cpp
std::vector<int32_t> bucket_ids = {0, 1, 2};

// 查询最早 Offset
std::unordered_map<int32_t, int64_t> earliest_offsets;
admin.ListOffsets(table_path, bucket_ids,
                  fluss::OffsetSpec::Earliest(), earliest_offsets);

// 查询最新 Offset
std::unordered_map<int32_t, int64_t> latest_offsets;
admin.ListOffsets(table_path, bucket_ids,
                  fluss::OffsetSpec::Latest(), latest_offsets);

// 查询特定时间戳对应的 Offset
std::unordered_map<int32_t, int64_t> timestamp_offsets;
admin.ListOffsets(table_path, bucket_ids,
                  fluss::OffsetSpec::Timestamp(timestamp_ms),
                  timestamp_offsets);

// 查询分区 Offset
std::unordered_map<int32_t, int64_t> partition_offsets;
admin.ListPartitionOffsets(table_path, "partition_name",
                           bucket_ids, fluss::OffsetSpec::Latest(),
                           partition_offsets);
```

## 数据湖快照（Lake Snapshot）

> [!NOTE]
>
> 数据湖快照需要在服务端启用[湖集成](https://fluss.apache.org/docs/maintenance/tiered-storage/overview/)（例如 Paimon 或 Iceberg）。否则，`GetLatestLakeSnapshot` 将返回错误。

```cpp
fluss::LakeSnapshot snapshot;
admin.GetLatestLakeSnapshot(table_path, snapshot);
std::cout << "Snapshot ID: " << snapshot.snapshot_id << std::endl;
for (const auto& bucket_offset : snapshot.bucket_offsets) {
    std::cout << "  Table " << bucket_offset.table_id
              << ", Bucket " << bucket_offset.bucket_id
              << ": offset=" << bucket_offset.offset << std::endl;
}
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
