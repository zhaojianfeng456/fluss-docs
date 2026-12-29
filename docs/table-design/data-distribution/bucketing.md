<!-- Source: https://fluss.apache.org/docs/table-design/data-distribution/bucketing/ -->

# 分桶（Bucketing）

分桶策略是一种数据分布技术，将表数据划分为多个小块并分布到多台主机和服务上。

在创建 Fluss 表时，可以通过为表设置 `'bucket.num' = '<num>'` 属性来指定分桶数量，更多详情请参阅 [DDL](https://fluss.apache.org/docs/engine-flink/ddl/)。对于分区表，可以通过 `ALTER TABLE SET ('bucket.num' = '<num>')` 修改 `bucket.num` —— 新值将应用于此后新创建的分区，而已有分区保留其原有的分桶数。有关完整语义、示例和约束，请参阅[调整未来分区的分桶数](#rescaling-bucket-count-for-future-partitions)。目前，Fluss 支持 3 种分桶策略：**哈希分桶（Hash Bucketing）**、**粘性分桶（Sticky Bucketing）**和**轮询分桶（Round-Robin Bucketing）**。主键表仅允许使用**哈希分桶**；日志表默认使用**粘性分桶**，但也可以使用另外两种分桶策略。

## 哈希分桶（Hash Bucketing）

**哈希分桶**常见于 OLAP 场景。其优点是能够将数据非常均匀地分布到多个节点，充分利用分布式计算能力，并具备良好的可扩展性（扩缩容分桶或集群）以应对海量数据。

**用法**：为表设置 `'bucket.key' = 'col1, col2'` 属性以指定哈希分桶的分桶键。主键表默认使用主键（去除分区键）作为分桶键。

## 粘性分桶（Sticky Bucketing）

**粘性分桶**在向日志表写入记录时能够形成更大的批次并降低延迟。发送完一个批次后，粘性分桶会切换到下一个分桶。随着时间推移，记录会均匀分布到所有分桶中。粘性分桶是日志表的默认分桶策略。这一点非常重要，因为日志表底层使用 Apache Arrow 作为数据格式，而 Arrow 在大批次场景下效率极高。

**用法**：为表设置 `'client.writer.bucket.no-key-assigner'='sticky'` 属性以启用该策略。主键表不支持该策略。

## 轮询分桶（Round-Robin Bucketing）

**轮询分桶**是一种简单的策略，在写入每条记录之前随机（轮询）选择一个分桶。该策略适用于数据分布相对均匀、无数据倾斜的场景。

**用法**：为表设置 `'client.writer.bucket.no-key-assigner'='round_robin'` 属性以启用该策略。主键表不支持该策略。

## 调整未来分区的分桶数

从 Fluss 1.0 开始，分区表的分桶数可以在运行时进行修改：

**Flink SQL**

```sql
ALTER TABLE my_part_table SET ('bucket.num' = '8');
```

### 语义

对于分区表，`bucket.num` 表示**待创建分区的默认分桶数**：每个分区在创建的那一刻会获取当前表级别的 `bucket.num` 作为自身的分桶数，并在其整个生命周期内保持该数量不变。因此，修改 `bucket.num`：

- 仅适用于修改之后创建的分区——每个新分区都会以新的分桶数创建；
- 永远不会改动已有分区——已有分区保留原有的分桶数，**不会发生任何数据重分布或数据湖文件重写**；
- 不会影响已经为未来日期预创建的分区（包括由自动分区预创建的分区）：预创建的分区属于已有分区，会保留其创建时的分桶数。

增加和减少分桶数均受支持。由于单个分区的分桶数是不可变的，该语句仅改变未来分区的形态，永远不会改变已有数据的存储布局。

该规则统一适用于所有三种分区创建策略（参见 [分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)）：

- **手动显式创建的分区**（`ALTER TABLE ... ADD PARTITION`）采用执行 `ADD PARTITION` 语句时的表级 `bucket.num`；
- **自动创建的分区**采用自动分区任务预创建该分区时（例如定期检查并预创建次日分区时）的当前值——而不是该分区数据时间对应的当前值；
- **动态创建的分区**采用该分区的第一条记录在写入路径触发创建时的当前值。

在所有三种情况下，起决定作用的是**创建时刻**，而非分区的数据时间：分区一旦创建即固化其分桶数并永久保持。

### 示例

以下完整示例创建了一张分区日志表，将其分桶数从 2 调整为 4，并演示新旧分区各自保持其分桶数。

**Flink SQL**

```sql
-- 一张默认以 2 个分桶创建分区的分区表
CREATE TABLE order_events (
  dt STRING,
  order_id BIGINT,
  amount INT
) PARTITIONED BY (dt) WITH (
  'bucket.num' = '2'
);

-- 该分区以 2 个分桶创建并永久保持
ALTER TABLE order_events ADD PARTITION (dt = '2026-01-01');
INSERT INTO order_events VALUES ('2026-01-01', 1001, 50), ('2026-01-01', 1002, 75);

-- 调整分桶数：此后创建的分区将拥有 4 个分桶。
-- 分区 2026-01-01 不会改变，仍然拥有 2 个分桶。
ALTER TABLE order_events SET ('bucket.num' = '4');

-- 该分区以 4 个分桶创建
ALTER TABLE order_events ADD PARTITION (dt = '2026-02-01');
INSERT INTO order_events VALUES ('2026-02-01', 2001, 30);

-- 调小分桶数同理：此后创建的未来分区将拥有 3 个分桶
ALTER TABLE order_events SET ('bucket.num' = '3');

-- 写入已有分区的数据仍会路由到各分区自身的分桶，
-- 无论当前表级默认值是多少：该行落入 2026-01-01 的 2 个分桶中……
INSERT INTO order_events VALUES ('2026-01-01', 1003, 60);
-- ……该行落入 2026-02-01 的 4 个分桶中。两者都不等于当前默认值 3
INSERT INTO order_events VALUES ('2026-02-01', 2002, 40);

-- 跨新旧分区读取无需任何特殊处理：
-- 每个分区按自身的分桶范围进行读取
SELECT * FROM order_events;
```

上述 `SELECT` 会从包含混合分桶数的表中返回全部五行数据——其中三行来自 2 分桶的分区 `2026-01-01`，两行来自 4 分桶的分区 `2026-02-01`。注意上面的两条 `INSERT` 语句：尽管两个分区的分桶数均不等于当前表级默认值 3，它们仍然正常接收写入，且每次写入都按目标分区自身的分桶数路由。无论是写入路径还是读取路径，对于混合分桶数都无需任何特殊处理。

### 查看分桶数

`SHOW CREATE TABLE` 返回当前的表级 `bucket.num`，即未来分区的默认分桶数：

**Flink SQL**

```sql
SHOW CREATE TABLE order_events;
```

要查看每个分区的实际分桶数，请使用 [`sys.list_partition_infos`](https://fluss.apache.org/docs/engine-flink/procedures/#list_partition_infos) 存储过程：

**Flink SQL**

```sql
CALL sys.list_partition_infos('my_db', 'order_events');
```

它会为每个分区返回一行，包含分区 ID、分区名以及该分区的实际分桶数。对于上述调整分桶数后的表，结果如下所示：

```sql
+I[1001, 2026-01-01, 2]
+I[1002, 2026-02-01, 4]
```

不使用 Flink SQL 的客户端也可以通过 `Admin#listPartitionInfos` Java API 获取相同信息。

### 它不是什么

- **它不是对已有分区的数据重分布。**已有分区会保持其原有布局；目前不支持对已有分区的数据进行重分布。
- **它不会改变 Flink 作业并行度。**分桶数与读写该表的 Flink 作业并行度相互独立。

### 约束条件

- 仅支持**分区表**。对非分区表修改 `bucket.num` 会被拒绝；调整非分区表的分桶数需要对其数据进行重分布，目前尚不支持。
- 使用 Aggregation 合并引擎（`'table.merge-engine' = 'aggregation'`）的表会被拒绝：此类表通过撤销恢复（Undo Recovery）从 Checkpoint 恢复，依赖 Bucket Shuffle 保持每个写入 Subtask 对应固定分桶，而调整分桶数会破坏运行中 Flink 作业的这一保证。
- 启用了历史分区（`'table.datalake.historical-partition.enabled' = 'true'`）的表会被拒绝。
- 在启用了数据湖集成的表中，目前仅支持 **Paimon**；新的分桶数会在同一条 `ALTER TABLE` 语句中同步传播到 Paimon 表。有关数据湖侧的详细信息，请参阅 [Paimon](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/)。
- 新值必须在 `[1, max.bucket.num]` 范围内（默认上限为 4096）。将其设置为与当前相同的值为无操作（no-op）。
- 修改分桶数要求 Fluss 服务端和 Flink 连接器均为 1.0 或更高版本。分桶数修改使用了较新的 `ALTER TABLE` 请求协议版本：旧版连接器完全不支持修改 `bucket.num`，会在客户端直接拒绝该语句；新版连接器连接旧版服务端时，则会在发送请求前因不支持版本而报错。
- 在极少数情况下，跨越变更期间仍在运行的写入作业在首次向变更后刚创建的分区写入时可能会失败；失败的记录不会被发送，并在重试时成功。

### 与运行中作业的交互

修改 `bucket.num` 不会停止或阻塞写入端。Fluss 依据目标分区的**实际**分桶数路由每条记录，因此运行中的作业会继续正确地写入新旧分区，读取端也会按每个分区自身的分桶范围读取数据。

需要注意一点：启用了 Bucket Shuffle 的 Flink Sink 作业会在作业启动时捕获表级分桶数，并用它来将记录分发到各个写入 Subtask。如果作业在变更期间持续运行，它会按照**旧的**分桶数分发新分区的记录：数据仍会落入正确的分桶，但同一个分桶的记录可能分散在多个写入 Subtask 上，从而降低攒批效率和有效写入并行度，直到作业重启。修改 `bucket.num` 后，建议重启受影响的 Flink Sink 作业（例如从 Savepoint 重启），以便 Shuffle 采用新的分桶数。
