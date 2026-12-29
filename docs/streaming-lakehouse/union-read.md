<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/union-read/ -->

# 联合读取（Union Read）

联合读取（Union Read）是启用了 Fluss 的 [Lakestream 架构基础](https://fluss.apache.org/docs/streaming-lakehouse/overview/)中受支持的数据访问路径。它结合已提交的数据湖数据以及关联的流式进度，从同一逻辑表的两层存储中读取所需数据。

## 概述

对于配置了 `'table.datalake.enabled' = 'true'` 的表，数据同时存在于两层存储中：

- **Fluss（热数据）**：以 Arrow 格式存储的亚秒级实时数据
- **数据湖（冷数据）**：以所配置的数据湖格式存储的历史数据

联合读取（Union Read）会透明地合并来自两层数据源的数据，在提供亚秒级新鲜度的同时覆盖完整的历史数据。

## 查询表

### 联合读取（Union Read，默认）

直接查询表即可同时读取 Fluss 和数据湖合并后的数据：

**Flink SQL**

```sql
-- 联合读取：合并实时 Fluss 数据与历史数据湖数据
SELECT * FROM my_table;

-- 聚合查询同样可跨两层数据源执行
SELECT COUNT(*), SUM(amount) FROM orders;
```

### 仅数据湖读取（Lake-Only Read）

对于通过 Fluss 数据湖 Catalog 暴露的格式（如 Paimon 和 Iceberg），可使用 `$lake` 后缀仅查询存储在数据湖中的数据：

**Flink SQL**

```sql
-- 仅数据湖读取：只查询已分层的数据
SELECT * FROM my_table$lake;

-- 访问数据湖格式特定的系统表
SELECT snapshot_id, total_record_count FROM my_table$lake$snapshots;
```

> [!NOTE]
>
> Fluss Catalog 目前尚未通过 `$lake` 后缀暴露仅 Hudi 表。如需进行仅 Hudi 读取，请使用 Hudi 原生 Catalog 或其他兼容 Hudi 的计算引擎。

仅数据湖查询适用于以下场景：

- 不要求实时数据新鲜度
- 需要访问特定数据湖格式的系统表
- 希望在大规模历史数据扫描中获得更优的查询性能

## 执行模式

联合读取（Union Read）同时支持批处理（batch）和流处理（streaming）两种模式：

### 批处理模式

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'batch';
SELECT SUM(total_price) FROM orders;
```

查询会合并来自数据湖和 Fluss 的记录，返回最新的结果。由于数据持续写入，多次执行可能会产生不同的输出。

### 流处理模式

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'streaming';
SELECT * FROM orders;
```

Flink 首先读取最新的数据湖 Snapshot，然后从与该 Snapshot 对齐的日志 Offset 开始切换至 Fluss 继续读取，从而保证精确一次（exactly-once）语义。

## 数据去重

对于**主键表**，联合读取（Union Read）会自动对具有相同主键的记录进行去重，如果 Fluss 中存在更新的版本，则保留来自 Fluss 的最新版本。

对于**日志表**（仅追加），联合读取（Union Read）直接拼接两层数据源的数据，不进行去重。

## 数据新鲜度

`table.datalake.freshness` 配置项用于控制数据分层到数据湖的频率：

**Flink SQL**

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY NOT ENFORCED,
    amount DECIMAL(15, 2)
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '1min'
);
```

- **更短的新鲜度**（例如 `30s`）：数据湖数据更接近实时，从 Fluss 读取的数据量更少
- **更长的新鲜度**（例如 `10min`）：由于生成的文件更大，数据湖读取性能更好，但从 Fluss 读取的数据量更多

## 数据保留

联合读取（Union Read）在数据保留方面的关键行为如下：

- **已过期的 Fluss 日志数据**（由 `table.log.ttl` 控制）：只要在过期前已完成分层，仍可通过数据湖访问
- **分区表中已清理的分区**（由 `table.auto-partition.num-retention` 控制）：只要在清理前已完成分层，仍可通过数据湖访问

## 引擎支持

| 引擎 | 联合读取（Union Read） | 仅数据湖读取（Lake-Only Read） |
| --- | --- | --- |
| Apache Flink | ✅ | ✅ 对于 Paimon/Iceberg 支持通过 `$lake` 后缀读取；仅 Hudi 读取请使用原生 Catalog |
| Apache Spark | ✅ | ✅ 通过原生数据湖连接器 |
| Trino | ❌ | ✅ 通过原生数据湖连接器 |
| StarRocks | ❌ | ✅ 通过原生数据湖连接器 |

有关 Spark 联合读取的用法，请参阅 [Spark - 读取](https://fluss.apache.org/docs/engine-spark/reads/#lake-enabled-tables-union-read)。

外部引擎可以通过原生数据湖格式连接器直接访问已分层的数据湖数据。具体示例请参阅对应的数据湖格式文档：

- [Paimon - 使用其他引擎读取](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/#reading-with-other-engines)
- [Iceberg - 使用其他引擎读取](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#reading-with-other-engines)
- [Hudi - 直接读取 Hudi 表](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/hudi/#read-hudi-tables-directly)
