<!-- Source: https://fluss.apache.org/docs/table-design/merge-engines/aggregation/ -->

# Aggregation 合并引擎

## 概览

**Aggregation 合并引擎**专为只关心聚合结果而不关心单条记录的场景设计。它会根据指定的聚合函数，在相同主键下将每个值字段与最新写入的数据逐条聚合。

每个非主键字段都可以指定一个聚合函数。推荐的配置方式取决于您使用的客户端：

- 对于 **Flink SQL** 或 **Spark SQL**，使用 DDL 和连接器选项（`'fields.<field-name>.agg'`）
- 对于 **Java 客户端**，使用 Schema API

如果未为某个字段指定聚合函数，则默认使用 `last_value_ignore_nulls` 聚合。

使用 `aggregation` 合并引擎时，不支持 `UPDATE` 和 `DELETE` SQL 语句。

该合并引擎非常适用于实时聚合场景，例如：

- 计算累计总额与统计指标
- 维护计数器与度量指标
- 追踪随时间变化的最大值/最小值
- 构建实时大屏与分析应用

## 配置

**Tab: Flink SQL**

要启用 Aggregation 合并引擎，请设置以下表属性：

```sql
CREATE TABLE product_stats (
    product_id BIGINT,
    price DOUBLE,
    sales BIGINT,
    last_update_time TIMESTAMP(3),
    PRIMARY KEY (product_id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.price.agg' = 'max',
    'fields.sales.agg' = 'sum'
    -- last_update_time 默认为 'last_value_ignore_nulls'
);
```

使用连接器选项为每个非主键字段指定聚合函数：

```sql
'fields.<field-name>.agg' = '<function-name>'
```

对于需要参数的函数（例如带自定义分隔符的 `listagg`）：

```sql
'fields.<field-name>.agg' = '<function-name>',
'fields.<field-name>.<function-name>.<param-name>' = '<param-value>'
```

**Tab: Java Client**

要启用 Aggregation 合并引擎，请设置以下表属性：

```java
TableDescriptor tableDescriptor = TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();
```

使用 Schema API 为每个非主键字段指定聚合函数：

```java
Schema schema = Schema.newBuilder()
    .column("product_id", DataTypes.BIGINT())
    .column("price", DataTypes.DOUBLE(), AggFunctions.MAX())
    .column("sales", DataTypes.BIGINT(), AggFunctions.SUM())
    .column("last_update_time", DataTypes.TIMESTAMP(3))  // 默认为 LAST_VALUE_IGNORE_NULLS
    .primaryKey("product_id")
    .build();
```

## 使用示例

**Tab: Flink SQL**

### 创建带聚合的表

```sql
CREATE TABLE product_stats (
    product_id BIGINT,
    price DOUBLE,
    sales BIGINT,
    last_update_time TIMESTAMP(3),
    PRIMARY KEY (product_id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.price.agg' = 'max',
    'fields.sales.agg' = 'sum'
    -- last_update_time 默认为 'last_value_ignore_nulls'
);
```

### 写入数据

```sql
-- 插入数据——这些记录将被聚合
INSERT INTO product_stats VALUES
    (1, 23.0, 15, TIMESTAMP '2024-01-01 10:00:00'),
    -- 相同主键——触发聚合
    (1, 30.2, 20, TIMESTAMP '2024-01-01 11:00:00');
```

### 查询结果

```sql
-- 按主键点查
SELECT * FROM product_stats WHERE product_id = 1;
```

**聚合后的结果：**

```text
+------------+-------+-------+---------------------+
| product_id | price | sales | last_update_time     |
+------------+-------+-------+---------------------+
|          1 |  30.2 |    35 | 2024-01-01 11:00:00 |
+------------+-------+-------+---------------------+
```

- `product_id`：1
- `price`：30.2（23.0 和 30.2 中的最大值）
- `sales`：35（15 和 20 之和）
- `last_update_time`：2024-01-01 11:00:00（最后一个非空值）

**Tab: Java Client**

### 创建带聚合的表

