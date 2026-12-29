<!-- Source: https://fluss.apache.org/docs/apis/cpp/data-types/ -->

# 数据类型

## Schema 数据类型

| DataType | 说明 |
| --- | --- |
| `DataType::Boolean()` | 布尔值 |
| `DataType::TinyInt()` | 8 位有符号整数 |
| `DataType::SmallInt()` | 16 位有符号整数 |
| `DataType::Int()` | 32 位有符号整数 |
| `DataType::BigInt()` | 64 位有符号整数 |
| `DataType::Float()` | 32 位浮点数 |
| `DataType::Double()` | 64 位浮点数 |
| `DataType::String()` | UTF-8 字符串 |
| `DataType::Bytes()` | 二进制数据 |
| `DataType::Date()` | 日期（自纪元起的天数） |
| `DataType::Time()` | 时间（自午夜起的毫秒数） |
| `DataType::Timestamp()` | 不带时区的时间戳（默认精度 6，微秒） |
| `DataType::TimestampLtz()` | 带时区的时间戳（默认精度 6，微秒） |
| `DataType::Decimal(p, s)` | 指定精度和标度的十进制数 |
| `DataType::Array(element)` | 指定元素类型的数组（支持嵌套） |
| `DataType::Map(key, value)` | 指定键值类型的映射（键或值本身均可为复杂类型） |
| `DataType::Row({{name, type}, ...})` | 由命名字段组成的行（结构体，字段类型可为复杂类型） |

