<!-- Source: https://fluss.apache.org/docs/table-design/table-types/pk-table/ -->

# 主键表（Primary Key Table）

## 基本概念

Fluss 中的主键表（Primary Key Table）保证指定主键的唯一性，并支持 `INSERT`、`UPDATE` 和 `DELETE` 操作。

在 `CREATE TABLE` 语句中指定 `PRIMARY KEY` 子句即可创建主键表。例如，以下 Flink SQL 语句以 `shop_id` 和 `user_id` 作为主键创建一张主键表，并将数据分布到 4 个分桶中：

**Flink SQL**

```sql
CREATE TABLE pk_table
(
    shop_id      BIGINT,
    user_id      BIGINT,
    num_orders   INT,
    total_amount INT,
    PRIMARY KEY (shop_id, user_id) NOT ENFORCED
) WITH (
    'bucket.num' = '4'
);
```

在 Fluss 主键表中，每行数据都具有唯一的主键。如果向 Fluss 主键表写入多条具有相同主键的记录，默认仅保留最后一条记录。

对于[分区主键表](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)，主键必须包含分区键。

## 分桶分配

对于主键表，Fluss 始终根据每条记录的分桶键（必须是主键表主键去除分区键后的子集）的哈希值来决定数据所属的分桶。如果未指定分桶键，则默认使用主键（去除分区键）作为分桶键。具有相同哈希值的数据将被分布到同一个分桶中。

## 部分列更新（Partial Update）

对于主键表，Fluss 支持部分列更新，允许您仅写入部分列来增量更新数据，最终汇聚成完整的数据行。注意，写入的列中必须包含主键列。

例如，考虑以下 Fluss 主键表：

**Flink SQL**

```sql
CREATE TABLE T
(
    k  INT,
    v1 DOUBLE,
    v2 STRING,
    PRIMARY KEY (k) NOT ENFORCED
);
```

假设一开始仅向 `k` 和 `v1` 列写入数据 `+I(1, 2.0)`、`+I(2, 3.0)`，此时表 T 中的数据如下：

| k | v1 | v2 |
| --- | --- | --- |
| 1 | 2.0 | null |
| 2 | 3.0 | null |

随后向 `k` 和 `v2` 列写入数据 `+I(1, 't1')`、`+I(2, 't2')`，表 T 中的最终数据如下：

| k | v1 | v2 |
| --- | --- | --- |
| 1 | 2.0 | t1 |
| 2 | 3.0 | t2 |

## 合并引擎（Merge Engines）

Fluss 中的**合并引擎（Merge Engine）**是专门用于高效处理和整合主键表数据更新的核心组件。它为用户提供了灵活定义新写入记录如何与具有相同主键的已有记录进行合并的能力。用户可以根据具体业务场景指定不同的合并引擎来自定义合并行为。

目前支持以下合并引擎：

