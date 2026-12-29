<!-- Source: https://fluss.apache.org/docs/apis/client-support-matrix/ -->

# 客户端特性支持矩阵

Fluss 为用户提供了丰富的特性和原生数据类型。下表总结了各个 Fluss 客户端所支持的功能。

## 数据操作

这些数据操作位于 `TableAppend`、`TableScan`、`TableUpsert` 和 `TableLookup` 接口下。

| 表类型 | 操作 | [Java 客户端](https://fluss.apache.org/docs/apis/java/) | Rust 客户端 | Python 客户端 | C++ 客户端 |
| --- | --- | --- | --- | --- | --- |
| 日志表 | Append | ✔️ | ✔️ | ✔️ | ✔️ |
| 日志表 | Typed Append | ✔️ |  |  |  |
| 日志表 | Scan | ✔️ | ✔️ | ✔️ | ✔️ |
| 日志表 | Scan with Projection | ✔️ | ✔️ | ✔️ | ✔️ |
| 日志表 | Scan with Filter | ✔️ | ✔️ | ✔️ | ✔️ |
| 日志表 | Typed Scan | ✔️ |  |  |  |
| 日志表 | Batch Scan with Limit | ✔️ | ✔️ | ✔️ | ✔️ |
| 主键表 | Upsert | ✔️ | ✔️ | ✔️ | ✔️ |
| 主键表 | Upsert with Partial Update | ✔️ | ✔️ | ✔️ | ✔️ |
| 主键表 | Typed Upsert | ✔️ |  |  |  |
| 主键表 | Delete | ✔️ | ✔️ | ✔️ | ✔️ |
| 主键表 | Lookup | ✔️ | ✔️ | ✔️ | ✔️ |
| 主键表 | Prefix Lookup | ✔️ | ✔️ | ✔️ | ✔️ |
| 主键表 | Typed Lookup | ✔️ |  |  |  |
| 主键表 | Batch Scan with Limit | ✔️ | ✔️ | ✔️ | ✔️ |
| 主键表 | Batch Scan (Snapshot) | ✔️ |  |  |  |

> [!TIP]
>
> 更多详情请参阅[表概览](https://fluss.apache.org/docs/table-design/overview/)。

## 数据类型

各客户端对 Fluss 数据类型的支持情况如下：

| 数据类型 | [Java 客户端](https://fluss.apache.org/docs/apis/java/) | Rust 客户端 | Python 客户端 | C++ 客户端 |
| --- | --- | --- | --- | --- |
| BOOLEAN | ✔️ | ✔️ | ✔️ | ✔️ |
| TINYINT | ✔️ | ✔️ | ✔️ | ✔️ |
| SMALLINT | ✔️ | ✔️ | ✔️ | ✔️ |
| INT | ✔️ | ✔️ | ✔️ | ✔️ |
| BIGINT | ✔️ | ✔️ | ✔️ | ✔️ |
| FLOAT | ✔️ | ✔️ | ✔️ | ✔️ |
| DOUBLE | ✔️ | ✔️ | ✔️ | ✔️ |
| CHAR(n) | ✔️ | ✔️ | ✔️ | ✔️ |
| STRING | ✔️ | ✔️ | ✔️ | ✔️ |
| DECIMAL(p, s) | ✔️ | ✔️ | ✔️ | ✔️ |
| DATE | ✔️ | ✔️ | ✔️ | ✔️ |
| TIME | ✔️ | ✔️ | ✔️ | ✔️ |
| TIME(p) | ✔️ | ✔️ | ✔️ | ✔️ |
| TIMESTAMP | ✔️ | ✔️ | ✔️ | ✔️ |
| TIMESTAMP(p) | ✔️ | ✔️ | ✔️ | ✔️ |
| TIMESTAMP_LTZ | ✔️ | ✔️ | ✔️ | ✔️ |
| TIMESTAMP_LTZ(p) | ✔️ | ✔️ | ✔️ | ✔️ |
| BINARY(n) | ✔️ | ✔️ | ✔️ | ✔️ |
| BYTES | ✔️ | ✔️ | ✔️ | ✔️ |
| ARRAY<t> | ✔️ | ✔️ | ✔️ | ✔️ |
| MAP<kt, vt> | ✔️ | ✔️ | ✔️ | ✔️ |
| ROW<n0 t0, n1 t1, ...><br>ROW<n0 t0 'd0', n1 t1 'd1', ...> | ✔️ | ✔️ | ✔️ | ✔️ |

> [!TIP]
>
> 更多详情请参阅[数据类型](https://fluss.apache.org/docs/table-design/data-types/)。

## 管理操作（Admin Operations）

管理操作位于 `FlussAdmin` 接口下。

| 实体 | 操作 | [Java 客户端](https://fluss.apache.org/docs/apis/java/) | Rust 客户端 | Python 客户端 | C++ 客户端 |
| --- | --- | --- | --- | --- | --- |
| Database | CreateDatabase | ✔️ | ✔️ | ✔️ | ✔️ |
| Database | DropDatabase | ✔️ | ✔️ | ✔️ | ✔️ |
| Database | DatabaseExists | ✔️ | ✔️ | ✔️ | ✔️ |
| Database | GetDatabaseInfo | ✔️ | ✔️ | ✔️ | ✔️ |
| Database | ListDatabases | ✔️ | ✔️ | ✔️ | ✔️ |
| Database | AlterDatabase | ✔️ | ✔️ |  |  |
| Database | ListDatabaseSummaries | ✔️ | ✔️ |  |  |
| Table | CreateTable | ✔️ | ✔️ | ✔️ | ✔️ |
| Table | DropTable | ✔️ | ✔️ | ✔️ | ✔️ |
| Table | TableExists | ✔️ | ✔️ | ✔️ | ✔️ |
| Table | GetTableInfo | ✔️ | ✔️ | ✔️ | ✔️ |
| Table | GetTableSchema | ✔️ | ✔️ |  |  |
| Table | ListTables | ✔️ | ✔️ | ✔️ | ✔️ |
| Table | AlterTable | ✔️ | ✔️ |  |  |
| Table | GetTableStats | ✔️ | ✔️ |  |  |
| Partition | CreatePartition | ✔️ | ✔️ | ✔️ | ✔️ |
| Partition | DropPartition | ✔️ | ✔️ | ✔️ | ✔️ |
| Partition | ListPartitionInfos | ✔️ | ✔️ | ✔️ | ✔️ |
| Snapshot | GetKvSnapshotMetadata | ✔️ | ✔️ |  |  |
| Snapshot | GetLatestKvSnapshots | ✔️ | ✔️ |  |  |
| Snapshot | ListKvSnapshots | ✔️ | ✔️ |  |  |
| Snapshot | GetLatestLakeSnapshot | ✔️ | ✔️ | ✔️ | ✔️ |
| Snapshot | GetLakeSnapshot | ✔️ | ✔️ |  |  |
| Bucket | ListOffsets | ✔️ | ✔️ | ✔️ | ✔️ |
| Cluster | GetClusterHealth | ✔️ | ✔️ |  |  |
| Cluster | AlterClusterConfigs | ✔️ | ✔️ |  |  |
| Cluster | DescribeClusterConfigs | ✔️ | ✔️ |  |  |
| Cluster | Rebalance | ✔️ | ✔️ |  |  |
| Cluster | CancelRebalance | ✔️ | ✔️ |  |  |
| Cluster | ListRebalanceProgress | ✔️ | ✔️ |  |  |
| Server | GetServerNodes | ✔️ | ✔️ | ✔️ | ✔️ |
| Server | AddServerTag | ✔️ | ✔️ |  |  |
| Server | AddServerTagByRack | ✔️ |  |  |  |
| Server | RemoveServerTag | ✔️ | ✔️ |  |  |
| Server | RemoveServerTagByRack | ✔️ |  |  |  |
| ACL | CreateAcls | ✔️ | ✔️ |  |  |
| ACL | DropAcls | ✔️ | ✔️ |  |  |
| ACL | ListAcls | ✔️ | ✔️ |  |  |

## 数据湖格式

| 格式 | [Java 客户端](https://fluss.apache.org/docs/apis/java/) | Rust 客户端 | Python 客户端 | C++ 客户端 |
| --- | --- | --- | --- | --- |
| Iceberg | ✔️ |  |  |  |
| Lance | ✔️ | ✔️ |  |  |
| Paimon | ✔️ |  |  |  |

> [!TIP]
>
> 更多详情请参阅 [Lakestream](https://fluss.apache.org/docs/streaming-lakehouse/overview/)。
