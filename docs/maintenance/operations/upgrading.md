<!-- Source: https://fluss.apache.org/docs/maintenance/operations/upgrading/ -->

# 升级与兼容性

作为一种在线存储服务，Fluss 通常设计用于长期稳定运行（往往跨越数年）。与所有长期运行的服务一样，Fluss 需要持续维护，包括修复缺陷、引入改进以及将应用迁移到更新版本的 Fluss 集群。在我们的代码设计过程中，我们非常重视兼容性，以确保任何更新或变更都能无缝集成，不会破坏系统的现有功能或稳定性。

本文档详细介绍了如何升级 Fluss 服务端，以及不同版本的 Fluss 客户端与 Fluss 服务端之间的兼容性信息。

## 升级 Fluss 服务端版本

本节概述跨版本升级 Fluss 的通用流程。对于服务端升级，建议采用滚动升级（rolling upgrade）方式：先逐个升级所有 `TabletServer`，然后再升级 `CoordinatorServer`。

> [!NOTE]
>
> 1. 在服务端升级过程中，集群的读写操作不受影响。
> 2. 如果仅部署单个 `CoordinatorServer`，在其升级期间建表等管理操作将不可用。为避免此问题，请部署多个 `CoordinatorServer` 实例（参见 [CoordinatorServer 高可用](https://fluss.apache.org/docs/next/install-deploy/deploying-distributed-cluster/#fluss-coordinatorserver-high-availability-ha-setup)）并逐个升级。

以下是在[分布式集群](https://fluss.apache.org/docs/next/install-deploy/deploying-distributed-cluster/)上将 Fluss 服务端从 0.6 升级到 1.0.0 的示例：

### 下载并配置 Fluss

1. 首先，下载 1.0.0 版本的 Fluss 二进制安装包：

```shell
tar -xzf fluss-1.0.0-bin.tgz
cd fluss-1.0.0/
```

2. 如果需要启用[湖仓存储](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/)，需先准备数据湖所需的 JAR 文件。详情请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。
3. 接下来，将 0.6 版本的配置项（`fluss-0.6/conf/server.yaml`）复制到新的配置文件（`fluss-1.0.0/conf/server.yaml`）中。可根据需要添加 1.0.0 版本引入的新配置项以体验新特性。

### 逐个升级 TabletServer

对每台 `TabletServer` 依次执行以下步骤进行升级：

**停止一台 TabletServer**

```shell
./fluss-0.6/bin/tablet-server.sh stop
```

**启动新版本的 TabletServer**

```shell
./fluss-1.0.0/bin/tablet-server.sh start
```

**等待集群恢复后再升级下一台 TabletServer**

重启一台 TabletServer 后，应等待集群完全恢复后再继续升级下一台。升级过快可能导致多台服务器同时处于未恢复状态，从而破坏 min-ISR 保障并影响数据可用性。

你可以使用 **Cluster Health API** 监控集群的健康状态：

```java
Admin admin = connection.getAdmin();

ClusterHealth health = admin.getClusterHealth().get();
System.out.println("Status: " + health.getStatus());
System.out.println("Replicas: " + health.getInSyncReplicas() + "/" + health.getNumReplicas());
System.out.println("Leaders: " + health.getActiveLeaderReplicas() + "/" + health.getNumLeaderReplicas());

if (health.getStatus() == ClusterHealthStatus.GREEN) {
    // 可以安全地继续升级下一台 TabletServer
}
```

该 API 返回以下健康指标：

| 字段 | 含义 |
| --- | --- |
| `status` | 集群健康状态：`GREEN`（所有副本均同步且所有 Leader 活跃）、`YELLOW`（所有 Leader 活跃，部分 Follower 未同步）、`RED`（部分 Leader 不活跃） |
| `numReplicas` | 所有分桶已分配的副本总数 |
| `inSyncReplicas` | 所有分桶中处于同步状态（in-sync）的副本总数 |
| `numLeaderReplicas` | Leader 槽位总数（每个分桶一个） |
| `activeLeaderReplicas` | 活跃 Leader 数量（Leader 存活且已确认） |

请等待状态变为 `GREEN` 后再升级下一台 TabletServer。`GREEN` 表示所有副本均已同步且所有 Leader 均处于活跃状态，即集群已完全恢复。

> [!TIP]
>
> 对于 Kubernetes 部署，可以在 Helm Chart 中启用 Cluster Health API 就绪探针（readiness probe）以自动执行此检查。详情请参阅[使用 Helm Chart 部署 — Cluster Health 就绪探针](https://fluss.apache.org/docs/next/install-deploy/deploying-with-helm/#cluster-health-readiness-probe)。

### 升级 CoordinatorServer

所有 `TabletServer` 升级完成后，按以下步骤升级 `CoordinatorServer`：

**停止 CoordinatorServer**

```shell
./fluss-0.6/bin/coordinator-server.sh stop
```

**启动新版本的 CoordinatorServer**

```shell
./fluss-1.0.0/bin/coordinator-server.sh start
```

完成此步骤后，服务端升级即告完成。

## Fluss 客户端与 Fluss 服务端之间的兼容性

Fluss 客户端与 Fluss 服务端之间的兼容性如下表所示：

|  | Server 0.7 | Server 0.8 | Server 0.9 | 限制说明 |
| --- | --- | --- | --- | --- |
| Client 0.7 | ✔️ | ✔️ | ✔️ |  |
| Client 0.8 | ✔️ | ✔️ | ✔️ |  |
| Client 0.9 | ✔️ | ✔️ | ✔️ |  |

## 升级 Fluss 数据湖分层服务（Datalake Tiering Service）

### 行为变更

自 Fluss 0.8 起，数据湖分层过程中的自动压缩（auto-compaction）功能默认**禁用**。压缩操作不再作为分层流程的一部分自动触发。

| 版本 | 行为 |
| --- | --- |
| **旧版本（v0.7 及更早）** | 分层期间默认启用自动压缩 |
| **Fluss 0.8+** | **默认禁用自动压缩**。分层服务仅专注于数据搬运；压缩功能必须显式开启。 |

### 如何启用压缩

若要保持之前的行为并启用自动压缩，必须在每张表的表选项中手动配置 `table.datalake.auto-compaction = true`。

**重要提示**：这是一项表级配置。此设计提供了细粒度控制，使你可以根据每张表的具体性能和存储需求分别管理压缩策略。

### 变更原因与收益

引入此变更旨在显著提升数据湖分层服务的核心稳定性与性能：

- **增强稳定性与性能**：压缩是一项资源密集型操作（消耗大量 CPU/IO），可能给分层服务带来沉重压力。通过默认禁用自动压缩，服务可以将全部资源专注于核心职责：可靠且高效地搬运数据，从而为所有用户带来更稳定、可预测且流畅的分层体验。
- **细粒度控制与灵活性**：此变更赋予用户根据自身需求自主选择的权利。你现在可以按表级别决定存储效率（通过压缩实现）与计算资源分配之间的最佳平衡。
