<!-- Source: https://fluss.apache.org/docs/apis/rust/example/admin-operations/ -->

# 管理操作（Admin Operations）

## 获取 Admin 接口

```rust
let admin = conn.get_admin()?;
```

## 数据库操作

```rust
// 创建数据库
admin.create_database("my_database", None, true).await?;

// 列出所有数据库
let databases = admin.list_databases().await?;
println!("Databases: {:?}", databases);

// 检查数据库是否存在
let exists = admin.database_exists("my_database").await?;

// 获取数据库信息
let db_info = admin.get_database_info("my_database").await?;

// 删除数据库
admin.drop_database("my_database", true, false).await?;
```

## 表操作

```rust
use fluss::metadata::{DataTypes, Schema, TableDescriptor, TablePath};

let table_descriptor = TableDescriptor::builder()
    .schema(
        Schema::builder()
            .column("id", DataTypes::int())
            .column("name", DataTypes::string())
            .column("amount", DataTypes::bigint())
            .build()?,
    )
    .build()?;

let table_path = TablePath::new("my_database", "my_table");

// 创建表
admin.create_table(&table_path, &table_descriptor, true).await?;

// 获取表信息
let table_info = admin.get_table_info(&table_path).await?;
println!("Table: {}", table_info);

// 列出数据库中的所有表
let tables = admin.list_tables("my_database").await?;

// 检查表是否存在
let exists = admin.table_exists(&table_path).await?;

// 删除表
admin.drop_table(&table_path, true).await?;
```

## 分区操作

```rust
use fluss::metadata::PartitionSpec;
use std::collections::HashMap;

// 列出所有分区
let partitions = admin.list_partition_infos(&table_path).await?;

// 列出匹配指定条件的分区
let mut filter = HashMap::new();
filter.insert("year", "2024");
let spec = PartitionSpec::new(filter);
let partitions = admin.list_partition_infos_with_spec(&table_path, Some(&spec)).await?;

// 创建分区
admin.create_partition(&table_path, &spec, true).await?;

// 删除分区
admin.drop_partition(&table_path, &spec, true).await?;
```

## 偏移量操作

```rust
use fluss::rpc::message::OffsetSpec;

let bucket_ids = vec![0, 1, 2];

// 获取最早偏移量
let earliest = admin.list_offsets(&table_path, &bucket_ids, OffsetSpec::Earliest).await?;

// 获取最新偏移量
let latest = admin.list_offsets(&table_path, &bucket_ids, OffsetSpec::Latest).await?;

// 获取特定时间戳对应的偏移量
let timestamp_ms = 1704067200000; // 2024-01-01 00:00:00 UTC
let offsets = admin.list_offsets(
    &table_path, &bucket_ids, OffsetSpec::Timestamp(timestamp_ms),
).await?;

// 获取特定分区的偏移量
let partition_offsets = admin.list_partition_offsets(
    &table_path, "partition_name", &bucket_ids, OffsetSpec::Latest,
).await?;
```

## 数据湖快照（Lake Snapshot）

> [!NOTE]
>
> 数据湖快照需要在服务端启用[数据湖集成](https://fluss.apache.org/docs/maintenance/tiered-storage/overview/)（例如 Paimon 或 Iceberg）。如果未启用，`get_latest_lake_snapshot` 将返回错误。

```rust
let snapshot = admin.get_latest_lake_snapshot(&table_path).await?;
println!("Snapshot ID: {}", snapshot.snapshot_id);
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