```java
import org.apache.fluss.client.Connection;
import org.apache.fluss.client.admin.Admin;
import org.apache.fluss.client.table.Table;
import org.apache.fluss.metadata.Schema;
import org.apache.fluss.metadata.TableDescriptor;
import org.apache.fluss.metadata.TablePath;
import org.apache.fluss.types.DataTypes;
import org.apache.fluss.metadata.AggFunction;

// 创建连接
Connection conn = Connection.create(config);
Admin admin = conn.getAdmin();

// 定义带聚合函数的 Schema
Schema schema = Schema.newBuilder()
    .column("product_id", DataTypes.BIGINT())
    .column("price", DataTypes.DOUBLE(), AggFunctions.MAX())
    .column("sales", DataTypes.BIGINT(), AggFunctions.SUM())
    .column("last_update_time", DataTypes.TIMESTAMP(3))  // 默认为 LAST_VALUE_IGNORE_NULLS
    .primaryKey("product_id")
    .build();

// 创建使用 Aggregation 合并引擎的表
TableDescriptor tableDescriptor = TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

TablePath tablePath = TablePath.of("my_database", "product_stats");
admin.createTable(tablePath, tableDescriptor, false).get();
```

### 写入数据

```java
// 获取表
Table table = conn.getTable(tablePath);

// 创建 upsert 写入器
UpsertWriter writer = table.newUpsert().createWriter();

// 写入数据——这些记录将被聚合
writer.upsert(row(1L, 23.0, 15L, timestamp1));
writer.upsert(row(1L, 30.2, 20L, timestamp2)); // 相同主键——触发聚合

writer.flush();
```

**聚合后的结果：**

- `product_id`：1
- `price`：30.2（23.0 和 30.2 中的最大值）
- `sales`：35（15 和 20 之和）
- `last_update_time`：timestamp2（最后一个非空值）

## 支持的聚合函数

Fluss 目前支持以下聚合函数：

### sum

通过计算多行值的总和来聚合数据。

- **支持的数据类型**：`TINYINT`、`SMALLINT`、`INT`、`BIGINT`、`FLOAT`、`DOUBLE`、`DECIMAL`
- **行为**：将新写入的值累加到累加器中
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_sum (
    id BIGINT,
    amount DECIMAL(10, 2),
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.amount.agg' = 'sum'
);

INSERT INTO test_sum VALUES
    (1, 100.50),
    (1, 200.75);

SELECT * FROM test_sum WHERE id = 1;
+------------+---------+
| id         | amount  |
+------------+---------+
|          1 | 301.25  |
+------------+---------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("amount", DataTypes.DECIMAL(10, 2), AggFunctions.SUM())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, 100.50), (1, 200.75)
// 结果: (1, 301.25)
```

### product

计算多行值的乘积。

- **支持的数据类型**：`TINYINT`、`SMALLINT`、`INT`、`BIGINT`、`FLOAT`、`DOUBLE`、`DECIMAL`
- **行为**：将新写入的值与累加器相乘
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_product (
    id BIGINT,
    discount_factor DOUBLE,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.discount_factor.agg' = 'product'
);

INSERT INTO test_product VALUES
    (1, 0.9),
    (1, 0.8);

SELECT * FROM test_product WHERE id = 1;
+------------+-----------------------+
| id         | discount_factor       |
+------------+-----------------------+
|          1 | 0.7200000000000001    |
+------------+-----------------------+
```

> [!NOTE]
> 结果为 `0.7200000000000001` 而非 `0.72` 是由 IEEE 754 双精度浮点数运算特性决定的预期行为。如果需要精确精度，请考虑使用 `DECIMAL` 类型替代 `DOUBLE`。

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("discount_factor", DataTypes.DOUBLE(), AggFunctions.PRODUCT())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, 0.9), (1, 0.8)
// 结果: (1, 0.7200000000000001) -- 由于 IEEE 754 浮点运算
// 如需精确精度请使用 DECIMAL 类型
```

### max

识别并保留最大值。

- **支持的数据类型**：`CHAR`、`STRING`、`TINYINT`、`SMALLINT`、`INT`、`BIGINT`、`FLOAT`、`DOUBLE`、`DECIMAL`、`DATE`、`TIME`、`TIMESTAMP`、`TIMESTAMP_LTZ`
- **行为**：在累加器值与新写入值之间保留较大者
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_max (
    id BIGINT,
    temperature DOUBLE,
    reading_time TIMESTAMP(3),
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.temperature.agg' = 'max',
    'fields.reading_time.agg' = 'max'
);

INSERT INTO test_max VALUES
    (1, 25.5, TIMESTAMP '2024-01-01 10:00:00'),
    (1, 28.3, TIMESTAMP '2024-01-01 11:00:00');

SELECT * FROM test_max WHERE id = 1;
+------------+----------------+---------------------+
| id         | temperature    | reading_time        |
+------------+----------------+---------------------+
|          1 | 28.3           | 2024-01-01 11:00:00 |
+------------+----------------+---------------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("max_temperature", DataTypes.DOUBLE(), AggFunctions.MAX())
    .column("max_reading_time", DataTypes.TIMESTAMP(3), AggFunctions.MAX())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, 25.5, '2024-01-01 10:00:00'), (1, 28.3, '2024-01-01 11:00:00')
// 结果: (1, 28.3, '2024-01-01 11:00:00')
```