1. [默认合并引擎（LastRow）](https://fluss.apache.org/docs/table-design/merge-engines/default/)
2. [FirstRow 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/first-row/)
3. [Versioned 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/versioned/)
4. [Aggregation 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/aggregation/)

## 变更数据订阅（Change Data Feed）

Fluss 会自动捕获主键表上的行级变更（插入、更新和删除），并将这些**变更数据**提供给下游消费。这一能力通常称为 **Change Data Feed**，能够支持多种强大场景，例如：

- 向外部下游系统的**实时数据同步**
- 仅处理变更数据的**增量 ETL 管道**
- **审计日志**与合规追踪
- 带变更通知的**事件驱动架构**

### 通过虚拟表访问变更数据

Fluss 提供两种虚拟表，以不同格式消费变更数据：

| 虚拟表 | 描述 |
| --- | --- |
| [`$changelog`](https://fluss.apache.org/docs/table-design/virtual-tables/#changelog-table) | 原始 Changelog 流，包含 `insert`、`update_before`、`update_after` 和 `delete` 变更类型 |
| [`$binlog`](https://fluss.apache.org/docs/table-design/virtual-tables/#binlog-table) | Binlog 格式，在单条记录中同时包含 `before` 和 `after` 行镜像 |

### 示例：观察变更数据

考虑 Fluss 中的以下主键表：

**Flink SQL**

```sql
CREATE TABLE T
(
    k  INT,
    v1 DOUBLE,
    v2 STRING,
    PRIMARY KEY (k) NOT ENFORCED
);
```

如果依次向主键表写入 `+I(1, 2.0, 'apple')`、`+I(1, 4.0, 'banana')`、`-D(1, 4.0, 'banana')`，则会生成如下变更数据。以下 Flink SQL 语句演示了这一行为：

**Flink SQL**

```sql
-- 切换到批模式以执行 DELETE 和 INSERT 语句
SET execution.runtime-mode = batch;

-- 插入两条具有相同主键 k=1 的记录
INSERT INTO T (k, v1, v2) VALUES (1, 2.0, 'apple');
INSERT INTO T (k, v1, v2) VALUES (1, 4.0, 'banana');

-- 删除主键 k=1 的记录
DELETE FROM T WHERE k = 1;
```

#### 使用 `$changelog`

查询 Changelog 虚拟表以查看带元数据的所有行级变更：

**Flink SQL**

```sql
SET execution.runtime-mode = streaming;
SELECT * FROM T$changelog;
```

```text
+---------------+-------------+---------------------+---+-----+--------+
| _change_type  | _log_offset | _commit_timestamp   | k | v1  | v2     |
+---------------+-------------+---------------------+---+-----+--------+
| insert        |           0 | 2024-01-15 10:30:00 | 1 | 2.0 | apple  |
| update_before |           1 | 2024-01-15 10:35:00 | 1 | 2.0 | apple  |
| update_after  |           2 | 2024-01-15 10:35:00 | 1 | 4.0 | banana |
| delete        |           3 | 2024-01-15 10:40:00 | 1 | 4.0 | banana |
+---------------+-------------+---------------------+---+-----+--------+
4 rows in set
```

#### 使用 `$binlog`

查询 Binlog 虚拟表以查看包含更新前和更新后行镜像的变更：

**Flink SQL**

```sql
SET execution.runtime-mode = streaming;
SELECT * FROM T$binlog;
```

```text
+--------------+-------------+---------------------+---------------------+---------------------+
| _change_type | _log_offset | _commit_timestamp   | before              | after               |
+--------------+-------------+---------------------+---------------------+---------------------+
| insert       |           0 | 2024-01-15 10:30:00 | NULL                | (1, 2.0, apple)     |
| update       |           2 | 2024-01-15 10:35:00 | (1, 2.0, apple)     | (1, 4.0, banana)    |
| delete       |           3 | 2024-01-15 10:40:00 | (1, 4.0, banana)    | NULL                |
+--------------+-------------+---------------------+---------------------+---------------------+
3 rows in set
```

有关 Schema 详情、变更类型和启动模式选项，请参阅 [虚拟表](https://fluss.apache.org/docs/table-design/virtual-tables/) 文档。

## 自增列（Auto-Increment Column）

在 Fluss 中，自增列是一项自动生成唯一数值的特性，通常用于为每行数据创建唯一标识符。每次插入新记录时，自增列会自动分配一个递增的值，无需手动指定编号。

自增列的一个典型应用场景是加速高基数列的精确去重计数（Count Distinct）：可以使用自增列作为字典表中的唯一值列。与直接对 `STRING` 类型进行去重计数相比，对自增列的整型值进行去重计数有时可以将查询速度提升数倍甚至数十倍。

此外，Fluss 在 [Aggregation 合并引擎](https://fluss.apache.org/docs/next/table-design/merge-engines/aggregation/) 中通过内置的 `rbm32` 和 `rbm64` 聚合函数原生支持基于 RoaringBitmap 的聚合。这些函数经过专门优化，能够与自增整型列无缝协同。一种典型用法是创建一张字典表，通过自增列将原始标识符（如字符串或稀疏 ID）映射为紧凑、稠密的整型 ID，随后使用 `rbm32`（32 位 ID）或 `rbm64`（64 位 ID）将这些稠密 ID 聚合到 RoaringBitmap 中，从而在存储和查询执行阶段都实现高效的去重计数计算。

### 基本特性

#### 唯一性

Fluss 保证其在自增列中生成的值在整张表范围内唯一。

#### 单调性

为了提升分配自增 ID 的性能，TabletServer 上的每个表分桶都会在本地缓存一批自增 ID。在这种情况下，Fluss 无法保证自增列的值在全局严格单调递增，只能保证其值大致按时间顺序递增。

> [!NOTE]
> TabletServer 缓存的自增 ID 数量由表属性 `table.auto-increment.cache-size` 控制，默认值为 100,000。较大的缓存大小可提升自增 ID 的分配性能，但可能会降低自增列值的单调性。您可以根据具体需求为不同表配置不同的缓存大小，但该属性在建表后无法修改。

例如，创建一张名为 `uid_mapping`、包含 2 个分桶的表，并按如下方式插入五行数据：

**Flink SQL**

```sql
CREATE TABLE uid_mapping (
  user_id STRING,
  uid BIGINT,
  PRIMARY KEY (user_id) NOT ENFORCED
) WITH (
  'auto-increment.fields' = 'uid',
  'bucket.num' = '2'
);
```

**Flink SQL**

```sql
INSERT INTO uid_mapping (user_id) VALUES
  ('user1'), ('user2'), ('user3'), ('user4'), ('user5');
```

表 `uid_mapping` 中的自增 ID 并不是全局单调递增的，因为两个表分桶分别缓存了 `[1, 100000]` 和 `[100001, 200000]` 范围的自增 ID。

**Flink SQL**

```sql
SELECT * FROM uid_mapping LIMIT 10;
```

查询结果可能如下所示：

```text
+---------+--------+
| user_id |    uid |
+---------+--------+
|   user1 | 100001 |
|   user2 | 100002 |
|   user4 | 100003 |
|   user3 |      1 |
|   user5 |      2 |
+---------+--------+
```

### 限制

- 自增列仅可用于主键表。
- 不允许为自增列显式指定值；自增列的值只能隐式自动分配。
- 一张表只能包含一个自增列。
- 自增列的类型必须为 `INT` 或 `BIGINT`。
- Fluss 不支持指定自增列的起始值和步长。

### 结合 Lookup Join 构建字典表

通过将自增列与 Flink Lookup Join 中的 `lookup.insert-if-not-exists` 选项结合使用，您可以在流处理过程中自动构建字典表——当未查到某个键时，Fluss 会自动插入新行并分配自增 ID。这对于将高基数字符串标识符映射为紧凑整型 ID 以实现高效聚合非常有用。详细说明与示例请参阅 [Lookup Join - 不存在时插入（Insert If Not Exists）](https://fluss.apache.org/docs/engine-flink/lookups/#insert-if-not-exists)。

## 数据查询

对于主键表，Fluss 支持多种查询能力。

### 读取（Reads）

主键表的默认读取方式是先读取全量快照（Snapshot），再读取增量数据（Changelog）。即首先消费表的快照数据，随后继续消费表的 Changelog 数据。

也可以仅消费表的 Changelog 数据。更多详情请参阅 [Flink 读取](https://fluss.apache.org/docs/engine-flink/reads/)。

### 主键点查（Lookup）

Fluss 主键表支持按主键进行点查。如果该键存在于 Fluss 中，点查将返回唯一的一行数据。该能力常用于 [Flink Lookup Join](https://fluss.apache.org/docs/engine-flink/lookups/#lookup)。

### 前缀点查（Prefix Lookup）

Fluss 主键表还支持按主键的前缀子集进行前缀点查。与普通主键点查不同，前缀点查会基于主键前缀扫描数据，并可能返回多行结果。该能力常用于 [Flink 前缀 Lookup Join](https://fluss.apache.org/docs/engine-flink/lookups/#prefix-lookup)。
