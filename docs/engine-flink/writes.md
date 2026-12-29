<!-- Source: https://fluss.apache.org/docs/engine-flink/writes/ -->

# Flink 写入

您可以使用 `INSERT INTO` 语句直接向 Fluss 表插入或更新数据。Fluss 主键表可以接受所有类型的消息（`INSERT`、`UPDATE_BEFORE`、`UPDATE_AFTER`、`DELETE`），而 Fluss 日志表只能接受 `INSERT` 类型的消息。

## INSERT INTO

`INSERT INTO` 语句用于向 Fluss 表写入数据。它同时支持流模式和批模式，并适用于主键表（用于更新插入/Upsert 数据）以及日志表（用于追加数据）。

### 向日志表追加数据

#### 创建日志表

**Flink SQL**

```sql
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
);
```

#### 向日志表插入数据

**Flink SQL**

```sql
CREATE TEMPORARY TABLE source (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
) WITH ('connector' = 'datagen');
```

**Flink SQL**

```sql
INSERT INTO log_table
SELECT * FROM source;
```

### 对主键表执行数据 Upsert

#### 创建主键表

**Flink SQL**

```sql
CREATE TABLE pk_table (
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT,
  PRIMARY KEY (shop_id, user_id) NOT ENFORCED
);
```

#### 更新所有列

**Flink SQL**

```sql
CREATE TEMPORARY TABLE source (
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT
) WITH ('connector' = 'datagen');
```

**Flink SQL**

```sql
INSERT INTO pk_table
SELECT * FROM source;
```

#### 部分列更新（Partial Updates）

**Flink SQL**

```sql
CREATE TEMPORARY TABLE source (
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT
) WITH ('connector' = 'datagen');
```

**Flink SQL**

```sql
-- only partial-update the num_orders column
INSERT INTO pk_table (shop_id, user_id, num_orders)
SELECT shop_id, user_id, num_orders FROM source;
```

## DELETE FROM

Fluss 支持在批模式下通过 `DELETE FROM` 语句删除主键表中的数据。`WHERE` 子句可以是任意条件，无需覆盖所有主键列。

> [!NOTE]
>
> `DELETE FROM` 和 `UPDATE` 仅支持使用默认合并引擎的主键表。使用 `first_row`、`versioned` 或 `aggregation` 合并引擎的表将拒绝这两条语句。

**Flink SQL**

```sql
-- DELETE statement requires batch mode
SET 'execution.runtime-mode' = 'batch';
```

**Flink SQL**

```sql
-- Delete a single row by primary key
DELETE FROM pk_table WHERE shop_id = 10000 AND user_id = 123456;

-- Delete rows by a non-primary-key condition
DELETE FROM pk_table WHERE total_amount > 100;
```

如果 `WHERE` 子句仅由每个主键列上的等值谓词组成，则该行将直接按主键删除。否则，Fluss 会扫描表（根据分区列谓词进行裁剪）并删除所有匹配的行。

> [!NOTE]
>
> `DELETE FROM` 遵循表的 `table.delete.behavior` 选项：`disable` 会拒绝该语句，`ignore` 会成功执行但不删除任何行。

## UPDATE

Fluss 支持在批模式下使用 `UPDATE` 语句更新主键表中的数据。`WHERE` 子句可以是任意条件，无需覆盖所有主键列。

**Flink SQL**

```sql
-- Execute the flink job in batch mode for current session context
SET execution.runtime-mode = batch;
```

**Flink SQL**

```sql
-- Update a single row by primary key
UPDATE pk_table SET total_amount = 2 WHERE shop_id = 10000 AND user_id = 123456;

-- Update rows by a non-primary-key condition
UPDATE pk_table SET total_amount = 0 WHERE num_orders = 0;
```

如果 `WHERE` 子句仅由每个主键列上的等值谓词组成，则通过单次主键点查读取该行。否则，Fluss 会扫描表（根据分区列谓词进行裁剪）并更新所有匹配的行。

> [!NOTE]
>
> 主键列不可更新。对于分区主键表，这也包括分区列，因为分区列始终是主键的一部分。

> [!CAUTION]
>
> `UPDATE` 和 `DELETE FROM` 不是原子操作。每条语句读取一次表，然后独立写入匹配的行：在读取开始后写入的行不会受到影响；对匹配行的并发写入可能会被覆盖（`UPDATE` 会写回整行）；失败的作业会保留已写入行的修改。请避免在存在针对相同主键的其他并发写入任务时运行这些语句。