### min

识别并保留最小值。

- **支持的数据类型**：`CHAR`、`STRING`、`TINYINT`、`SMALLINT`、`INT`、`BIGINT`、`FLOAT`、`DOUBLE`、`DECIMAL`、`DATE`、`TIME`、`TIMESTAMP`、`TIMESTAMP_LTZ`
- **行为**：在累加器值与新写入值之间保留较小者
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_min  (
    id BIGINT,
    lowest_price DECIMAL(10, 2),
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.lowest_price.agg' = 'min'
);

INSERT INTO test_min VALUES
    (1, 99.99),
    (1, 79.99),
    (1, 89.99);

SELECT * FROM test_min WHERE id = 1;
+------------+--------------+
| id         | lowest_price |
+------------+--------------+
|          1 | 79.99        |
+------------+--------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("lowest_price", DataTypes.DECIMAL(10, 2), AggFunctions.MIN())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, 99.99), (1, 79.99), (1, 89.99)
// 结果: (1, 79.99)
```

### last_value

用最近接收到的值替换先前的值。

- **支持的数据类型**：所有数据类型
- **行为**：始终使用最新写入的值
- **空值处理**：空值（NULL）会覆盖先前的值

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_last_value  (
    id BIGINT,
    status STRING,
    last_login TIMESTAMP(3),
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.status.agg' = 'last_value',
    'fields.last_login.agg' = 'last_value'
);

INSERT INTO test_last_value VALUES
    (1, 'online', TIMESTAMP '2024-01-01 10:00:00');
INSERT INTO test_last_value VALUES
    (1, 'offline', TIMESTAMP '2024-01-01 11:00:00');
INSERT INTO test_last_value VALUES
    (1, CAST(NULL AS STRING), TIMESTAMP '2024-01-01 12:00:00');  -- Null 覆盖先前的 'offline' 值

SELECT * FROM test_last_value WHERE id = 1;
+------------+---------+---------------------+
| id         | status  | last_login          |
+------------+---------+---------------------+
|          1 | NULL    | 2024-01-01 12:00:00 |
+------------+---------+---------------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("status", DataTypes.STRING(), AggFunctions.LAST_VALUE())
    .column("last_login", DataTypes.TIMESTAMP(3), AggFunctions.LAST_VALUE())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 步骤 1：插入初始值
// 输入: (1, 'online', '2024-01-01 10:00:00')
// 结果: (1, 'online', '2024-01-01 10:00:00')

// 步骤 2：写入新值进行 Upsert
// 输入: (1, 'offline', '2024-01-01 11:00:00')
// 结果: (1, 'offline', '2024-01-01 11:00:00')

// 步骤 3：写入 null status——null 覆盖先前的 'offline' 值
// 输入: (1, null, '2024-01-01 12:00:00')
// 结果: (1, null, '2024-01-01 12:00:00')
// 注意：status 变为 null（null 覆盖先前的值），last_login 已更新
```

**关键行为：**空值会覆盖已有值，将 `NULL` 视为需要存储的有效值。

### last_value_ignore_nulls

用最新的非空值替换先前的值。这是未指定聚合函数时的**默认聚合函数**。

- **支持的数据类型**：所有数据类型
- **行为**：仅当最新写入的值不为 `NULL` 时才使用该值
- **空值处理**：忽略空值（NULL），保留先前的值

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_last_value_ignore_nulls  (
    id BIGINT,
    email STRING,
    phone STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.email.agg' = 'last_value_ignore_nulls',
    'fields.phone.agg' = 'last_value_ignore_nulls'
);

INSERT INTO test_last_value_ignore_nulls VALUES
    (1, 'user@example.com', '123-456');
