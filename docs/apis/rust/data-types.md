<!-- Source: https://fluss.apache.org/docs/apis/rust/data-types/ -->

# 数据类型

| Fluss 类型 | Rust 类型 | Getter | Setter |
| --- | --- | --- | --- |
| `BOOLEAN` | `bool` | `get_boolean()` | `set_field(idx, bool)` |
| `TINYINT` | `i8` | `get_byte()` | `set_field(idx, i8)` |
| `SMALLINT` | `i16` | `get_short()` | `set_field(idx, i16)` |
| `INT` | `i32` | `get_int()` | `set_field(idx, i32)` |
| `BIGINT` | `i64` | `get_long()` | `set_field(idx, i64)` |
| `FLOAT` | `f32` | `get_float()` | `set_field(idx, f32)` |
| `DOUBLE` | `f64` | `get_double()` | `set_field(idx, f64)` |
| `CHAR` | `&str` | `get_char(idx, length)` | `set_field(idx, &str)` |
| `STRING` | `&str` | `get_string()` | `set_field(idx, &str)` |
| `DECIMAL` | `Decimal` | `get_decimal(idx, precision, scale)` | `set_field(idx, Decimal)` |
| `DATE` | `Date` | `get_date()` | `set_field(idx, Date)` |
| `TIME` | `Time` | `get_time()` | `set_field(idx, Time)` |
| `TIMESTAMP` | `TimestampNtz` | `get_timestamp_ntz(idx, precision)` | `set_field(idx, TimestampNtz)` |
| `TIMESTAMP_LTZ` | `TimestampLtz` | `get_timestamp_ltz(idx, precision)` | `set_field(idx, TimestampLtz)` |
| `BYTES` | `&[u8]` | `get_bytes()` | `set_field(idx, &[u8])` |
| `BINARY(n)` | `&[u8]` | `get_binary(idx, length)` | `set_field(idx, &[u8])` |
| `ARRAY<T>` | `FlussArray` | `get_array()` | `set_field(idx, FlussArray)` |
| `MAP<K, V>` | `FlussMap` | `get_map(idx)` | `set_field(idx, FlussMap)` |

## 构造特殊类型

基础类型（`bool`、`i8`、`i16`、`i32`、`i64`、`f32`、`f64`、`&str`、`&[u8]`）可以直接传递给 `set_field`。以下类型需要显式构造：

```rust
use fluss::row::{Date, Time, TimestampNtz, TimestampLtz, Decimal};

// Date：自 Unix 纪元以来的天数
let date = Date::new(19738);

// Time：自午夜以来的毫秒数
let time = Time::new(43200000);

// 不带时区的时间戳：自纪元以来的毫秒数
// DataTypes::timestamp() 默认精度为 6（微秒）。
// 如需其他精度（0–9），请使用 DataTypes::timestamp_with_precision(p)。
let ts = TimestampNtz::new(1704067200000);

// 带本地时区的时间戳：自纪元以来的毫秒数
// DataTypes::timestamp_ltz() 默认精度同样为 6。
let ts_ltz = TimestampLtz::new(1704067200000);

// Decimal：根据未缩放的 long 值、精度和小数位数构造
let decimal = Decimal::from_unscaled_long(12345, 10, 2)?; // 表示 123.45
```

## 从数据创建行

`GenericRow::from_data` 接收一个 `Vec<Datum>`。由于多个 crate 都实现了 `From<&str>`，Rust 无法仅凭 `.into()` 推断目标类型，因此需要显式标注向量类型：

```rust
use fluss::row::{Datum, GenericRow};

let data: Vec<Datum> = vec![1i32.into(), "hello".into(), Datum::Null];
let row = GenericRow::from_data(data);
```

## 数组（Arrays）

在 Schema 定义中使用 `DataTypes::array(element_type)`。在运行时，使用 `row.get_array(idx)?` 读取数组。

要构造用于写入的数组值，请构建一个 `FlussArray` 并用 `Datum::Array` 包装：

