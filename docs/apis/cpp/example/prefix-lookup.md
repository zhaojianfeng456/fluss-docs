<!-- Source: https://fluss.apache.org/docs/apis/cpp/example/prefix-lookup/ -->

# 前缀查询（Prefix Lookup）

前缀查询返回主键以给定前缀开头的所有行。通过选择**作为主键严格前缀的分桶键（bucket key）**来启用该功能——共享相同分桶键前缀的行会落入同一个分桶中，因此一次分桶查询即可返回所有匹配行。

## 表要求

- 表必须包含主键。
- 分桶键必须是主键的严格前缀（对于分区表，则是主键中*非分区*部分的严格前缀）。
- 分桶键不能等于完整主键——那属于普通主键查询；请改用 [`Lookuper`](https://fluss.apache.org/docs/apis/cpp/example/primary-key-tables/#looking-up-records)。
- 传递给 `NewPrefixLookup()` 的列必须等于 `partition_keys ++ bucket_key`（如果是分区表，需按此顺序）。

`NewPrefixLookup()` 会校验这些规则，如果违反规则则返回非 `Ok` 的 `Result`（且 `error_code == ErrorCode::CLIENT_ERROR`）并描述具体原因。

## 非分区表

选择一个分桶键为主键前缀的 Schema：

```cpp
auto schema = fluss::Schema::NewBuilder()
    .AddColumn("user_id", fluss::DataType::Int())
    .AddColumn("session_id", fluss::DataType::String())
    .AddColumn("event_seq", fluss::DataType::BigInt())
    .AddColumn("event_data", fluss::DataType::String())
    .SetPrimaryKeys({"user_id", "session_id", "event_seq"})
    .Build();

// 分桶键 (user_id, session_id) 是主键的前缀。
auto descriptor = fluss::TableDescriptor::NewBuilder()
    .SetSchema(schema)
    .SetBucketKeys({"user_id", "session_id"})
    .SetBucketCount(3)
    .Build();

fluss::TablePath table_path("fluss", "sessions");
admin.CreateTable(table_path, descriptor, true);
```

使用前缀列创建查询器，然后调用 `PrefixLookup`：

```cpp
fluss::Table table;
conn.GetTable(table_path, table);

fluss::PrefixLookuper prefix_lookuper;
table.NewPrefixLookup({"user_id", "session_id"}, prefix_lookuper);

auto prefix = table.NewRow();
prefix.Set("user_id", 1);
prefix.Set("session_id", "sess-a");

fluss::PrefixLookupResult result;
prefix_lookuper.PrefixLookup(prefix, result);

for (size_t i = 0; i < result.Size(); ++i) {
    auto row = result.GetRow(i);
    std::cout << "seq=" << row.GetInt64("event_seq")
              << ", data=" << row.GetString("event_data") << std::endl;
}
```

与主键查询（通过 `LookupResult::Found()` 返回单行）不同，前缀查询通过 `Size()` / `GetRow(i)` 按主键顺序返回零行或多行。

每个 `GetRow(i)` 都是一个 `PrefixRowView`，提供与扫描 `RowView` 相同的 getter：按索引或列名读取标量列，通过 `GetValue(...)` 读取复杂列（`ARRAY` / `MAP` / `ROW`）——参见[读取复杂列](https://fluss.apache.org/docs/apis/cpp/data-types/#reading-complex-columns-array--map--row)。

## 分区表

在分区表上，评估分桶前缀规则前会先从主键中剥离分区列。但查询键仍必须携带分区值，以便客户端将请求路由到正确的分区——因此传递给 `NewPrefixLookup()` 的列为 `partition_keys ++ bucket_key`。

```cpp
auto schema = fluss::Schema::NewBuilder()
    .AddColumn("region", fluss::DataType::String())
    .AddColumn("user_id", fluss::DataType::Int())
    .AddColumn("session_id", fluss::DataType::String())
    .AddColumn("event_seq", fluss::DataType::BigInt())
    .AddColumn("event_data", fluss::DataType::String())
    .SetPrimaryKeys({"region", "user_id", "session_id", "event_seq"})
    .Build();

auto descriptor = fluss::TableDescriptor::NewBuilder()
    .SetSchema(schema)
    .SetPartitionKeys({"region"})
    // 分桶键 (user_id, session_id) 是主键去除分区列后的前缀。
    .SetBucketKeys({"user_id", "session_id"})
    .SetBucketCount(3)
    .Build();
```

```cpp
fluss::PrefixLookuper prefix_lookuper;
// 查询列 = 分区键 ++ 分桶键
table.NewPrefixLookup({"region", "user_id", "session_id"}, prefix_lookuper);

auto prefix = table.NewRow();
prefix.Set("region", "US");          // 分区列
prefix.Set("user_id", 1);
prefix.Set("session_id", "sess-a");

fluss::PrefixLookupResult result;
prefix_lookuper.PrefixLookup(prefix, result);

for (size_t i = 0; i < result.Size(); ++i) {
    auto row = result.GetRow(i);
    std::cout << "seq=" << row.GetInt64("event_seq")
              << ", data=" << row.GetString("event_data") << std::endl;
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