INSERT INTO test_last_value_ignore_nulls VALUES
    (1, CAST(NULL AS STRING), '789-012');  -- 忽略 Null，email 保留先前的值
INSERT INTO test_last_value_ignore_nulls VALUES
    (1, 'new@example.com', CAST(NULL AS STRING));

SELECT * FROM test_last_value_ignore_nulls WHERE id = 1;
+------------+-------------------+---------+
| id         | email             | phone   |
+------------+-------------------+---------+
|          1 | new@example.com   | 789-012 |
+------------+-------------------+---------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("email", DataTypes.STRING(), AggFunctions.LAST_VALUE_IGNORE_NULLS())
    .column("phone", DataTypes.STRING(), AggFunctions.LAST_VALUE_IGNORE_NULLS())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 步骤 1：插入初始值
// 输入: (1, 'user@example.com', '123-456')
// 结果: (1, 'user@example.com', '123-456')

// 步骤 2：写入 null email——忽略 null，email 保留先前的值
// 输入: (1, null, '789-012')
// 结果: (1, 'user@example.com', '789-012')
// 注意：email 保持为 'user@example.com'（忽略了 null），phone 更新为 '789-012'

// 步骤 3：写入 null phone——忽略 null，phone 保留先前的值
// 输入: (1, 'new@example.com', null)
// 结果: (1, 'new@example.com', '789-012')
// 注意：email 更新为 'new@example.com'，phone 保持为 '789-012'（忽略了 null）
```

**关键行为：**空值不会覆盖已有的非空值，使该函数非常适合用于维护最新的有效数据。

### first_value

获取并保留字段首次出现的值。

- **支持的数据类型**：所有数据类型
- **行为**：保留首次接收到的值，忽略所有后续值
- **空值处理**：如果首次接收到的值为 `NULL`，则会保留该 `NULL`

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_first_value  (
    id BIGINT,
    first_purchase_date DATE,
    first_product STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.first_purchase_date.agg' = 'first_value',
    'fields.first_product.agg' = 'first_value'
);

INSERT INTO test_first_value VALUES
    (1, '2024-01-01', 'ProductA'),
    (1, '2024-02-01', 'ProductB');  -- 被忽略，保留首个值

SELECT * FROM test_first_value WHERE id = 1;
+------------+---------------------+---------------+
| id         | first_purchase_date | first_product |
+------------+---------------------+---------------+
|          1 | 2024-01-01          | ProductA      |
+------------+---------------------+---------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("first_purchase_date", DataTypes.DATE(), AggFunctions.FIRST_VALUE())
    .column("first_product", DataTypes.STRING(), AggFunctions.FIRST_VALUE())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, '2024-01-01', 'ProductA'), (1, '2024-02-01', 'ProductB')
// 结果: (1, '2024-01-01', 'ProductA')
```

### first_value_ignore_nulls

选择数据集中的第一个非空值。

- **支持的数据类型**：所有数据类型
- **行为**：保留首次接收到的非空值，忽略所有后续值
- **空值处理**：在接收到非空值之前忽略所有空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_first_value_ignore_nulls  (
    id BIGINT,
    email STRING,
    verified_at TIMESTAMP(3),
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.email.agg' = 'first_value_ignore_nulls',
    'fields.verified_at.agg' = 'first_value_ignore_nulls'
);

INSERT INTO test_first_value_ignore_nulls VALUES
    (1, CAST(NULL AS STRING), CAST(NULL AS TIMESTAMP(3)));
INSERT INTO test_first_value_ignore_nulls VALUES
    (1, 'user@example.com', TIMESTAMP '2024-01-01 10:00:00');
INSERT INTO test_first_value_ignore_nulls VALUES
    (1, 'other@example.com', TIMESTAMP '2024-01-02 10:00:00'); -- 仅保留第一个非空值

SELECT * FROM test_first_value_ignore_nulls WHERE id = 1;
+------------+-------------------+---------------------+
| id         | email             | verified_at         |
+------------+-------------------+---------------------+
|          1 | user@example.com  | 2024-01-01 10:00:00 |
+------------+-------------------+---------------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("email", DataTypes.STRING(), AggFunctions.FIRST_VALUE_IGNORE_NULLS())
    .column("verified_at", DataTypes.TIMESTAMP(3), AggFunctions.FIRST_VALUE_IGNORE_NULLS())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, null, null), (1, 'user@example.com', '2024-01-01 10:00:00'), (1, 'other@example.com', '2024-01-02 10:00:00')
