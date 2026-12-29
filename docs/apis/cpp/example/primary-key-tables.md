<!-- Source: https://fluss.apache.org/docs/apis/cpp/example/primary-key-tables/ -->

# 主键表

主键表（KV 表）支持 upsert、删除（delete）和点查（lookup）操作。

## 创建主键表

```cpp
auto schema = fluss::Schema::NewBuilder()
    .AddColumn("id", fluss::DataType::Int())
    .AddColumn("name", fluss::DataType::String())
    .AddColumn("age", fluss::DataType::BigInt())
    .SetPrimaryKeys({"id"})
    .Build();

auto descriptor = fluss::TableDescriptor::NewBuilder()
    .SetSchema(schema)
    .SetBucketCount(3)
    .Build();

fluss::TablePath table_path("fluss", "users");
admin.CreateTable(table_path, descriptor, true);
```

## Upsert 记录

```cpp
fluss::Table table;
conn.GetTable(table_path, table);

fluss::UpsertWriter upsert_writer;
table.NewUpsert().CreateWriter(upsert_writer);

// 即发即忘（Fire-and-forget）模式 upsert
{
    auto row = table.NewRow();
    row.Set("id", 1);
    row.Set("name", "Alice");
    row.Set("age", static_cast<int64_t>(25));
    upsert_writer.Upsert(row);
}
{
    auto row = table.NewRow();
    row.Set("id", 2);
    row.Set("name", "Bob");
    row.Set("age", static_cast<int64_t>(30));
    upsert_writer.Upsert(row);
}
upsert_writer.Flush();

// 单条记录确认模式
{
    auto row = table.NewRow();
    row.Set("id", 3);
    row.Set("name", "Charlie");
    row.Set("age", static_cast<int64_t>(35));
    fluss::WriteResult wr;
    upsert_writer.Upsert(row, wr);
    wr.Wait();
}
```

## 更新记录

使用相同主键执行 upsert 即可更新现有记录。

```cpp
auto row = table.NewRow();
row.Set("id", 1);
row.Set("name", "Alice Updated");
row.Set("age", static_cast<int64_t>(26));
fluss::WriteResult wr;
upsert_writer.Upsert(row, wr);
wr.Wait();
```

## 删除记录

```cpp
auto pk_row = table.NewRow();
pk_row.Set("id", 2);
fluss::WriteResult wr;
upsert_writer.Delete(pk_row, wr);
wr.Wait();
```

## 部分列更新（Partial Updates）

仅更新特定列，同时保留其他列的值。

```cpp
// 按列名指定
fluss::UpsertWriter partial_writer;
table.NewUpsert()
    .PartialUpdateByName({"id", "age"})
    .CreateWriter(partial_writer);

auto row = table.NewRow();
row.Set("id", 1);
row.Set("age", static_cast<int64_t>(27));
fluss::WriteResult wr;
partial_writer.Upsert(row, wr);
wr.Wait();

// 按列索引指定
fluss::UpsertWriter partial_writer_idx;
table.NewUpsert()
    .PartialUpdateByIndex({0, 2})
    .CreateWriter(partial_writer_idx);
```

## 查询记录（Lookup）

```cpp
fluss::Lookuper lookuper;
table.NewLookup().CreateLookuper(lookuper);

auto pk_row = table.NewRow();
pk_row.Set("id", 1);

fluss::LookupResult result;
lookuper.Lookup(pk_row, result);

if (result.Found()) {
    std::cout << "Found: name=" << result.GetString(1)
              << ", age=" << result.GetInt64(2) << std::endl;
} else {
    std::cout << "Not found" << std::endl;
}
```

## 订阅 Changelog（CDC）

每张主键表都会维护其行级变更的 Changelog。使用记录模式的 `LogScanner`（与[日志表](https://fluss.apache.org/docs/apis/cpp/example/log-tables/)使用相同的 API）即可流式读取 CDC 事件。每条 `ScanRecord` 都携带一个 `change_type`：`+I`（插入）、`-U` / `+U`（更新的旧镜像与新镜像）以及 `-D`（删除，携带旧行数据）。

```cpp
fluss::LogScanner log_scanner;
table.NewScan().CreateLogScanner(log_scanner);

// 从 Changelog 起始位置订阅每个分桶。
int32_t num_buckets = table.GetTableInfo().num_buckets;
for (int32_t bucket_id = 0; bucket_id < num_buckets; ++bucket_id) {
    log_scanner.Subscribe(bucket_id, fluss::EARLIEST_OFFSET);
}

while (true) {
    fluss::ScanRecords records;
    log_scanner.Poll(3000, records);
    if (records.IsEmpty()) {
        break;  // 已追赶至 Changelog 末尾
    }
    for (auto rec : records) {
        // rec.change_type 为 +I / -U / +U / -D（参见 API 参考中的 ChangeTypeShortString）
        std::cout << ChangeTypeShortString(rec.change_type) << " " << rec.row.GetInt32(0) << " "
                  << rec.row.GetString(1) << std::endl;
    }
}
```

在默认 Changelog 模式（`'table.changelog.image' = 'FULL'`）下，更新键会发出 `-U`/`+U` 对，删除键会发出 `-D`；`WAL` 模式在更新时仅发出 `+U`。如需从已提交的位置而非起始位置恢复，请在 `Subscribe` 时指定具体的 Offset。

## 限制扫描（Limit Scan）

如需在不提供主键的情况下读取某个分桶当前状态的最多 `n` 行数据，请使用批量扫描器（batch scanner）。服务端会以 Arrow 批次形式返回去重后的当前行，便于预览或分析。

```cpp
int64_t table_id = table.GetTableInfo().table_id;
fluss::TableBucket bucket{table_id, 0};

fluss::BatchScanner scanner;
table.NewScan().Limit(10).CreateBucketBatchScanner(bucket, scanner);

fluss::ArrowRecordBatches batches;
scanner.CollectAllBatches(batches);
```

该限制按分桶生效；如需覆盖多分桶表，请扫描每个分桶。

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
