<!-- Source: https://fluss.apache.org/docs/apis/python/data-types/ -->

# 数据类型

Python 客户端使用 PyArrow 类型来定义 Schema：

| PyArrow 类型 | Fluss 类型 | Python 类型 |
| --- | --- | --- |
| `pa.bool_()` | Boolean | `bool` |
| `pa.int8()` / `int16()` / `int32()` / `int64()` | TinyInt / SmallInt / Int / BigInt | `int` |
| `pa.float32()` / `float64()` | Float / Double | `float` |
| `pa.string()` | String | `str` |
| `pa.binary()` | Bytes | `bytes` |
| `pa.binary(n)` | Binary(n) | `bytes` |
| `pa.date32()` | Date | `datetime.date` |
| `pa.time32("ms")` | Time | `datetime.time` |
| `pa.timestamp("us")` | Timestamp (NTZ) | `datetime.datetime` |
| `pa.timestamp("us", tz="UTC")` | TimestampLTZ | `datetime.datetime` |
| `pa.decimal128(precision, scale)` | Decimal | `decimal.Decimal` |
| `pa.list_(type)` | Array | `list` |
| `pa.map_(key_type, value_type)` | Map | `list[(key, value)]` |
| `pa.struct([(name, type), ...])` | Row | `dict` |

通过字典追加写入行数据时，所有 Python 原生类型（`date`、`time`、`datetime`、`Decimal`）均可直接使用。

## 可空性（Nullability）

构造 Fluss Schema 时会保留 PyArrow 字段的可空性。默认情况下，字段为可空（nullable）。在 `pa.field()` 上指定 `nullable=False` 可创建 `NOT NULL` 列：

```python
schema = pa.schema([
    pa.field("id", pa.int32(), nullable=False),
    pa.field("name", pa.string()),          # 默认可空
])
fluss_schema = fluss.Schema(schema)
fluss_schema.get_column_types()  # ["int NOT NULL", "string"]
```

无论 PyArrow 字段如何设置，主键列都会自动强制设为 `NOT NULL`。

对于嵌套类型，同样会保留元素的可空性：

```python
schema = pa.schema([
    pa.field("tags", pa.list_(pa.field("item", pa.string(), nullable=False))),
])
fluss_schema = fluss.Schema(schema)
fluss_schema.get_column_types()  # ["array<string NOT NULL>"]
```

## 写入数据

行数据可以是字典（dict）、列表（list）或元组（tuple）：

```python
from datetime import date, time, datetime
from decimal import Decimal

row = {
    "user_id": 1,
    "name": "Alice",
    "active": True,
    "score": 95.5,
    "balance": Decimal("1234.56"),
    "birth_date": date(1990, 3, 15),
    "login_time": time(9, 30, 0),
    "created_at": datetime(2024, 1, 1, 0, 0, 0),
    "nickname": None,  # null 值
    "tags": ["active", "premium"],  # 字符串数组
    "scores": [10, None, 30],       # 包含 null 值的数组
}
handle = writer.append(row)
```

以 **dict** 形式写入行时，可空列可以省略——其默认值为 `null`。非空列（包括主键）必须提供，否则写入会被拒绝并抛出明确的错误。同样的规则也适用于 `ROW` 类型值的各个字段。

列表和元组必须按列顺序提供对应的值：

```python
row = [1, "Alice", True, 95.5, Decimal("1234.56"), date(1990, 3, 15), time(9, 30, 0), datetime(2024, 1, 1), None]
handle = writer.append(row)
```

### 写入 Arrow 批次

你的批次必须包含表的所有列，且列名和列顺序必须与表一致。同样的规则也适用于 `ROW` 列的各个字段。任何不匹配的情况都会被拒绝，并抛出指明具体列名的错误。

列类型也必须与表定义一致，因为 `write_arrow_batch` 会原样写入你的缓冲区，而读取端会使用表的 Schema 进行解码——如果将 `timestamp[ns]` 列写入 `TIMESTAMP(3)` 列，读回时会被解析为毫秒。仅在相同值的存储方式上有所差异的类型会自动为你转换：`large_string`、`large_binary`、`large_list`、视图（view）类型以及字典编码（dictionary encoding）。任何会改变数值含义的类型差异（例如不同的 `TIMESTAMP` 精度单位或 `DECIMAL` 小数位数）都会被拒绝。

