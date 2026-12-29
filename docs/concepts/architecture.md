<!-- Source: https://fluss.apache.org/docs/concepts/architecture/ -->

# Fluss 架构

Apache Fluss 是一个以表（Table）形式对外暴露数据的分布式流式存储系统。它将用于持续消费的有序日志与用于更新和点查的键值存储相结合，并与远程文件系统及开放湖仓格式集成，以实现故障恢复与历史数据访问。

本章介绍这些组件如何协同工作，以及各自的职责对集群部署和运维的影响。关于 Fluss、独立计算引擎与湖仓之间更广泛的架构关系，请参阅 [Streamhouse 与 Lakestream](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/)。

## 架构概览

Fluss 集群将协调控制面与数据服务面分离。**CoordinatorServer** 负责管理元数据与副本分布，**TabletServer** 负责承载表数据并响应客户端读写请求，**ZooKeeper** 提供共享元数据存储与协调能力。远程存储用于保存分层的日志段和键值快照（Snapshot）；可选的湖仓集成则以开放湖仓格式持续维护表数据。![Fluss 架构图，展示 CoordinatorServer、TabletServer、Gateway 与湖仓分层](https://fluss.apache.org/assets/images/fluss-architecture-light-93da1326b068c6d7b8290348cc331e42.png)![Fluss 架构图，展示 CoordinatorServer、TabletServer、Gateway 与湖仓分层](https://fluss.apache.org/assets/images/fluss-architecture-dark-a40c3d8daecb8f37944b65edd1e5788b.png)

| 组件 | 职责 |
| --- | --- |
| CoordinatorServer | 管理数据库、表、分区、TabletServer 成员列表，以及分桶副本的分配与 Leader 选举。 |
| TabletServer | 承载分桶副本、处理数据读写请求、执行日志复制，并管理本地存储与后台存储任务。 |
| ZooKeeper | 存储集群元数据，并支持服务器注册与 Coordinator Leader 选举。 |
| 远程存储（Remote storage） | 在单个 TabletServer 之外持久化存储 Fluss 日志段和键值快照。 |
| 客户端与连接器 | 发现元数据、路由请求，并向应用程序和计算引擎暴露表级操作。 |
| Fluss Gateway | 提供无状态的 HTTP/REST 入口，支持元数据查询、DDL 及感知 Schema 的批量写入，内部通过原生客户端访问集群。 |
| 湖仓分层服务（Lakehouse tiering service） | 作为独立的 Flink 作业运行，为开启湖仓集成的表持续维护开放湖仓格式的数据副本。 |

Coordinator 仅参与元数据和管理类操作。一旦客户端发现了目标服务器信息，常规的表读写请求便直接发往 TabletServer，从而将数据流量与协调负载解耦。

## 表、分区与分桶

Fluss 通过三个相互关联的抽象来分布存储一张表：

- **表（Table）**：定义 Schema、表类型以及存储属性。
- **分区（Partition）**：配置后，按分区列的值（例如日期或地区）对数据行进行分组。每个分区都拥有自己的一组独立分桶。
- **分桶（Bucket）**：数据分布、日志有序性以及副本分配的基本单元。非分区表拥有唯一的一组分桶。
![分区主键表的布局示意图，展示分桶、LogTablet 日志段及 RocksDB 中的 KvTablet 存储](https://fluss.apache.org/assets/images/fluss-table-layout-light-be7aad19dea8387f6665c4da6de52c1d.png)![分区主键表的布局示意图，展示分桶、LogTablet 日志段及 RocksDB 中的 KvTablet 存储](https://fluss.apache.org/assets/images/fluss-table-layout-dark-244deba49de762ccfed7c688ca02f21f.png)

客户端根据表的数据分布规则选择目标分桶。主键表使用哈希分桶（hash bucketing），确保对同一主键的操作路由到同一个分桶；日志表既可以使用哈希分桶，也可以采用粘性（sticky）或轮询（round-robin）方式分配记录。有关配置与约束，请参阅 [分桶（Bucketing）](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/) 和 [分区（Partitioning）](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)。

### Tablet / 分桶（Bucket）

分桶（Bucket）描述的是表的逻辑切片，而 **Tablet** 则是该分桶在 TabletServer 上的物理存储表示。**LogTablet** 存储该分桶的有序日志。对于主键表，分桶 Leader 还会维护一个 **KvTablet** 来保存其键值状态。Leader 的 LogTablet 与 KvTablet 共同托管在同一节点上，从而在本地高效协调数据更新、点查与日志处理。

一个分桶的日志可以在不同的 TabletServer 上拥有多个副本。每个分桶有一个 Leader（负责处理客户端写入）以及若干 Follower 副本（负责拉取 Leader 的日志）。单个 TabletServer 通常承载大量分桶的副本，既可能是某些分桶的 Leader，也可能是另一些分桶的 Follower。

数据顺序仅在单个分桶内保证。不同分桶中的记录可以并发处理，因此应用程序不应假定存在全局表级的单一顺序。

## CoordinatorServer

CoordinatorServer 负责管理集群的控制平面：即让客户端与 TabletServer 就“数据归属何处”达成一致所需的元数据与调度决策。

其核心职责包括：

- **元数据管理**：创建和修改数据库、表与分区，并维护它们的 Schema 和配置属性。
- **服务器成员管理**：跟踪可用的 TabletServer 列表，并对节点上下线变化做出响应。
- **副本分配与 Leader 调度**：分配分桶副本，并在服务器不可用时协调 Leader 切换。
- **集群运维调度**：在节点扩容、维护或下线期间协调副本重分配与负载均衡。
- **存储协调**：记录已完成的键值快照和湖仓分层进度等元数据。

可以部署多个 CoordinatorServer 实例以实现高可用。它们借助 ZooKeeper 选举出一个活跃的 Coordinator，其余实例处于热备（standby）状态。发生 Leader 切换时，Coordinator Epoch 会标识新的 Leader，并隔离（fence）过期 Coordinator 的操作。

Coordinator 故障切换会短暂影响管理类操作。针对健康 TabletServer 的现有数据读写可以继续进行，但需要获取新元数据或变更副本分布的操作需等待 Coordinator 恢复可用。具体部署说明请参阅 [CoordinatorServer 高可用](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/#fluss-coordinatorserver-high-availability-ha-setup)。

## TabletServer

TabletServer 构成集群的数据服务层。它们接收所承载分桶的读写请求，管理本地日志与键值文件，执行日志复制，并承担快照生成与远程日志上传等后台任务。

一个分桶所使用的存储组件取决于其所属表的类型：

| 表类型 | LogStore | KvStore | 典型访问方式 |
| --- | --- | --- | --- |
| 日志表 | 存储追加写入的记录。 | 不使用。 | 追加事件并消费或回放日志。 |
| 主键表 | 存储用于流式消费和状态恢复的变更日志。 | 按主键维护当前行状态。 | Upsert 或删除行、按键点查以及消费变更流。 |

### LogStore

LogStore 为每个分桶维护一个仅追加的有序记录序列。每条记录都有对应的偏移量（Offset），用于标识其在该分桶日志中的位置，便于读取端跟踪消费进度或断点续读。日志在本地磁盘上按段（Segment）组织，较旧的日志段符合条件时可上传至远程存储。

对于日志表，日志中保存的是直接追加的数据；对于主键表，日志中记录的是服务端处理写入后生成的变更数据（Changelog），同时也作为键值状态恢复的历史依据。

Fluss 默认使用 Apache Arrow 作为日志存储格式。列式记录批次支持数据压缩与投影读取（projected read），使兼容的客户端能够仅请求所需的列。有关存储格式、列裁剪与压缩选项，请参阅 [日志表](https://fluss.apache.org/docs/table-design/table-types/log-table/)。

### KvStore

KvStore 基于 RocksDB 维护主键表的当前行状态。它支持基于主键的高效访问，并在新记录到达时应用表的合并规则。根据表配置，写入可以整行覆盖、仅更新指定列，或应用其他受支持的合并引擎。

当前状态与其变更历史分别服务于不同的访问模式：点查（lookup）按键获取最新行，而日志读取端按时间顺序消费变更。服务端协调这两种表示的更新，从而确保日志也可用于重建键值状态。

活跃的 KvTablet 仅维护在分桶 Leader 上。Follower 仅复制日志，而不维护等价的实时 KvTablet。Fluss 会定期将键值快照上传到远程存储，并在发生 Leader 切换时结合快照与日志回放来恢复状态。因此，快照新鲜度与日志回放量都会直接影响主键表的故障恢复耗时。

关于合并引擎、部分列更新以及变更数据流（Change Data Feed），请参阅 [主键表](https://fluss.apache.org/docs/table-design/table-types/pk-table/)。

## 读写路径

### 发现与路由

原生客户端从配置的引导服务器（bootstrap servers）启动，发现集群元数据，并解析目标表和分桶对应的负责服务器。客户端基于这些元数据路由操作请求，并在 Leader 切换或服务器可用性变化时自动刷新视图。

客户端必须能够连通集群对外广播（advertised）的服务器地址。如果应用所在网络仅能访问引导端点而无法访问解析得到的 TabletServer 地址，客户端仍将无法正常工作。有关监听器配置，请参阅 [分布式部署](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/)。

### 写入数据

对于**日志表**，客户端选择目标分桶、将记录打包成批次，并向分桶 Leader 发送追加请求。Leader 将批次追加到本地日志，Follower 则异步拉取新记录。写入何时返回完成取决于写入端的确认（acknowledgment）配置。

对于**主键表**，客户端按键将 Upsert 或 Delete 请求路由至对应分桶。分桶 Leader 按照表的合并规则计算写入结果，将产生的变更写入日志，并更新键值状态。经过复制的日志提供了重建该状态所需的完整历史。写入确认遵循配置的复制策略；而周期性快照上传属于独立的后台操作。

### 读取数据

Fluss 提供多种不同用途的读取路径：

| 访问路径 | 行为 |
| --- | --- |
| 日志扫描（Log scan） | 从指定偏移量开始读取分桶记录，并可持续消费新记录。对于主键表，读取的是变更历史。 |
| 主键点查（Primary key lookup） | 将主键路由到对应分桶，并从当前提供服务的键值状态中检索数据行。 |
| 快照扫描（Snapshot scan） | 通过支持该能力的客户端读取主键快照，并附带关联的日志位置以衔接后续变更消费。 |
| 远程日志读取（Remote log read） | 读取已从本地存储卸载至远程存储的保留日志数据。 |
| 联合读取（Union Read） | 通过受支持的湖仓集成，将已提交的湖仓数据与相关的 Fluss 实时数据合并读取。 |

日志消费者最多读取到分桶的**高水位线（High Watermark）**，即已提交日志数据的边界。该边界随着副本复制进度推进；对于主键表分桶，高水位线的推进还会与键值状态更新保持协调。不同分桶各自独立推进。

各访问路径的可用性取决于所用的客户端与引擎集成。选择 SDK 之前，请先查阅 [客户端支持矩阵](https://fluss.apache.org/docs/apis/client-support-matrix/)。

## 复制与恢复

### 日志复制与写入持久性

Fluss 根据表的副本因子（replication factor）复制每个分桶的日志。Leader 维护一个**同步副本集合（In-Sync Replica Set，ISR）**，其中包含满足同步要求的副本。落后的 Follower 会移出 ISR，并在追上进度后重新加入。

以下三个配置共同决定了写入的持久性与可用性：

| 配置项 | 作用 |
| --- | --- |
| `table.replication.factor` | 决定分配给表各分桶的日志副本数量。 |
| `client.writer.acks` | 决定写入端是不等待确认、仅等待 Leader 确认，还是等待所有同步副本确认。 |
| `log.replica.min-in-sync-replicas-number` | 设置使用 `acks=all` 写入时所需的最小同步副本数。 |

在 `acks=all` 模式下，写入会等待所有处于 ISR 中的同步副本确认，而非不顾健康状态等待全部已配置的副本。如果当前无法满足最小同步副本数要求，写入将会失败。因此，副本因子、确认策略和最小 ISR 必须综合规划；单靠副本数量本身并不能定义已确认写入的持久性保证。

同时，副本应当分散部署在架构所要求容忍的故障域中。如果多个进程副本共享同一台宿主机或同一块磁盘，其容错保护能力将十分有限。相关配置与分布控制请参阅 [服务端配置](https://fluss.apache.org/docs/maintenance/configuration/) 和 [均衡调度（Rebalancing）](https://fluss.apache.org/docs/maintenance/operations/rebalance/)。

### TabletServer 故障

当某台 TabletServer 发生故障时，Coordinator 会协调受影响分桶的 Leader 切换与副本变更。客户端会刷新元数据，并对新 Leader 重试符合条件的操作。

对于主键表分桶，新 Leader 在对外提供服务前还必须先准备好键值状态。正常的恢复路径是从远程存储拉取已完成的快照，再从快照记录的偏移量开始回放后续日志。若没有可用快照，恢复则依赖所需的完整日志历史仍然可用。快照新旧程度、保留的日志量以及存储带宽都会影响恢复耗时。

由湖仓支撑的历史分区采用独立的恢复路径，基于其湖仓数据及保留的变更日志进行恢复。适用范围与前提条件请参阅 [历史分区访问](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#historical-partition-access)。

## ZooKeeper

ZooKeeper 是当前 Fluss 部署架构的组成部分。它存储共享元数据，并支撑 Coordinator Leader 选举与服务器注册。Fluss 各进程借助这些信息发现集群成员并一致地协调状态变更。

ZooKeeper 仅保存协调与元数据状态；表记录由 TabletServer 及已配置的存储层保存。尽管如此，ZooKeeper 的高可用对于元数据操作和故障恢复仍然至关重要。请将其集群（ensemble）作为共享基础设施进行部署，并配置所有 Fluss 服务器使用同一个 ZooKeeper 命名空间。

## 远程存储

远程存储（例如 S3、HDFS 或其他受支持的文件系统）将存储能力扩展到单台 TabletServer 的本地磁盘之外，主要承担两项职责：

- **分层日志（Tiered logs）**：Fluss 异步上传符合条件的日志段，使历史记录在本地副本按保留策略清理后依然可供访问。
- **键值快照（Key-value snapshots）**：Fluss 持久化保存已完成的快照及其元数据，用于主键状态恢复以及供受支持的客户端执行快照扫描。

近期日志数据保留在本地磁盘以保障低延迟访问。远程日志保留、本地日志保留与快照保留各有其用途，应结合故障恢复与数据回放需求统筹配置。由于上传过程是异步的，远程存储并不能替代针对新写入记录的副本复制机制。

这些文件采用 Fluss 自身的存储表示格式，将它们上传到对象存储本身并不会自动生成 Iceberg、Paimon 或其他湖仓表。配置与生命周期细节请参阅 [远程存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/) 和 [文件系统配置](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)。

## 湖仓集成

对于启用了湖仓存储的表，独立的**分层服务（Tiering Service）**会作为 Flink 作业持续运行。它增量读取 Fluss 数据，写入所配置的开放湖仓格式，提交湖仓变更，并将对应的分层进度记录回 Fluss。

该进度将湖仓数据表示与 Fluss 日志中的具体偏移位置关联起来。兼容的读取端可利用该进度实现**联合读取（Union Read）**，将已提交的湖仓数据与相关的实时流数据无缝合并。直接读取湖仓表的引擎看到的是已提交的湖仓版本，其新鲜度取决于分层进度。

具体支持的行为因湖仓格式、表类型、计算引擎和执行模式而异。共享表元数据并不意味着所有表和引擎之间具备同一时刻的全局同步快照。集成模型与受支持的访问路径请参阅 [Lakestream 概览](https://fluss.apache.org/docs/streaming-lakehouse/overview/)、[分层服务](https://fluss.apache.org/docs/streaming-lakehouse/tiering-service/) 和 [联合读取](https://fluss.apache.org/docs/streaming-lakehouse/union-read/)。

## 客户端

应用程序可以通过原生客户端（包括 Java、Rust、Python 和 C++）或计算引擎集成（如 Flink 和 Spark）访问 Fluss。客户端对外提供表级与管理类操作接口；计算引擎则基于这些接口执行查询、Join、聚合及数据管道任务。

请根据应用需求从 [Java 客户端](https://fluss.apache.org/docs/apis/java/)、[客户端支持矩阵](https://fluss.apache.org/docs/apis/client-support-matrix/)、[Flink 集成](https://fluss.apache.org/docs/engine-flink/getting-started/) 或 [Spark 集成](https://fluss.apache.org/docs/engine-spark/getting-started/) 开始了解。

## Fluss Gateway

可选组件 **Fluss Gateway** 是一个无状态的 HTTP/REST 服务，使应用程序与 AI Agent 无需嵌入原生 Fluss 客户端即可发现表、查看 Schema、管理数据库和表，以及提交感知 Schema 的批量写入。支持的写入操作包括 Append、Upsert、部分列更新和 Delete。

Gateway 内部使用原生 Fluss 客户端：元数据与 DDL 操作发往 CoordinatorServer，写入请求则直接路由至相应的 TabletServer。它独立于 CoordinatorServer 和 TabletServer 运行，不保存任何会话、游标或回放状态。任意实例均可处理任意请求，因此 Gateway 可以在负载均衡器后独立于存储集群进行水平扩展。

1.0 预览版支持通过 HTTP/REST 执行元数据、DDL 和写入操作；记录读取、日志扫描以及主键或前缀点查仍需使用原生客户端或受支持的计算引擎集成。有关受支持的 API 范围，请参阅 [Fluss Gateway](https://fluss.apache.org/docs/gateway/)；有关部署和安全要求，请参阅 [部署 Fluss Gateway](https://fluss.apache.org/docs/install-deploy/deploying-gateway/)。

## 部署与运维考量

架构决策同时影响集群容量与故障恢复表现：

- **Coordinator 高可用**：部署 Standby Coordinator 并提供可靠的 ZooKeeper 集群，确保元数据与副本调度操作在单进程故障后能够顺利恢复。
- **TabletServer 容量规划**：综合考虑客户端流量、日志复制、RocksDB 后台维护、快照生成以及远程上传的叠加负载，合理规划本地磁盘、内存、CPU 与网络带宽。
- **分桶分布**：配置足够数量的分桶以满足并发度需求，并关注数据倾斜。增加服务器可扩展集群总容量，而执行均衡调度（Rebalancing）可将现有副本重新分布到新容量上。
- **扩缩容边界**：迁移分桶副本可调整物理分布；修改分区表的分桶数仅对未来新建分区生效，不会重新分布已有分区的数据。
- **存储与恢复**：持续监控副本健康状态、快照完成情况、远程日志上传以及湖仓分层进度。保留策略与快照策略应满足业务的数据回放与恢复需求。

具体部署步骤请继续阅读 [分布式部署](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/) 或 [Kubernetes 部署](https://fluss.apache.org/docs/install-deploy/deploying-with-helm/)。日常运维请参考 [均衡调度指南](https://fluss.apache.org/docs/maintenance/operations/rebalance/)、[监控指南](https://fluss.apache.org/docs/maintenance/observability/monitor-metrics/) 与 [安全概览](https://fluss.apache.org/docs/security/overview/)。
