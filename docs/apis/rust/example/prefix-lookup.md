<!-- Source: https://fluss.apache.org/docs/apis/rust/example/prefix-lookup/ -->

# 前缀查询（Prefix Lookup）

前缀查询会返回主键以给定前缀开头的所有行。通过选择**作为主键严格前缀的分桶键**即可启用该功能——共享相同分桶键前缀的行会落入同一个分桶，因此一次分桶查询即可返回所有匹配行。

## 表要求

- 表必须具有主键。
- 分桶键必须是主键的严格前缀（对于分区表，则是主键中*非分区部分*的严格前缀）。
- 分桶键不能等于完整主键——那是普通的主键查询，请改用 [`Lookuper`](https://fluss.apache.org/docs/apis/rust/example/primary-key-tables/#looking-up-records)。
- 传递给客户端的 `lookup_by` 列必须等于 `partition_keys ++ bucket_key`（如果是分区表，需按此顺序）。

`create_lookuper()` 会校验这些规则，如果不匹配则返回 `Err(Error::IllegalArgument { .. })` 并附带描述违规原因的消息。

## 非分区表

定义一个分桶键为主键前缀的 Schema：

```rust
use fluss::metadata::{DataTypes, Schema, TableDescriptor, TablePath};

let table_descriptor = TableDescriptor::builder()
    .schema(
        Schema::builder()
            .column("user_id", DataTypes::int())
            .column("session_id", DataTypes::string())
            .column("event_seq", DataTypes::bigint())
            .column("event_data", DataTypes::string())
            .primary_key(vec!["user_id", "session_id", "event_seq"])?
            .build()?,
    )
    // 分桶键 (user_id, session_id) 是主键的前缀。
    .distributed_by(Some(3), vec!["user_id".to_string(), "session_id".to_string()])
    .build()?;
```

使用 `lookup_by(columns)` 指定前缀列来创建 lookuper，然后调用 `lookup(prefix_row)`：

```rust
use fluss::row::{GenericRow, InternalRow};

let mut prefix_lookuper = table
    .new_lookup()?
    .lookup_by(vec!["user_id".to_string(), "session_id".to_string()])
    .create_lookuper()?;

let mut prefix = GenericRow::new(2);
prefix.set_field(0, 1);                // user_id
prefix.set_field(1, "sess-a");         // session_id

let result = prefix_lookuper.lookup(&prefix).await?;
for row in result.get_rows()? {
    println!(
        "seq={}, data={}",
        row.get_long(2)?,
        row.get_string(3)?,
    );
}
```

与主键查询（使用 `get_single_row()`）不同，前缀查询通过 `get_rows()` 返回零行或多行。

## 分区表

在分区表上，评估分桶前缀规则前会先从主键中剔除分区列。不过，查询键仍然必须携带分区值，以便客户端将请求路由到正确的分区——因此 `lookup_by` 列为 `partition_keys ++ bucket_key`。

```rust
let table_descriptor = TableDescriptor::builder()
    .schema(
        Schema::builder()
            .column("region", DataTypes::string())
            .column("user_id", DataTypes::int())
            .column("session_id", DataTypes::string())
            .column("event_seq", DataTypes::bigint())
            .column("event_data", DataTypes::string())
            .primary_key(vec!["region", "user_id", "session_id", "event_seq"])?
            .build()?,
    )
    .partitioned_by(vec!["region"])
    // 分桶键 (user_id, session_id) 是主键剔除分区列后的前缀。
    .distributed_by(Some(3), vec!["user_id".to_string(), "session_id".to_string()])
    .build()?;
```

```rust
let mut prefix_lookuper = table
    .new_lookup()?
    .lookup_by(vec![
        "region".to_string(),
        "user_id".to_string(),
        "session_id".to_string(),
    ])
    .create_lookuper()?;

let mut prefix = GenericRow::new(3);
prefix.set_field(0, "US");             // region（分区列）
prefix.set_field(1, 1);                // user_id
prefix.set_field(2, "sess-a");         // session_id

let result = prefix_lookuper.lookup(&prefix).await?;
for row in result.get_rows()? {
    println!(
        "seq={}, data={}",
        row.get_long(3)?,
        row.get_string(4)?,
    );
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