`table.arrow_schema` 即为表所期望的 Schema。直接基于它构建数据可以完全避免转换开销，对于 pandas 而言不会增加任何额外成本：

```python
batch = pa.Table.from_pandas(df, schema=table.arrow_schema).to_batches()[0]
writer.write_arrow_batch(batch)
```

你所提供的 Schema 中的可空标志（nullable）无需与表完全一致——实际数据中的 null 值会针对表的 NOT NULL 列进行单独校验。

## 读取数据

```python
records = await scanner.poll(timeout_ms=1000)
for record in records:
    row = record.row  # dict[str, Any]
    print(row["user_id"])     # int
    print(row["name"])        # str
    print(row["balance"])     # decimal.Decimal
    print(row["birth_date"])  # datetime.date
    print(row["created_at"])  # datetime.datetime

    if row["nickname"] is None:
        print("nickname is null")
```

## 复杂类型（Array、Map、Row）

`ARRAY`、`MAP` 和 `ROW` 列支持任意嵌套（例如 `array<map<string, row<...>>>`）。读取时它们会物化为原生 Python 对象；写入时支持以下数据格式：

| Fluss 类型 | 读回的值类型 | 支持的写入输入格式 |
| --- | --- | --- |
| `ARRAY<T>` | `list` | `list` / `tuple` |
| `MAP<K, V>` | 由 `(key, value)` 元组组成的 `list` | `dict`，或 `(key, value)` 对组成的序列 |
| `ROW<...>` | 以字段名为键的 `dict` | `dict`（按字段名）或 `list`/`tuple`（按位置） |

MAP 的读取格式与 pyarrow 的 `MapArray.to_pylist()` 一致（保留重复键与顺序）；ROW 的读取格式与 `StructArray.to_pylist()` 一致。

### 数组（Arrays）

```python
schema = pa.schema([
    pa.field("id", pa.int32()),
    pa.field("tags", pa.list_(pa.string())),
    pa.field("matrix", pa.list_(pa.list_(pa.int32()))),  # 嵌套数组
])
writer.append({"id": 1, "tags": ["a", "b"], "matrix": [[1, 2], [3, 4]]})

row = await lookuper.lookup({"id": 1})
row["tags"]    # ["a", "b"]
row["matrix"]  # [[1, 2], [3, 4]]
```

### 映射（Maps）

使用 `pa.map_(key_type, value_type)`。写入时传入 `dict` 或 `(key, value)` 对的列表；读取时返回 `(key, value)` 元组组成的列表（可用 `dict(...)` 包装以便按键访问）。Map 的键不能为 null。

```python
schema = pa.schema([
    pa.field("id", pa.int32()),
    pa.field("attrs", pa.map_(pa.string(), pa.int32())),
])
writer.append({"id": 1, "attrs": {"a": 1, "b": None}})       # dict 输入
# 或键值对序列：{"id": 2, "attrs": [("a", 1), ("b", None)]}

row = await lookuper.lookup({"id": 1})
row["attrs"]        # [("a", 1), ("b", None)]
dict(row["attrs"])  # {"a": 1, "b": None}
```

### 结构体行（Rows）

使用 `pa.struct([...])`。写入时传入以字段名为键的 `dict`（或按字段顺序排列的 `list`/`tuple`）；读取时返回 `dict`。

```python
schema = pa.schema([
    pa.field("id", pa.int32()),
    pa.field("profile", pa.struct([("age", pa.int32()), ("city", pa.string())])),
])
writer.append({"id": 1, "profile": {"age": 30, "city": "NYC"}})

row = await lookuper.lookup({"id": 1})
row["profile"]  # {"age": 30, "city": "NYC"}
```

### 约束限制

`ARRAY`、`MAP` 和 `ROW` 可以作为行值并相互嵌套，但不能用作主键列或分桶键列——服务端会拒绝复杂类型的键。

### 批量（Arrow）读取

上述逐行路径（`append`/`upsert`、基于记录的扫描器的 `record.row` 字典以及点查 `lookup`）会将每个值物化为 Python 对象。对于高吞吐量扫描，建议优先使用 Arrow 路径——基于记录批次的扫描器的 `to_arrow()` / `poll_arrow()` 会直接以原生 pyarrow `ListArray` / `MapArray` / `StructArray` 返回嵌套列，无需逐元素转换。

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
