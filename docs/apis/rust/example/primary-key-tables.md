<!-- Source: https://fluss.apache.org/docs/apis/rust/example/primary-key-tables/ -->

# 主键表

主键表（KV 表）支持 upsert（更新插入）、delete（删除）和 lookup（查询）操作。

## 创建主键表

```rust
use fluss::metadata::{DataTypes, Schema, TableDescriptor, TablePath};

let table_descriptor = TableDescriptor::builder()
    .schema(
        Schema::builder()
            .column("id", DataTypes::int())
            .column("name", DataTypes::string())
            .column("age", DataTypes::bigint())
            .primary_key(vec!["id"])?
            .build()?,
    )
    .build()?;

let table_path = TablePath::new("fluss", "users");
admin.create_table(&table_path, &table_descriptor, true).await?;
```

## 更新插入记录（Upsert）

```rust
use fluss::row::{GenericRow, InternalRow};

let table = conn.get_table(&table_path).await?;
let table_upsert = table.new_upsert()?;
let upsert_writer = table_upsert.create_writer()?;

for (id, name, age) in [(1, "Alice", 25i64), (2, "Bob", 30), (3, "Charlie", 35)] {
    let mut row = GenericRow::new(3);
    row.set_field(0, id);
    row.set_field(1, name);
    row.set_field(2, age);
    upsert_writer.upsert(&row)?;
}
upsert_writer.flush().await?;
```

## 更新记录

使用相同的主键执行 upsert 即可更新已有记录。

```rust
let mut row = GenericRow::new(3);
row.set_field(0, 1);        // id（主键）
row.set_field(1, "Alice");
row.set_field(2, 26i64);    // 更新后的 age

upsert_writer.upsert(&row)?;
upsert_writer.flush().await?;
```

## 删除记录

```rust
// 仅需设置主键字段
let mut row = GenericRow::new(3);
row.set_field(0, 2);  // 要删除记录的 id

upsert_writer.delete(&row)?;
upsert_writer.flush().await?;
```

## 部分更新（Partial Updates）

仅更新特定列，同时保留其他列的原有值。

```rust
// 按列索引指定
let partial_upsert = table_upsert.partial_update(Some(vec![0, 2]))?;
let partial_writer = partial_upsert.create_writer()?;

let mut row = GenericRow::new(3);
row.set_field(0, 1);       // id（主键，必填）
row.set_field(2, 27i64);   // age（将被更新）
// name 将保持不变

partial_writer.upsert(&row)?;
partial_writer.flush().await?;

// 按列名指定
let partial_upsert = table_upsert.partial_update_with_column_names(&["id", "age"])?;
let partial_writer = partial_upsert.create_writer()?;
```

## 查询记录（Lookup）

```rust
let mut lookuper = table.new_lookup()?.create_lookuper()?;

let mut key = GenericRow::new(1);
key.set_field(0, 1);  // 要查询的 id

let result = lookuper.lookup(&key).await?;

if let Some(row) = result.get_single_row()? {
    println!(
        "Found: id={}, name={}, age={}",
        row.get_int(0)?,
        row.get_string(1)?,
        row.get_long(2)?
    );
} else {
    println!("Record not found");
}
```

## 将查询结果转换为 Arrow RecordBatch

使用 `to_record_batch()` 可以以 Arrow 格式获取查询结果，例如在与 DataFusion 集成时非常有用。

```rust
let result = lookuper.lookup(&key).await?;
let batch = result.to_record_batch()?;
println!("Rows: {}", batch.num_rows());
```

## 订阅 Changelog（CDC）

每张主键表都会维护其行级变更的 Changelog。使用记录模式的 `LogScanner`——与[日志表](https://fluss.apache.org/docs/apis/rust/example/log-tables/)相同的 API——即可流式消费 CDC 事件。每条 `ScanRecord` 都携带一个 `ChangeType`：

- `+I` — 插入了一个新键
- `-U` / `+U` — 更新键时的旧镜像和新镜像
- `-D` — 删除了一个键（记录携带旧行数据）

```rust
use fluss::client::EARLIEST_OFFSET;
use std::time::Duration;

let table = conn.get_table(&table_path).await?;
let log_scanner = table.new_scan().create_log_scanner()?;

// 从 Changelog 起始位置订阅每个分桶
let num_buckets = table.get_table_info().get_num_buckets();
for bucket in 0..num_buckets {
    log_scanner.subscribe(bucket, EARLIEST_OFFSET).await?;
}

loop {
    let records = log_scanner.poll(Duration::from_secs(1)).await?;
    for record in records {
        let row = record.row();
        println!(
            "{} id={} name={}",
            record.change_type().short_string(), // +I / -U / +U / -D
            row.get_int(0)?,
            row.get_string(1)?,
        );
    }
}
```

在默认的 Changelog 模式（`'table.changelog.image' = 'FULL'`）下，更新键会发出 `-U`/`+U` 对，删除键会发出 `-D`；而 `WAL` 模式在更新时仅发出 `+U`。如需从之前提交的位置而非起始位置恢复消费，请在 `subscribe` 时传入特定偏移量，而不是 `EARLIEST_OFFSET`。

## 前缀查询（Prefix Lookup）

要获取共享相同主键前缀的所有行（通过选择作为主键严格前缀的分桶键），请参阅[前缀查询](https://fluss.apache.org/docs/apis/rust/example/prefix-lookup/)。

## Limit 扫描

如需在不提供键的情况下读取某个分桶当前状态下的最多 `n` 行，请使用批量扫描器（batch scanner）。服务端会以 Arrow 批次形式返回去重后的当前行，非常适合数据预览或作为 DataFusion 数据源。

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
