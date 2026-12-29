<!-- Source: https://fluss.apache.org/docs/engine-flink/sql-functions/ -->

# SQL 函数

Apache Fluss 在 `FlussCatalog` 中注册了一组内置的 RoaringBitmap SQL 函数。这些是运行在 Flink 查询引擎内部的 **Flink 端函数**，与写入期间在 Fluss TabletServer 内部运行的存储级 `rbm32` / `rbm64` 聚合器有所不同。

## 使用方法

首先创建一个 Fluss Catalog。无需任何 `CREATE TEMPORARY FUNCTION` 语句即可直接使用其内置函数。

```sql
CREATE CATALOG fluss_catalog WITH (
    'type'              = 'fluss',
    'bootstrap.servers' = 'localhost:9123'
);
```

您可以将 Fluss Catalog 设为当前 Catalog，或者通过完全限定名引用其函数。

**标签页：当前 Fluss Catalog**

当会话主要操作 Fluss 对象时，切换到 Fluss Catalog，即可直接使用函数名称。

```sql
USE CATALOG fluss_catalog;

SELECT rb_cardinality(rb_build(ARRAY[1, 2, 3, 2]));
-- Output: 3
```

**标签页：完全限定名**

跨多个 Catalog 操作时，可保持当前 Catalog 不变，并以 `<catalog>.<database>.<function>` 的形式限定每个 Fluss 函数。

```sql
SELECT fluss_catalog.fluss.rb_cardinality(
    fluss_catalog.fluss.rb_build(ARRAY[1, 2, 3, 2])
);
-- Output: 3
```

`fluss` 是 `FlussCatalog` 的默认数据库。您可以将其替换为其他 Fluss 数据库名称，但该数据库必须已存在，且当前用户必须具有访问该数据库的权限。

所有函数均操作包含标准 32 位 RoaringBitmap 序列化数据的 `BYTES` 列，其序列化格式与存储级 `rbm32` 聚合器所使用的格式完全一致。

## 示例：窗口化位图批次

RoaringBitmap SQL 函数与 `rbm32` 合并引擎相辅相成。一种常见模式是使用 `rb_build_agg` 将每个短处理时间窗口转换为一个位图（Bitmap），将这些位图批次写入 Fluss 主键表，然后由 `rbm32` 合并引擎对相同主键的批次执行并集操作。下游查询可使用 `rb_cardinality` 读取累计去重计数。

以下示例假设 Fluss Catalog 中包含一个名为 `click_events` 的仅追加（append-only）流表，包含列 `page_id BIGINT`、`user_id INT` 以及 `proc_time AS PROCTIME()`。