// 结果: (1, 'user@example.com', '2024-01-01 10:00:00')
```

### listagg

使用分隔符将多个字符串值拼接为单个字符串。

- **支持的数据类型**：`STRING`、`CHAR`
- **行为**：使用指定分隔符拼接各个值
- **空值处理**：跳过空值（NULL）
- **分隔符**：直接在聚合函数中指定分隔符（默认为逗号 `,`）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_listagg  (
    id BIGINT,
    tags1 STRING,
    tags2 STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.tags1.agg' = 'listagg',
    'fields.tags2.agg' = 'listagg',
    'fields.tags2.listagg.delimiter' = ';'   -- 通过参数指定分隔符
);

INSERT INTO test_listagg VALUES
    (1, 'developer', 'developer'),
    (1, 'java', 'java'),
    (1, 'flink', 'flink');

SELECT * FROM test_listagg WHERE id = 1;
+------------+-----------------------+-----------------------+
| id         | tags1                 | tags2                 |
+------------+-----------------------+-----------------------+
|          1 | developer,java,flink  | developer;java;flink  |
+------------+-----------------------+-----------------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("tags1", DataTypes.STRING(), AggFunctions.LISTAGG())
    .column("tags2", DataTypes.STRING(), AggFunctions.LISTAGG(";"))  // 内联指定分隔符
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, 'developer', 'developer'), (1, 'java', 'java'), (1, 'flink', 'flink')
// 结果: (1, 'developer,java,flink', 'developer;java;flink')
```

### string_agg

`listagg` 的别名。使用分隔符将多个字符串值拼接为单个字符串。

- **支持的数据类型**：`STRING`、`CHAR`
- **行为**：与 `listagg` 相同——使用指定分隔符拼接各个值
- **空值处理**：跳过空值（NULL）
- **分隔符**：直接在聚合函数中指定分隔符（默认为逗号 `,`）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_string_agg  (
    id BIGINT,
    tags1 STRING,
    tags2 STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.tags1.agg' = 'string_agg',
    'fields.tags2.agg' = 'string_agg',
    'fields.tags2.string_agg.delimiter' = ';'   -- 通过参数指定分隔符
);

INSERT INTO test_string_agg VALUES
    (1, 'developer', 'developer'),
    (1, 'java', 'java'),
    (1, 'flink', 'flink');

SELECT * FROM test_string_agg WHERE id = 1;
+------------+-----------------------+-----------------------+
| id         | tags1                 | tags2                 |
+------------+-----------------------+-----------------------+
|          1 | developer,java,flink  | developer;java;flink  |
+------------+-----------------------+-----------------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("tags", DataTypes.STRING(), AggFunctions.STRING_AGG(";"))  // 内联指定分隔符
    .primaryKey("id")
    .build();
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("tags1", DataTypes.STRING(), AggFunctions.STRING_AGG())
    .column("tags2", DataTypes.STRING(), AggFunctions.STRING_AGG(";"))  // 内联指定分隔符
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, 'developer', 'developer'), (1, 'java', 'java'), (1, 'flink', 'flink')
// 结果: (1, 'developer,java,flink', 'developer;java;flink')
```

### rbm32

通过并集（Union）运算聚合序列化后的 32 位 RoaringBitmap 值。

- **支持的数据类型**：`BYTES`
- **行为**：将新写入的位图与累加器按位或（OR）合并
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE user_visits (
    user_id    BIGINT,
    visit_bitmap BYTES,
    PRIMARY KEY (user_id) NOT ENFORCED
) WITH (
    'table.merge-engine'         = 'aggregation',
    'fields.visit_bitmap.agg'    = 'rbm32'
);

-- 为同一用户插入两个位图；rbm32 在写入时对其进行并集运算
INSERT INTO user_visits VALUES
    (1, rb_build(ARRAY[1, 2])),
    (1, rb_build(ARRAY[2, 3]));

-- 查询：将合并后的位图读取为人类可读的数组
SELECT user_id, rb_to_array(visit_bitmap) AS visited_pages
FROM user_visits
WHERE user_id = 1;
-- 输出: user_id=1, visited_pages=[1, 2, 3]
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("user_id", DataTypes.BIGINT())
    .column("visit_bitmap", DataTypes.BYTES(), AggFunctions.RBM32())
    .primaryKey("user_id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 使用 RoaringBitmap 库序列化位图
// RoaringBitmap rbm1 = RoaringBitmap.bitmapOf(1, 2);
// byte[] bytes1 = serialize(rbm1);
// RoaringBitmap rbm2 = RoaringBitmap.bitmapOf(2, 3);
// byte[] bytes2 = serialize(rbm2);

// 输入: (1, bitmap{1,2}), (1, bitmap{2,3})
// 结果: (1, bitmap{1,2,3}) -- 两个位图的并集
```