`MAP` / `ROW` 列（以及嵌套它们的数组）可按任意深度组合——参见[声明 MAP 和 ROW 列](#声明-map-和-row-列)。

## 可空性（Nullability）

所有 DataType 默认均为可空（nullable）。使用 `.NotNull()` 可创建 `NOT NULL` 类型：

```cpp
auto schema = fluss::Schema::NewBuilder()
    .AddColumn("id", fluss::DataType::Int().NotNull())
    .AddColumn("name", fluss::DataType::String())          // 默认可空
    .Build();
```

无论 `DataType` 如何设置，主键列都会自动强制为 `NOT NULL`。

对于嵌套类型，每一层数组以及叶子元素的可空性都会被保留：

```cpp
auto schema = fluss::Schema::NewBuilder()
    .AddColumn("tags", fluss::DataType::Array(fluss::DataType::String().NotNull()))
    .AddColumn("ids", fluss::DataType::Array(fluss::DataType::Int()).NotNull())
    .AddColumn("nested", fluss::DataType::Array(
        fluss::DataType::Array(fluss::DataType::Int()).NotNull()))
    .Build();
// "tags":   ARRAY<STRING NOT NULL>         (外层可空，元素 NOT NULL)
// "ids":    ARRAY<INT> NOT NULL            (外层 NOT NULL，元素可空)
// "nested": ARRAY<ARRAY<INT> NOT NULL>     (外层可空，内层数组 NOT NULL)
```

您可以在运行时查询可空性：

```cpp
auto info = table.GetTableInfo();
bool is_nullable = info.schema.columns[0].data_type.nullable();
```

## 写入 Arrow 批次

您提供的批次（batch）必须包含表的全部列，且列名与顺序均须与表保持一致。这同样适用于 `ROW` 列的字段。任何不匹配都会被拒绝，并返回指明相应列名的错误。

列类型也必须与表一致，因为 `AppendArrowBatch` 会按原样写入您的缓冲区，而读取器会按表的 Schema 对其解码——如果将 `timestamp[ns]` 列写入 `TIMESTAMP(3)` 列，读出时会被当作毫秒解析。仅在存储方式上不同但表示相同值的类型会自动为您转换：`large_utf8`、`large_binary`、`large_list`、视图（view）类型以及字典编码。任何会导致值发生变化的差异（例如不同的 `TIMESTAMP` 单位或 `DECIMAL` 标度）都会被拒绝。

`GetArrowSchema` 返回表所期望的 Schema。直接基于该 Schema 构建批次可完全避免转换开销：

```cpp
std::shared_ptr<arrow::Schema> expected;
auto result = table.GetArrowSchema(expected);
```

您的 Schema 上的 nullable 标志无需与表完全一致——实际的空值会针对表的 `NOT NULL` 列单独校验。

## 声明 MAP 和 ROW 列

`MAP<K,V>` 和 `ROW<...>` 列可通过 `DataType::Map` 和 `DataType::Row` 工厂方法声明，并可像其他类型一样任意深度组合：

```cpp
auto schema = fluss::Schema::NewBuilder()
    .AddColumn("id", fluss::DataType::Int())
    .AddColumn("attrs", fluss::DataType::Map(fluss::DataType::String(),
                                             fluss::DataType::Int()))
    .AddColumn("profile", fluss::DataType::Row({
        {"seq",   fluss::DataType::Int()},
        {"label", fluss::DataType::String()},
    }))
    // 任意嵌套，例如 array<row<seq: int, attrs: map<string,int>>>：
    .AddColumn("events", fluss::DataType::Array(fluss::DataType::Row({
        {"seq",   fluss::DataType::Int()},
        {"attrs", fluss::DataType::Map(fluss::DataType::String(), fluss::DataType::Int())},
    })))
    .SetPrimaryKeys({"id"})
    .Build();
```

> [!NOTE]
>
> 如果您已有 `arrow::Schema`，可以直接通过 `fluss::Schema::FromArrow(arrow_schema, /*primary_keys=*/{"id"})` 传入。两者是等价的——上述原生工厂方法在内部会转换为相同的 Arrow 类型，而无需在您的代码中引入 Arrow 依赖。

## GenericRow Setter 方法

`SetInt32` 用于 `TinyInt`、`SmallInt` 和 `Int` 列。对于 `TinyInt` 和 `SmallInt`，写入时会校验取值范围——如果超出该列范围（例如 `TinyInt` 为 [-128, 127]，`SmallInt` 为 [-32768, 32767]），将返回错误。

```cpp
fluss::GenericRow row;
row.SetNull(0);
row.SetBool(1, true);
row.SetInt32(2, 42);
row.SetInt64(3, 1234567890L);
row.SetFloat32(4, 3.14f);
row.SetFloat64(5, 2.71828);
row.SetString(6, "hello");
row.SetBytes(7, {0x01, 0x02, 0x03});
```

### Array 列

数组值通过 `ArrayWriter` 逐个元素构建，然后通过 `SetArray` 附加到行中：

```cpp
fluss::ArrayWriter aw(3, fluss::DataType::Int());
aw.SetInt32(0, 10);
aw.SetInt32(1, 20);
aw.SetNull(2);
row.SetArray(8, std::move(aw));
```

对于嵌套数组（例如 `ARRAY<ARRAY<INT>>`），请先构建内层数组：

```cpp
fluss::ArrayWriter inner(2, fluss::DataType::Int());
inner.SetInt32(0, 1);
inner.SetInt32(1, 2);

fluss::ArrayWriter outer(1, fluss::DataType::Array(fluss::DataType::Int()));
outer.SetArray(0, std::move(inner));
row.SetArray(9, std::move(outer));
```

### Map 列

Map 值通过 `MapWriter` 构建：先暂存每个条目的键和值，然后调用 `Commit()`。键不能为 null；未设置的值默认为 null。

```cpp
fluss::MapWriter mw(2, fluss::DataType::String(), fluss::DataType::Int());
mw.SetKeyString("a"); mw.SetValueInt32(1); mw.Commit();
mw.SetKeyString("b"); mw.SetValueNull();  mw.Commit();
row.SetMap(10, std::move(mw));
```

当键或值本身为 `ROW` / `MAP` / `ARRAY` 时，原生传入复合类型并使用复合 setter（`SetValueRow` / `SetValueMap` / `SetValueArray`）暂存值：

```cpp
fluss::MapWriter mr(1, fluss::DataType::String(),
                    fluss::DataType::Row({{"seq", fluss::DataType::Int()}}));
mr.SetKeyString("k");
fluss::GenericRow v(1); v.SetInt32(0, 7);
mr.SetValueRow(std::move(v));
mr.Commit();
row.SetMap(11, std::move(mr));
```

### Row 列

`ROW` 值是一个嵌套的无 Schema `GenericRow`，通过 `SetRow` 附加：

```cpp
fluss::GenericRow nested(2);
nested.SetInt32(0, 7);
nested.SetString(1, "seven");
row.SetRow(12, std::move(nested));
```

## 基于列名的 Setter

使用 `table.NewRow()` 时，可以按列名设置字段。Setter 会根据 Schema 自动路由到正确的类型：

```cpp
auto row = table.NewRow();
row.Set("user_id", 1);
row.Set("name", "Alice");
row.Set("score", 95.5f);
row.Set("balance", "1234.56");   // 以字符串形式表示 decimal
row.Set("birth_date", fluss::Date::FromYMD(1990, 3, 15));
row.Set("login_time", fluss::Time::FromHMS(9, 30, 0));
row.Set("created_at", fluss::Timestamp::FromMillis(1700000000000));
row.Set("nickname", nullptr);    // 设为 null
```

## 读取字段值

字段值通过 `RowView`（来自扫描结果）和 `LookupResult`（来自查询结果）读取，而不是通过 `GenericRow`。两者提供相同的 getter 接口，并对字符串和字节数据提供零拷贝访问。

`ScanRecord` 是值类型——可以通过引用计数自由复制、存储并在多次 `Poll()` 调用之间累积。

> [!NOTE]
>
> `GetString()` 返回借用自底层数据的 `std::string_view`。只要引用同一轮询结果的任意 `ScanRecord` 仍存活，该 `string_view` 就有效。如果需要在所有记录销毁后继续使用该值，请复制到 `std::string`。

```cpp
// ScanRecord 是值类型——可以安全存储和累积：
std::vector<fluss::ScanRecord> all_records;
fluss::ScanRecords records;
scanner.Poll(5000, records);
for (const auto& rec : records) {
    all_records.push_back(rec);                    // 安全！采用引用计数
    auto name = rec.row.GetString(0);              // 零拷贝 string_view
    auto owned = std::string(rec.row.GetString(0)); // 需要时显式拷贝
}

// 错误示例——所有引用该数据的记录销毁后，string_view 将悬空：
std::string_view dangling;
{
    fluss::ScanRecords records;
    scanner.Poll(5000, records);
    dangling = records[0].row.GetString(0);
}
// 此处使用 dangling 属于未定义行为——没有任何 ScanRecord 保持数据存活！
```

### 从扫描结果读取（RowView）

```cpp
for (const auto& rec : records) {
    auto name = rec.row.GetString(1);          // 零拷贝 string_view
    float score = rec.row.GetFloat32(3);
    auto balance = rec.row.GetDecimalString(4); // std::string（已拥有所有权）
    fluss::Date date = rec.row.GetDate(5);
    fluss::Time time = rec.row.GetTime(6);
    fluss::Timestamp ts = rec.row.GetTimestamp(7);
}
```

### 从查询结果读取（LookupResult）

```cpp
fluss::LookupResult result;
lookuper.Lookup(pk_row, result);
if (result.Found()) {
    auto name = result.GetString(1);  // 零拷贝 string_view
    int64_t age = result.GetInt64(2);
}
```

### 读取复杂列（ARRAY / MAP / ROW）

复杂列通过 `GetValue(idx)` / `GetValue(name)` 返回的单一递归 `Value` 句柄读取。使用 `At` / `KeyAt` / `ValueAt` / `Field` **遍历**结构（每个方法都返回一个子 `Value`）；使用 `Get*()` 方法**读取**叶子值（由于句柄已指向单个值，无需传入索引）：

```cpp
// ARRAY<INT>
auto arr = rec.row.GetValue("ids");
for (size_t i = 0; i < arr.Size(); i++) {
    if (!arr.At(i).IsNull()) {
        int32_t v = arr.At(i).GetInt32();
    }
}

// MAP<STRING, INT> — 按位置寻址条目
auto m = rec.row.GetValue("attrs");
for (size_t i = 0; i < m.Size(); i++) {
    auto key = m.KeyAt(i).GetString();
    if (!m.ValueAt(i).IsNull()) {
        int32_t v = m.ValueAt(i).GetInt32();
    }
}

// ROW<seq: INT, label: STRING> — 按索引或名称访问字段
auto r = rec.row.GetValue("profile");
int32_t seq = r.Field(0).GetInt32();
auto label = r.Field("label").GetString();

// 嵌套访问只需链式遍历，叶子节点同样使用 Get* 读取：
auto rows = rec.row.GetValue("arr_of_rows");   // ARRAY<ROW<...>>
int32_t first_seq = rows.At(0).Field("seq").GetInt32();
```

`GetValue` 在 `RowView`（扫描）、`LookupResult` 和 `PrefixRowView` 上的行为完全一致。对 null 值或类型不匹配的值调用带类型的 `Get*()` 将抛出异常。

## TypeId 枚举

`TinyInt` 和 `SmallInt` 值在读取时会提升（widen）为 `int32_t`。

| TypeId | C++ 类型 | Getter |
| --- | --- | --- |
| `Boolean` | `bool` | `GetBool(idx)` |
| `TinyInt` | `int32_t` | `GetInt32(idx)` |
| `SmallInt` | `int32_t` | `GetInt32(idx)` |
| `Int` | `int32_t` | `GetInt32(idx)` |
| `BigInt` | `int64_t` | `GetInt64(idx)` |
| `Float` | `float` | `GetFloat32(idx)` |
| `Double` | `double` | `GetFloat64(idx)` |
| `String` | `std::string_view` | `GetString(idx)` |
| `Bytes` | `std::pair<const uint8_t*, size_t>` | `GetBytes(idx)` |
| `Date` | `Date` | `GetDate(idx)` |
| `Time` | `Time` | `GetTime(idx)` |
| `Timestamp` | `Timestamp` | `GetTimestamp(idx)` |
| `TimestampLtz` | `Timestamp` | `GetTimestamp(idx)` |
| `Decimal` | `std::string` | `GetDecimalString(idx)` |
| `Array` | `Value` | `GetValue(idx)` |
| `Map` | `Value` | `GetValue(idx)` |
| `Row` | `Value` | `GetValue(idx)` |

## 类型检查

```cpp
if (rec.row.GetType(0) == fluss::TypeId::Int) {
    int32_t value = rec.row.GetInt32(0);
}
if (rec.row.IsNull(1)) {
    // 字段为 null
}
if (rec.row.IsDecimal(2)) {
    std::string decimal_str = rec.row.GetDecimalString(2);
}
```

## 常量

```cpp
constexpr int64_t fluss::EARLIEST_OFFSET = -2;  // 从最早位置开始
```

如需从最新 Offset 开始读取，请先通过 `ListOffsets` 解析当前 Offset 再订阅：

```cpp
std::unordered_map<int32_t, int64_t> offsets;
admin.ListOffsets(table_path, {0}, fluss::OffsetSpec::Latest(), offsets);
scanner.Subscribe(0, offsets[0]);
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