```rust
use fluss::metadata::DataTypes;
use fluss::row::binary_array::FlussArrayWriter;
use fluss::row::{Datum, GenericRow};

let mut writer = FlussArrayWriter::new(3, &DataTypes::int());
writer.write_int(0, 10);
writer.write_int(1, 20);
writer.set_null_at(2);
let arr = writer.complete()?;

let mut row = GenericRow::new(1);
row.set_field(0, Datum::Array(arr));
```

`ARRAY` 支持作为行值和嵌套行字段。在键编码方面，Rust 遵循与 Java 一致的行为：`ARRAY` 可以由紧凑键编码器（compacted key encoder）进行编码，而表级键约束由服务端校验（服务端可能会拒绝不支持的键类型）。

## 映射（Maps）

在 Schema 定义中使用 `DataTypes::map(key_type, value_type)`。在运行时，使用 `row.get_map(idx)?` 读取映射——行对象已包含其 Schema 信息，因此无需额外的类型参数。

### 写入

逐条构建 `FlussMap`，然后用 `Datum::Map` 包装：

```rust
use fluss::metadata::DataTypes;
use fluss::row::binary_map::FlussMapWriter;
use fluss::row::{Datum, GenericRow};

let mut writer = FlussMapWriter::new(2, &DataTypes::string(), &DataTypes::int());
writer.write_entry("key1".into(), 100.into())?;
writer.write_entry("key2".into(), Datum::Null)?;
let map = writer.complete()?;

let mut row = GenericRow::new(1);
row.set_field(0, Datum::Map(map));
```

如需从任意 `(key, value)` 对迭代器（包括 `HashMap`）批量写入，请使用 `extend`：

```rust
use std::collections::HashMap;

let entries: HashMap<&str, i32> = HashMap::from([("a", 1), ("b", 2)]);
let mut writer = FlussMapWriter::new(entries.len(), &DataTypes::string(), &DataTypes::int());
writer.extend(entries)?;
let map = writer.complete()?;
```

### 读取

`entries()` 迭代器会生成按 Schema 类型化的 `(key, value)` `Datum` 对，并内置了空值检查：

```rust
use fluss::row::InternalRow;

let m = row.get_map(0)?;
for entry in m.entries() {
    let (k, v) = entry?;
    println!("{k:?} => {v:?}");          // Datum 的 Debug 实现会处理 null
}
```

对于点查，`get(&key)` 会执行线性扫描并返回 `Option<Datum>`：

```rust
use fluss::row::Datum;

if let Some(v) = m.get(&Datum::from("attr_size"))? {
    println!("size = {v:?}");
}
```

查询的时间复杂度为 `O(n)`——二进制 MAP 布局没有键索引。如果需要对同一个映射执行多次查询，请先一次性收集所有条目：

```rust
use std::collections::HashMap;

let snapshot: HashMap<String, Datum<'_>> = m
    .entries()
    .map(|e| e.map(|(k, v)| (format!("{k:?}"), v)))
    .collect::<Result<_, _>>()?;
```

如需直接访问底层的并行数组表示（零拷贝，供序列化/反序列化器或 Arrow 适配器使用），仍可调用 `m.key_array()` 和 `m.value_array()`。

### 限制

`MAP` 的键不能为 null。`MAP` 支持作为行值和嵌套行字段。`MAP` 不能用作主键列或分桶键列——Rust 客户端会在紧凑键编码器层拒绝它，且 Fluss 服务端也禁止将 `MAP`（以及 `ARRAY` 和 `ROW`）用作键列。

## 读取行数据

```rust
use fluss::row::InternalRow;

for record in scan_records {
    let row = record.row();

    if row.is_null_at(0)? {
        // 字段为 null
    }
    let id: i32 = row.get_int(0)?;
    let name: &str = row.get_string(1)?;
    let score: f32 = row.get_float(2)?;
    let date: Date = row.get_date(3)?;
    let ts: TimestampNtz = row.get_timestamp_ntz(4, 6)?;
    let decimal: Decimal = row.get_decimal(5, 10, 2)?;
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