`page_uv` 表通过设置 `table.merge-engine=aggregation` 使用[聚合合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/aggregation/#rbm32)。`fields.uv_bitmap.agg=rbm32` 选项为 `uv_bitmap` 列启用了 `rbm32` 聚合，它会对相同主键写入的序列化 32 位 RoaringBitmap 值求并集。

```sql
USE CATALOG fluss_catalog;

-- Store one cumulative bitmap per page in Fluss.
CREATE TABLE page_uv (
    page_id  BIGINT,
    uv_bitmap BYTES,
    PRIMARY KEY (page_id) NOT ENFORCED
) WITH (
    'table.merge-engine'      = 'aggregation',
    'fields.uv_bitmap.agg'    = 'rbm32'
);

-- Build one bitmap per page every five seconds. Each completed window writes
-- another bitmap batch, and rbm32 unions it into the existing page bitmap.
INSERT INTO page_uv
SELECT page_id,
       rb_build_agg(user_id) AS uv_bitmap
FROM TABLE(
    TUMBLE(
        TABLE click_events,
        DESCRIPTOR(proc_time),
        INTERVAL '5' SECOND
    )
)
GROUP BY page_id, window_start, window_end;

-- Query the UV value on pages
SELECT page_id,
       rb_cardinality(uv_bitmap) AS uv
FROM page_uv
WHERE page_id = 1;
```

---

## 标量函数（Scalar Functions）

标量函数对单行数据进行操作并返回单个值。

### rb_build

从单行内的 `ARRAY<INT>` 构建一个序列化的 `RoaringBitmap`。

- **签名：** `rb_build(values ARRAY<INT>) → BYTES`
- **空值处理：** 如果数组参数为 `NULL`，则返回 `NULL`。数组内的 `NULL` 元素会被忽略。空数组或全为 `NULL` 元素的数组将返回一个空位图。

```sql
SELECT rb_cardinality(rb_build(ARRAY[1, 2, 3, 2]));
-- Output: 3  (duplicate 2 ignored)

SELECT rb_cardinality(rb_build(ARRAY[CAST(NULL AS INT), 1, 2]));
-- Output: 2  (null element ignored)

SELECT rb_build(CAST(NULL AS ARRAY<INT>)) IS NULL;
-- Output: TRUE
```

---

### rb_cardinality

返回序列化 `RoaringBitmap` 中不同整数的个数（基数）。

- **签名：** `rb_cardinality(bitmap BYTES) → BIGINT`
- **空值处理：** 输入为 `NULL` 时返回 `NULL`。空位图返回 `0`。

```sql
SELECT rb_cardinality(rb_build(ARRAY[1, 2, 3, 2]));
-- Output: 3

SELECT rb_cardinality(rb_build(ARRAY[CAST(NULL AS INT)]));
-- Output: 0  (empty bitmap)
```

---

### rb_contains

返回序列化 `RoaringBitmap` 是否包含指定整数。

- **签名：** `rb_contains(bitmap BYTES, value INT) → BOOLEAN`
- **空值处理：** 任一参数为 `NULL` 时返回 `NULL`。

```sql
SELECT rb_contains(rb_build(ARRAY[1, 2, 3]), 2);
-- Output: TRUE

SELECT rb_contains(rb_build(ARRAY[1, 2, 3]), 5);
-- Output: FALSE
```

---

### rb_to_array

将序列化 `RoaringBitmap` 转换为按升序排列的 `ARRAY<INT>`。

- **签名：** `rb_to_array(bitmap BYTES) → ARRAY<INT>`
- **空值处理：** 输入为 `NULL` 时返回 `NULL`。空位图返回空数组。

```sql
SELECT rb_to_array(rb_build(ARRAY[3, 1, 2]));
-- Output: [1, 2, 3]  (ascending order)
```

---

### rb_or

返回两个序列化 `RoaringBitmap` 值的按位或（并集）。

- **签名：** `rb_or(left BYTES, right BYTES) → BYTES`
- **空值处理：** 任一参数为 `NULL` 时返回 `NULL`。如需跨行合并位图并忽略空值，请使用 `rb_or_agg`。

```sql
SELECT rb_cardinality(rb_or(rb_build(ARRAY[1, 2]), rb_build(ARRAY[2, 3])));
-- Output: 3  ({1, 2, 3})
```

---

### rb_and

返回两个序列化 `RoaringBitmap` 值的按位与（交集）。

- **签名：** `rb_and(left BYTES, right BYTES) → BYTES`
- **空值处理：** 任一参数为 `NULL` 时返回 `NULL`。当交集为空时，返回一个空的序列化位图（而非 `NULL`）。

```sql
SELECT rb_cardinality(rb_and(rb_build(ARRAY[1, 2, 3]), rb_build(ARRAY[2, 3, 4])));
-- Output: 2  ({2, 3})

SELECT rb_cardinality(rb_and(rb_build(ARRAY[1, 2]), rb_build(ARRAY[3, 4])));
-- Output: 0  (disjoint sets)
```

---

### rb_xor

返回两个序列化 `RoaringBitmap` 值的按位异或（对称差集）——即恰好出现在其中一个输入中的元素。

- **签名：** `rb_xor(left BYTES, right BYTES) → BYTES`
- **空值处理：** 任一参数为 `NULL` 时返回 `NULL`。当两个输入完全相同时，返回一个空的序列化位图（而非 `NULL`）。

```sql
SELECT rb_cardinality(rb_xor(rb_build(ARRAY[1, 2, 3]), rb_build(ARRAY[2, 3, 4])));
-- Output: 2  ({1, 4})

SELECT rb_cardinality(rb_xor(rb_build(ARRAY[1, 2]), rb_build(ARRAY[1, 2])));
-- Output: 0  (identical inputs cancel)
```

---

### rb_andnot

返回出现在左侧位图但不在右侧位图中的元素（差集）。

- **签名：** `rb_andnot(left BYTES, right BYTES) → BYTES`
- **空值处理：** 任一参数为 `NULL` 时返回 `NULL`。当右侧位图是左侧位图的超集时，返回一个空的序列化位图（而非 `NULL`）。

```sql
SELECT rb_cardinality(rb_andnot(rb_build(ARRAY[1, 2, 3, 4]), rb_build(ARRAY[3, 4, 5])));
-- Output: 2  ({1, 2})

-- Users who visited page A but not page B
SELECT rb_cardinality(rb_andnot(a.uv_bitmap, b.uv_bitmap)) AS exclusive_visitors
FROM uv_agg a, uv_agg b
WHERE a.page_id = 1 AND b.page_id = 2 AND a.ymd = b.ymd;
```

---

## 聚合函数（Aggregate Functions）

聚合函数将多行数据归约为单个位图结果。

### rb_build_agg

跨行从 `INT` 列构建一个序列化的 `RoaringBitmap`。

- **签名：** `rb_build_agg(value INT) → BYTES`
- **空值处理：** 忽略 `NULL` 输入。如果所有输入均为 `NULL`，则返回 `NULL`。

```sql
SELECT rb_cardinality(rb_build_agg(user_id)) AS uv
FROM (VALUES (1), (2), (3), (2)) AS t(user_id);
-- Output: 3  (distinct users)
```

---

### rb_or_agg

跨行通过按位或（OR）合并多个序列化 `RoaringBitmap` 值。

- **签名：** `rb_or_agg(bitmap BYTES) → BYTES`
- **空值处理：** 忽略 `NULL` 和空输入。如果所有输入均为 `NULL`，则返回 `NULL`。

```sql
-- Roll up per-day bitmaps into a weekly unique visitor count
SELECT rb_cardinality(rb_or_agg(daily_bitmap)) AS weekly_uv
FROM (
    VALUES
        (1, rb_build(ARRAY[1, 2])),
        (2, rb_build(ARRAY[2, 3]))
) AS t(day_id, daily_bitmap);
-- Output: 3  (users {1, 2, 3} across both days)
```

---

### rb_and_agg

跨行通过按位与（AND）对多个序列化 `RoaringBitmap` 值求交集。

- **签名：** `rb_and_agg(bitmap BYTES) → BYTES`
- **空值处理：** 忽略 `NULL` 和空输入。如果交集为空或所有输入均为 `NULL`，则返回 `NULL`。

```sql
-- Find users who appeared on every day
SELECT rb_cardinality(rb_and_agg(daily_bitmap)) AS retained_users
FROM (
    VALUES
        (1, rb_build(ARRAY[1, 2])),
        (2, rb_build(ARRAY[2, 3]))
) AS t(day_id, daily_bitmap);
-- Output: 1  (only user 2 appeared on both days)
```

> [!NOTE]
>
> `rb_and_agg` 没有对应的服务端实现，完全在 Flink 中执行。请避免在仅追加流上将其与 `table.merge-engine=aggregation` 结合使用。

---

### rb_xor_agg

跨行通过按位异或（XOR）聚合多个序列化 `RoaringBitmap` 值。返回在输入位图中出现**奇数次**的元素。

- **签名：** `rb_xor_agg(bitmap BYTES) → BYTES`
- **空值处理：** 忽略 `NULL` 和空输入。仅在未累积任何非空输入（即净计数为零）时返回 `NULL`。只要至少保留一个非空输入，当输入相互抵消时（例如两个相同的位图异或为空），将返回一个空的序列化位图。

```sql
-- Find users who appeared on an odd number of days
SELECT rb_cardinality(rb_xor_agg(daily_bitmap)) AS changed_users
FROM (
    VALUES
        (1, rb_build(ARRAY[1, 2])),
        (2, rb_build(ARRAY[2, 3]))
) AS t(day_id, daily_bitmap);
-- Output: 2  (users {1, 3} each appeared on exactly one day)
```

> [!NOTE]
>
> `rb_xor_agg` 没有对应的服务端实现，完全在 Flink 中执行。与 `rb_and_agg` 不同，它在可回撤流（retractable streams）上支持回撤操作（因为 XOR 运算具有自反性）。

---

> [!TIP]
>
> 有关包含 Docker 环境搭建和多维上卷查询的完整端到端教程，请参阅[实时 UV 去重](https://fluss.apache.org/blog/roaringbitmap-uv-deduplication/)博客文章。
