<!-- Source: https://fluss.apache.org/docs/apis/rust/example/log-tables/ -->

# 日志表

日志表是没有主键的仅追加表，适用于事件流场景。

## 创建日志表

```rust
use fluss::metadata::{DataTypes, Schema, TableDescriptor, TablePath};

let table_descriptor = TableDescriptor::builder()
    .schema(
        Schema::builder()
            .column("event_id", DataTypes::int())
            .column("event_type", DataTypes::string())
            .column("timestamp", DataTypes::bigint())
            .build()?,
    )
    .build()?;

let table_path = TablePath::new("fluss", "events");
admin.create_table(&table_path, &table_descriptor, true).await?;
```

## 写入日志表

```rust
use fluss::row::{GenericRow, InternalRow};

let table = conn.get_table(&table_path).await?;
let append_writer = table.new_append()?.create_writer()?;

let mut row = GenericRow::new(3);
row.set_field(0, 1);                    // event_id
row.set_field(1, "user_login");         // event_type
row.set_field(2, 1704067200000i64);     // timestamp

append_writer.append(&row)?;
append_writer.flush().await?;
```

写入操作采用**即发即忘（fire-and-forget）**模式以实现高效批处理。每次调用都会将写入加入队列并立即返回 `WriteResultFuture`。调用 `flush()` 可确保所有排队中的写入都已发送到服务端。

如需逐条记录确认：

```rust
append_writer.append(&row)?.await?;
```

## 读取日志表

```rust
use std::time::Duration;

let table = conn.get_table(&table_path).await?;
let log_scanner = table.new_scan().create_log_scanner()?;

// 从偏移量 0 开始订阅分桶 0
log_scanner.subscribe(0, 0).await?;

// 轮询记录
let records = log_scanner.poll(Duration::from_secs(10)).await?;

// 按分桶访问
for (bucket, bucket_records) in records.records_by_buckets() {
    println!("Bucket {}: {} records", bucket.bucket_id(), bucket_records.len());
    for record in bucket_records {
        let row = record.row();
        println!(
            "  event_id={}, event_type={} @ offset={}",
            row.get_int(0)?,
            row.get_string(1)?,
            record.offset()
        );
    }
}

// 或者扁平化迭代（会消费 ScanRecords）
for record in records {
    let row = record.row();
    println!(
        "event_id={}, event_type={}, timestamp={} @ offset={}",
        row.get_int(0)?,
        row.get_string(1)?,
        row.get_long(2)?,
        record.offset()
    );
}
```

**从特殊偏移量订阅：**

```rust
use fluss::client::EARLIEST_OFFSET;

log_scanner.subscribe(0, EARLIEST_OFFSET).await?;  // 从最早偏移量开始
log_scanner.subscribe(0, 42).await?;                // 从指定偏移量开始
```

**从最新偏移量订阅（仅读取新记录）：**

要仅读取新记录，请先通过 `list_offsets` 获取当前最新偏移量，然后从该偏移量开始订阅：

```rust
use fluss::rpc::message::OffsetSpec;

let admin = conn.get_admin()?;
let offsets = admin.list_offsets(&table_path, &[0], OffsetSpec::Latest).await?;
let latest = offsets[&0];
log_scanner.subscribe(0, latest).await?;
```

**订阅所有分桶：**

```rust
let num_buckets = table.get_table_info().get_num_buckets();
for bucket_id in 0..num_buckets {
    log_scanner.subscribe(bucket_id, 0).await?;
}
```

**一次订阅多个分桶：**

```rust
use std::collections::HashMap;

let mut bucket_offsets = HashMap::new();
bucket_offsets.insert(0, 0i64);
bucket_offsets.insert(1, 100i64);
log_scanner.subscribe_buckets(&bucket_offsets).await?;
```

**取消订阅分桶：**

```rust
// 非分区表
log_scanner.unsubscribe(bucket_id).await?;

// 分区表
log_scanner.unsubscribe_partition(partition_id, bucket_id).await?;
```

## 列裁剪（Column Projection）

```rust
// 按列索引裁剪
let scanner = table.new_scan().project(&[0, 2])?.create_log_scanner()?;

// 按列名裁剪
let scanner = table.new_scan()
    .project_by_name(&["event_id", "timestamp"])?
    .create_log_scanner()?;
```

## Limit 扫描

如需从单个分桶有界读取最多 `n` 行，请使用批量扫描器（batch scanner）而非订阅模式。它仅发起一次请求；使用 `next_batch` 轮询直至返回 `None`。

```rust
let bucket = TableBucket::new(table.get_table_info().table_id, 0);
let mut scanner = table.new_scan().limit(10)?.create_bucket_batch_scanner(bucket)?;

while let Some(batch) = scanner.next_batch().await? {
    println!("rows: {}", batch.batch().num_rows());
}
```

Limit 是按分桶生效的；对于多分桶表，需要扫描每个分桶以覆盖整张表。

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