### rbm64

通过并集（Union）运算聚合序列化后的 64 位 RoaringBitmap 值。

- **支持的数据类型**：`BYTES`
- **行为**：将新写入的位图与累加器按位或（OR）合并
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE session_interactions (
    session_id BIGINT,
    interaction_bitmap BYTES,
    PRIMARY KEY (session_id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.interaction_bitmap.agg' = 'rbm64'
);

-- 以十六进制字面量形式插入序列化的 Roaring64Bitmap 值
-- 位图 {10,20}
INSERT INTO session_interactions VALUES (1, x'01010000000000000004000000000000000000000000000000000001000000FE0100000001020200000 00A00140001000000000000000000000000000000');
-- 位图 {20,30}
INSERT INTO session_interactions VALUES (1, x'01010000000000000004000000000000000000000000000000000001000000FE01000000010202000000 14001E0001000000000000000000000000000000');

SELECT * FROM session_interactions WHERE session_id = 1;
-- 结果: interaction_bitmap 包含并集 {10,20,30}
-- (序列化为 x'01010000000000000004000000000000000000000000000000000001000000FE010000000102030000000A0014001E0001000000000000000000000000000000')
```

> [!NOTE]
> Roaring64Bitmap 值必须在客户端预先序列化。上述十六进制字面量表示使用 [RoaringBitmap](https://github.com/RoaringBitmap/RoaringBitmap) 库的 64 位格式序列化的位图。

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("session_id", DataTypes.BIGINT())
    .column("interaction_bitmap", DataTypes.BYTES(), AggFunctions.RBM64())
    .primaryKey("session_id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 使用 RoaringBitmap 库序列化位图
// Roaring64Bitmap rbm1 = Roaring64Bitmap.bitmapOf(10, 20);
// byte[] bytes1 = serialize(rbm1);
// Roaring64Bitmap rbm2 = Roaring64Bitmap.bitmapOf(20, 30);
// byte[] bytes2 = serialize(rbm2);

// 输入: (1, bitmap{10,20}), (1, bitmap{20,30})
// 结果: (1, bitmap{10,20,30}) -- 两个位图的并集
```

> [!TIP]
> 要在 Flink SQL 中查询和操作位图列，请使用 FlussCatalog 提供的内置 RoaringBitmap SQL 函数（如 `rb_build_agg`、`rb_or_agg`、`rb_cardinality` 等）。完整函数参考请参阅 [SQL 函数](https://fluss.apache.org/docs/engine-flink/sql-functions/)。

### bool_and

评估集合中的所有布尔值是否均为 `true`（逻辑与 AND）。

- **支持的数据类型**：`BOOLEAN`
- **行为**：仅当所有值均为 `true` 时返回 `true`
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_bool_and  (
    id BIGINT,
    has_all_permissions BOOLEAN,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.has_all_permissions.agg' = 'bool_and'
);

INSERT INTO test_bool_and VALUES
    (1, true),
    (1, true),
    (1, false);

SELECT * FROM test_bool_and WHERE id = 1;
+------------+----------------------+
| id         | has_all_permissions  |
+------------+----------------------+
|          1 | false                |
+------------+----------------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("has_all_permissions", DataTypes.BOOLEAN(), AggFunctions.BOOL_AND())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, true), (1, true), (1, false)
// 结果: (1, false) -- 并非所有值均为 true
```

### bool_or

检查集合中是否至少有一个布尔值为 `true`（逻辑或 OR）。

- **支持的数据类型**：`BOOLEAN`
- **行为**：只要任意值为 `true` 即返回 `true`
- **空值处理**：忽略空值（NULL）

**示例：**

**Tab: Flink SQL**

```sql
CREATE TABLE test_bool_or  (
    id BIGINT,
    has_any_alert BOOLEAN,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'aggregation',
    'fields.has_any_alert.agg' = 'bool_or'
);

INSERT INTO test_bool_or VALUES
    (1, false),
    (1, false),
    (1, true);

SELECT * FROM test_bool_or WHERE id = 1;
+------------+------------------+
| id         | has_any_alert    |
+------------+------------------+
|          1 | true             |
+------------+------------------+
```

**Tab: Java Client**

```java
Schema schema = Schema.newBuilder()
    .column("id", DataTypes.BIGINT())
    .column("has_any_alert", DataTypes.BOOLEAN(), AggFunctions.BOOL_OR())
    .primaryKey("id")
    .build();

TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .build();

// 输入: (1, false), (1, false), (1, true)
// 结果: (1, true) -- 至少有一个值为 true
```

## 删除行为（Delete Behavior）

Aggregation 合并引擎对删除操作提供有限支持。您可以使用 `'table.delete.behavior'` 选项配置删除行为：

```java
TableDescriptor.builder()
    .schema(schema)
    .property("table.merge-engine", "aggregation")
    .property("table.delete.behavior", "allow")  // 启用删除操作
    .build();
```

**配置选项**：

- **`'table.delete.behavior' = 'ignore'`**（默认）：静默忽略删除操作，不报错
- **`'table.delete.behavior' = 'disable'`**：拒绝删除操作并给出明确的错误信息
- **`'table.delete.behavior' = 'allow'`**：根据更新模式移除记录（详见下文）

### 不同更新模式下的删除行为

当 `'table.delete.behavior' = 'allow'` 时，实际的删除行为取决于您使用的是**全列更新（Full Update）**还是**部分列更新（Partial Update）**：

**全列更新（默认写入模式）**：

- 删除操作会从表中移除**整条记录**
- 该主键对应的所有聚合值将被永久清除

**示例**：

```java
// 全列更新模式（默认）
UpsertWriter writer = table.newUpsert().createWriter();
writer.delete(primaryKeyRow);  // 移除整条记录
```

**部分列更新模式**：

- 删除操作仅对目标列执行**部分删除（Partial Delete）**
- **目标列**（主键列除外）：置为 `null`
- **非目标列**：保持不变
- **特殊情况**：如果删除后所有非目标列均为 `null`，则移除整条记录

**示例**：

```java
// 部分列更新模式——仅针对特定列
UpsertWriter partialWriter = table.newUpsert()
    .partialUpdate("id", "count1", "sum1")  // 目标列
    .createWriter();

// 删除操作将：
// - 将 count1 和 sum1 置为 null
// - 保持 count2 和 sum2 不变（非目标列）
// - 仅当 count2 和 sum2 均为 null 时才移除整条记录
partialWriter.delete(primaryKeyRow);
```

> [!NOTE]
> **当前限制**：Aggregation 合并引擎不支持回撤语义（例如从总和中减去某值、回退最大值）。
> - **全列更新模式**：删除操作只能移除整条记录
> - **部分列更新模式**：删除操作只能将目标列置空，无法回撤已聚合的值
>
> 未来版本可能会通过增强协议在删除操作中携带行数据，从而支持细粒度回撤。

## 限制

> [!WARNING]
> 使用 `aggregation` 合并引擎时，请注意以下关键限制：

### 精确一次语义（Exactly-Once Semantics）

> 使用 Flink 引擎写入 Aggregation 合并引擎表时，Fluss 提供精确一次（Exactly-Once）保证。借助 Flink 的 Checkpoint 机制，在发生故障并恢复时，Flink 连接器会自动执行撤销（Undo）操作，将表状态回滚到上一次成功 Checkpoint 时的状态。这确保不会出现多算或少算，数据始终保持一致且准确。
> 但是，当直接使用 Fluss 客户端 API（在 Flink 之外）时，不提供开箱即用的精确一次保证。在此类场景下，用户必须自行实现恢复逻辑（类似于 Flink 连接器的做法），通过执行撤销操作显式将表状态重置到先前的版本。
> 有关精确一次实现的详细信息，请参阅：[FIP-21: Aggregation Merge Engine](https://cwiki.apache.org/confluence/display/FLUSS/FIP-21%3A+Aggregation+Merge+Engine)

## 另请参阅

- [默认合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/default/)
- [FirstRow 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/first-row/)
- [Versioned 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/versioned/)
- [主键表](https://fluss.apache.org/docs/table-design/table-types/pk-table/)
- [Fluss 客户端 API](https://fluss.apache.org/docs/apis/java/)
