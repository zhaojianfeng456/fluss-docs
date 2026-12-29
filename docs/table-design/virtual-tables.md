<!-- Source: https://fluss.apache.org/docs/table-design/virtual-tables/ -->

# 虚拟表（Virtual Tables）

Fluss 中的虚拟表是系统生成的表，无需存储额外数据即可访问元数据、变更数据及其他系统信息。通过在基础表名后附加后缀（例如 `$changelog`）即可访问虚拟表。

Fluss 支持以下虚拟表类型：

| 虚拟表 | 后缀 | 描述 | 支持的表类型 |
| --- | --- | --- | --- |
| [Changelog](#changelog-table) | `$changelog` | 提供带元数据的原始 Changelog 流访问 | 主键表、日志表 |
| [Binlog](#binlog-table) | `$binlog` | 提供带 before/after 元数据的 Binlog 格式 | 仅主键表 |

## Flink 运行模式

`$changelog` 和 `$binlog` 均可在 Flink 流模式或批模式下查询。

| 运行模式 | 行为 |
| --- | --- |
| 流模式（Streaming） | 从配置的起始位置开始读取，并持续等待新变更。 |
| 批模式（Batch） | 读取有界范围，在到达每个分桶的终止 Offset 后结束。 |

对于批扫描，Fluss 会根据 `scan.startup.mode` 解析起始 Offset，并在初始化有界分片（Split）时捕获每个分桶的最新 Offset 作为终止 Offset。扫描会读取 `[starting offset, stopping offset)` 范围内的数据。在捕获终止 Offset 之后追加到分桶的记录不会包含在该次批查询中。

> [!NOTE]
> 批扫描不会等待未来的变更。因此，`scan.startup.mode = 'latest'` 通常适用于流查询，而一般不适用于批运行模式下的历史回放。
> 虚拟表目前直接从 Fluss 日志读取，不会从数据湖快照重建历史变更。`full` 和 `earliest` 模式都会从 Fluss 中仍可用的最早日志 Offset 开始读取。批扫描始终使用分片初始化期间捕获的最新 Offset 作为终止 Offset，目前无法单独配置终止 Offset。

例如，以下查询会回放 Changelog 的一段历史数据，并作为有界 Flink 作业终止：

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'batch';

SELECT _change_type, _log_offset, order_id, amount
FROM orders$changelog
/*+ OPTIONS(
  'scan.startup.mode' = 'timestamp',
  'scan.startup.timestamp' = '1705312200000'
) */
WHERE _commit_timestamp < TO_TIMESTAMP_LTZ(1705398600000, 3)
ORDER BY _log_offset
LIMIT 100;
```

> [!WARNING]
> 在 Flink 1.18 上，当会话时区不是 UTC 时，对 `_commit_timestamp`（或任何其他 `TIMESTAMP_LTZ` 列）使用谓词过滤会返回错误结果。Flink 1.18 在将过滤条件下推到 Source 后，会使用会话时区而非 UTC 重建该谓词，从而导致字面量发生时区偏移，通常会使查询返回空结果。该问题对应 [FLINK-35318](https://issues.apache.org/jira/browse/FLINK-35318)，已在 Flink 1.19.2 和 1.20.0 中修复，但未反向移植到 1.18。在 Flink 1.18 上，请避免使用 `TIMESTAMP_LTZ` 谓词，或将 `table.local-time-zone` 设置为 `UTC`。

## Changelog 表

`$changelog` 虚拟表提供对表原始 Changelog 流的只读访问，使您可以审计和处理所有数据变更及其关联元数据。

### 访问 Changelog

要访问表的 Changelog，只需在表名后附加 `$changelog`：

**Flink SQL**

```sql
SELECT * FROM my_table$changelog;
```

### Schema

Changelog 虚拟表在原表列之前添加了三个元数据列：

| 列名 | 类型 | 描述 |
| --- | --- | --- |
| `_change_type` | STRING NOT NULL | 变更操作类型（参见 [变更类型](#change-types)） |
| `_log_offset` | BIGINT NOT NULL | 日志中的 Offset 位置 |
| `_commit_timestamp` | TIMESTAMP_LTZ(3) NOT NULL | 变更提交时的时间戳 |

其后紧跟基础表的所有列。

### 变更类型

`_change_type` 列指示数据修改的类型：

#### 主键表

对于主键表，支持以下变更类型：

| 变更类型 | 描述 |
| --- | --- |
| `insert` | 插入了新行 |
| `update_before` | 更新行的前值（回撤记录） |
| `update_after` | 更新行的新值 |
| `delete` | 删除了一行 |

#### 日志表

对于日志表（仅追加），仅使用一种变更类型：

| 变更类型 | 描述 |
| --- | --- |
| `insert` | 向日志中插入了新行 |

### 示例

考虑一张追踪用户订单的主键表：

**Flink SQL**

```sql
-- 创建主键表
CREATE TABLE orders (
    order_id INT NOT NULL,
    customer_name STRING,
    amount DECIMAL(10, 2),
    PRIMARY KEY (order_id) NOT ENFORCED
) WITH ('bucket.num' = '1');

-- 插入一条记录
INSERT INTO orders VALUES (1, 'Rhea', 100.00);

-- 更新该记录
INSERT INTO orders VALUES (1, 'Rhea', 150.00);

-- 删除该记录
DELETE FROM orders WHERE order_id = 1;

-- 查询 Changelog
SELECT * FROM orders$changelog;
```

输出：

```text
+---------------+-------------+---------------------+----------+---------------+---------+
| _change_type  | _log_offset | _commit_timestamp   | order_id | customer_name | amount  |
+---------------+-------------+---------------------+----------+---------------+---------+
| insert        |           0 | 2024-01-15 10:30:00 |        1 | Rhea          |  100.00 |
| update_before |           1 | 2024-01-15 10:35:00 |        1 | Rhea          |  100.00 |
| update_after  |           2 | 2024-01-15 10:35:00 |        1 | Rhea          |  150.00 |
| delete        |           3 | 2024-01-15 10:40:00 |        1 | Rhea          |  150.00 |
+---------------+-------------+---------------------+----------+---------------+---------+
```

### 启动模式（Startup Modes）

| 模式 | 描述 |
| --- | --- |
| `full` | 从日志开头开始读取（默认） |
| `earliest` | 从日志开头开始读取 |
| `latest` | 使用当前日志末尾作为起始位置 |
| `timestamp` | 从指定时间戳（纪元毫秒数）开始读取 |

Changelog 表支持不同的启动模式来控制从何处开始读取：

**Flink SQL**

```sql
-- 从头开始读取（默认 full 模式）
SELECT * FROM orders$changelog;

-- 显式从最早 Offset 开始读取
SELECT * FROM orders$changelog /*+ OPTIONS('scan.startup.mode' = 'earliest') */;

-- 使用当前日志末尾作为起始位置
SELECT * FROM orders$changelog /*+ OPTIONS('scan.startup.mode' = 'latest') */;

-- 从指定时间戳开始读取
SELECT * FROM orders$changelog /*+ OPTIONS('scan.startup.mode' = 'timestamp', 'scan.startup.timestamp' = '1705312200000') */;
```

### 限制

- 目前尚不支持列裁剪（Projection Pushdown）、分区下推（Partition Pushdown）和谓词下推（Predicate Pushdown），后续版本将予以支持。

## Binlog 表

`$binlog` 虚拟表提供变更数据访问，其中每条记录同时包含行的更新前镜像和更新后镜像。

> [!NOTE]
> `$binlog` 虚拟表仅适用于**主键表**。

### 访问 Binlog

要访问主键表的 Binlog，只需在表名后附加 `$binlog`：

**Flink SQL**

```sql
SELECT * FROM my_pk_table$binlog;
```

### Schema

Binlog 虚拟表包含三个元数据列，后跟嵌套的 `before` 和 `after` 行结构：

| 列名 | 类型 | 描述 |
| --- | --- | --- |
| `_change_type` | STRING NOT NULL | 变更操作类型：`insert`、`update` 或 `delete` |
| `_log_offset` | BIGINT NOT NULL | 日志中的 Offset 位置 |
| `_commit_timestamp` | TIMESTAMP_LTZ(3) NOT NULL | 变更提交时的时间戳 |
| `before` | ROW<...> | 变更前的行值（插入操作为 NULL） |
| `after` | ROW<...> | 变更后的行值（删除操作为 NULL） |

`before` 和 `after` 列是嵌套的 `ROW` 类型，包含基础表的所有列。

### 变更类型

| 变更类型 | 描述 | `before` | `after` |
| --- | --- | --- | --- |
| `insert` | 插入了新行 | NULL | 包含新行值 |
| `update` | 更新了一行 | 包含旧行值 | 包含新行值 |
| `delete` | 删除了一行 | 包含被删除行的值 | NULL |

### 示例

仍以追踪用户订单的主键表为例：

**Flink SQL**

```sql
-- 创建主键表
CREATE TABLE orders (
    order_id INT NOT NULL,
    customer_name STRING,
    amount DECIMAL(10, 2),
    PRIMARY KEY (order_id) NOT ENFORCED
) WITH ('bucket.num' = '1');

-- 插入一条记录
INSERT INTO orders VALUES (1, 'Rhea', 100.00);

-- 更新该记录
INSERT INTO orders VALUES (1, 'Rhea', 150.00);

-- 删除该记录
DELETE FROM orders WHERE order_id = 1;

-- 查询 Binlog
SELECT * FROM orders$binlog;
```

输出：

```text
+--------------+-------------+---------------------+----------------------+----------------------+
| _change_type | _log_offset | _commit_timestamp   | before               | after                |
+--------------+-------------+---------------------+----------------------+----------------------+
| insert       |           0 | 2024-01-15 10:30:00 | NULL                 | (1, Rhea, 100.00)    |
| update       |           2 | 2024-01-15 10:35:00 | (1, Rhea, 100.00)    | (1, Rhea, 150.00)    |
| delete       |           3 | 2024-01-15 10:40:00 | (1, Rhea, 150.00)    | NULL                 |
+--------------+-------------+---------------------+----------------------+----------------------+
```

#### 访问嵌套字段

您可以直接访问 `before` 和 `after` 结构中的单个字段：

**Flink SQL**

```sql
SELECT
    _change_type,
    _commit_timestamp,
    `before`.name AS old_name,
    `after`.name AS new_name
FROM users$binlog
WHERE _change_type = 'update';
```

### 启动模式（Startup Modes）

| 模式 | 描述 |
| --- | --- |
| `full` | 从日志开头开始读取（默认） |
| `earliest` | 从日志开头开始读取 |
| `latest` | 使用当前日志末尾作为起始位置 |
| `timestamp` | 从指定时间戳（纪元毫秒数）开始读取 |

Binlog 表支持不同的启动模式来控制从何处开始读取：

**Flink SQL**

```sql
-- 从头开始读取（默认 full 模式）
SELECT * FROM orders$binlog;

-- 显式从最早 Offset 开始读取
SELECT * FROM orders$binlog /*+ OPTIONS('scan.startup.mode' = 'earliest') */;

-- 使用当前日志末尾作为起始位置
SELECT * FROM orders$binlog /*+ OPTIONS('scan.startup.mode' = 'latest') */;

-- 从指定时间戳开始读取
SELECT * FROM orders$binlog /*+ OPTIONS('scan.startup.mode' = 'timestamp', 'scan.startup.timestamp' = '1705312200000') */;
```

### 限制

- 目前尚不支持列裁剪（Projection Pushdown）、分区下推（Partition Pushdown）和谓词下推（Predicate Pushdown），后续版本将予以支持。
