<!-- Source: https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/ -->

# Streamhouse 与 Lakestream

**Streamhouse 是一种开放的、以表为中心的架构，将流处理、在线运营服务与分析工作负载统一到共享的湖仓原生数据底座之上。** 它围绕横跨实时新鲜数据与历史数据的可复用逻辑表来组织工作负载，使兼容的消费者能够直接共享持续维护的数据，而无需各自重新构建等价副本。![Streamhouse 架构图，展示独立的处理引擎、应用服务和分析引擎共享 Lakestream 表](https://fluss.apache.org/assets/images/Streamhouse-light-484bbff77fae644b5664064c906c52bf.png)![Streamhouse 架构图，展示独立的处理引擎、应用服务和分析引擎共享 Lakestream 表](https://fluss.apache.org/assets/images/Streamhouse-dark-f15367605cfa474474b330d9e917643b.png)

**Lakestream 是 Streamhouse 的开放表存储底座，将流中的新鲜数据与开放湖仓表中的历史数据统一为同一张逻辑表的不同新鲜度层级。** 共享元数据、托管分层（managed tiering）以及跨层级的受支持访问路径共同维系这一关联。

| 概念 | 职责 |
| --- | --- |
| **Streamhouse** | 更宏观的整体架构：包含存储、独立计算引擎、数据转换、查询与在线服务、Catalog、数据治理以及上层应用。 |
| **Lakestream** | 支撑上述工作负载运行的协同流湖一体存储底座。 |
| **Apache Fluss** | 实现这一底座具体落地的流式表存储层与湖仓集成能力。 |

## 从事件投递到可复用表

主题（Topic）组织的是记录的发布、保留、消费与回放；而表（Table）则通过共享的列定义、数据类型以及受支持的操作，使数据集能够被直接消费和使用。在支持主键的场景下，主键用于唯一标识数据行并定义更新与删除语义；仅追加表同样受益于明确的 Schema 定义和直接的表级访问能力。

在 Streamhouse 中，计算引擎读取共享表、执行转换计算，并将可复用的结果写回为另一张表。其他工作负载可以通过兼容的接口访问这份持续维护的结果。计算引擎仍然保有自身计算过程的所有权，包括窗口、定时器等私有执行状态。Catalog 负责使表可被发现，而数据治理则定义数据归属与访问权限。

## 横跨流与湖的单一逻辑表

Lakestream 在表的流式表示与湖仓表示之间统一协调表标识、Schema 及其语义解释。流式存储支持持续变更与高新鲜度访问；湖仓存储则支持高效的大规模扫描与更长周期的数据保留。

“新鲜度（Freshness）”描述的是每种数据表示在追赶持续流入的变更时所处的进度。一次新更新可能会修改一个已存在多年的键，而两种物理表示之间也可能存在数据重叠。因此，同一张逻辑表可以横跨多种存储引擎、数据布局以及物理副本。![Lakestream 底座通过共享元数据、托管分层与联合读取协调实时 Fluss 数据与历史湖仓数据](https://fluss.apache.org/assets/images/Lakestream-light-d2c13558c1017cd39d3fa6e835ec6a70.png)![Lakestream 底座通过共享元数据、托管分层与联合读取协调实时 Fluss 数据与历史湖仓数据](https://fluss.apache.org/assets/images/Lakestream-dark-88db3bcb1b6bc733a45bbf2a728818ac.png)

## 独立引擎与开放访问

计算引擎负责执行数据转换和查询，并将可复用的结果发布为共享表。应用程序则自主决定如何检索和使用这些结果。数据副本、缓存以及专用索引在特定场景下依然各有其独特价值。

计算引擎可以选择消费表的实时变更、读取已提交的湖仓数据，或通过受支持的联合读取（Union Read）集成同时合并读取流式数据与湖仓数据。仅兼容湖仓格式的引擎本身并不会自动具备联合读取能力。查询响应时间与数据新鲜度属于两个独立的关注点，共享表也并不意味着所有表和引擎之间存在同一时刻的全局同步快照。

## 延伸阅读

- [Fluss 架构](https://fluss.apache.org/docs/concepts/architecture/)：了解 Coordinator、TabletServer 及核心存储组件。
- [Lakestream 概览](https://fluss.apache.org/docs/streaming-lakehouse/overview/)：了解 Fluss 如何协调元数据、分层服务与数据读取。
- [表设计](https://fluss.apache.org/docs/table-design/overview/)：选择合适的表类型、分区与分桶策略。
- [Lakestream 快速入门](https://fluss.apache.org/docs/quickstart/lakehouse/)：使用 Docker 体验托管分层与联合读取 (Union Read)。
