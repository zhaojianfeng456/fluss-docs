<!-- Source: https://fluss.apache.org/docs/maintenance/operations/resource-protection/ -->

# 资源保护（Resource Protection）

Fluss 在 Coordinator 和 TabletServer 侧内置了保护机制，防止集群出现资源耗尽——例如本地磁盘空间写满，或 KV Leader 副本过度占用内存。各项保护机制相互独立，拥有各自的配置项，可分别调优或禁用。

## 数据盘写入保护

每台 TabletServer 会定期采样其本地数据盘的使用率，并在使用率超过配置阈值时拒绝客户端写入，以避免磁盘空间耗尽。当磁盘使用率回落至较低的恢复阈值时，写入会自动恢复。

仅拒绝客户端发起的写入请求（`appendLog` / `putKv`）——Follower 副本复制始终绕过此检查，以保障副本一致性。

### 启用与禁用

磁盘写入保护由三个选项控制，均按 TabletServer 配置：

**conf/server.yaml**

```yaml
# 高水位线：使用率达到该比例时拒绝写入（默认 0.85）
server.data-disk.write-limit-ratio: 0.85

# 低水位线：使用率降至该比例及以下时恢复写入（默认 0.80）
server.data-disk.write-recover-ratio: 0.80

# 本地磁盘使用率的采样间隔（默认 30s）
server.data-disk.check-interval: 30s
```

- `server.data-disk.write-limit-ratio` 必须严格大于 `server.data-disk.write-recover-ratio`，且不大于 `1.0`。将其设置为 `1.0` 可完全禁用磁盘使用率保护。
- 限制比例与恢复比例之间的差值提供了滞后区间（hysteresis），避免磁盘使用率在阈值附近波动时导致写入在拒绝与接受之间频繁切换。
- `server.data-disk.check-interval` 用于在响应速度与采样开销之间权衡——更短的间隔可缩小磁盘越过限制比例后仍允许写入的时间窗口，代价是更频繁地（在内存中、低开销地）执行磁盘使用率检查。

> [!TIP]
>
> 以上三个选项均支持动态更新，无需重启集群。如果需要同时调低两个比例，请在同一请求中完成，或先调低 `server.data-disk.write-recover-ratio`——否则中间状态可能因不合法而被拒绝。有关运行时修改集群配置的方法，请参阅[动态更新配置](https://fluss.apache.org/docs/maintenance/operations/updating-configs/)。

### 磁盘写满时的行为

当某台 TabletServer 的磁盘使用率达到 `server.data-disk.write-limit-ratio` 时，客户端写入将被拒绝并抛出可重试的 `DiskWriteLockedException`：

```text
TabletServer <id> has rejected writes because the data disk usage reached <usage>% (limit: <limit>%). Free up space or scale the cluster.
```

客户端可以安全重试——一旦磁盘使用率回落至 `server.data-disk.write-recover-ratio`，写入便会自动恢复。

当 TabletServer 处于磁盘写入保护状态时，它在选举新 Leader 时的优先级也会降低：`coordinator.offline-leader.retry-delay` 控制 Coordinator 在重新尝试将 Leader 选举到近期因这类临时条件被拒绝的 TabletServer 之前等待的时长，从而为磁盘留出恢复时间，再重新考虑让其承担 Leader 角色。

### 指标

每台 TabletServer 暴露以下指标：

| 指标 | 描述 |
| --- | --- |
| `diskUsageRatio` | 最近一次采样的本地数据盘使用率，范围为 `[0.0, 1.0]`。 |
| `diskWriteLocked` | 若 TabletServer 当前因磁盘压力拒绝写入则为 `1`，否则为 `0`。 |

## KV Leader 副本容量保护

Fluss 主要依赖 `max.bucket.num` 和 `max.partition.num` 来限制表元数据大小。但这些限制并不能直接防止集群创建过多的 KV Leader 副本——每个 KV Leader 副本都内嵌一个 RocksDB 实例并占用 TabletServer 的常驻内存，数量过多会增加发生内存溢出（OOM）的风险。

KV Leader 副本容量保护是一项 Coordinator 侧的准入保护机制：它根据 TabletServer 的内存估算整个集群的 KV Leader 副本总容量，并在新建 KV 表或分区会超出该容量时拒绝请求。

该功能**默认禁用**，属于高级/按需启用（opt-in）特性。启用时，基于空 KV Leader 副本的实测内存占用，推荐配置值为**每个 KV Leader 副本 8 MB**。如果你的实际负载测量出不同的单副本内存开销，请相应调整该值。

### 何时启用

在以下场景下可考虑启用该功能：

- 你的业务会动态创建 KV（主键）表或分区（例如通过自动分区或自助建表），并希望设置硬上限以防止 TabletServer 发生 OOM。
- 你已经观察到或希望防范 TabletServer 上累积的 KV Leader 副本超出其可用内存承载能力。

在以下场景下可以保持禁用：

- 集群中的 KV 表和分区数量较少、已知且稳定，容量规划已通过人工方式完成。
- 尚未在你的环境中测量单副本的实际内存开销——使用不准确的 `kv.leader-replica.memory-reserved` 值启用限制可能会导致合法的建表或建分区请求被拒绝。

### 启用与禁用

该功能完全由单个选项 `kv.leader-replica.memory-reserved` 控制：

**conf/server.yaml**

```yaml
# 禁用（默认）
kv.leader-replica.memory-reserved: 0

# 启用，采用推荐的单个 KV Leader 副本 8MB 估算值
kv.leader-replica.memory-reserved: 8mb
```

- `0`（默认值）完全禁用基于内存的 KV Leader 副本容量控制。
- 正值表示启用该功能，并在计算集群级容量时作为单个 KV Leader 副本的估算内存开销（详见下文[容量计算方式](#容量计算方式)）。
- 启用时推荐设置为 `8mb`，基于空 KV Leader 副本的实测内存占用。如果你的负载测量显示不同的单副本内存占用，请相应调优。
- 负值无效，在静态启动和动态重新配置时均会被拒绝。

> [!TIP]
>
> `kv.leader-replica.memory-reserved` 支持在不重启集群的情况下动态更新。有关运行时修改集群配置的方法，请参阅[动态更新配置](https://fluss.apache.org/docs/maintenance/operations/updating-configs/)。

### TabletServer 资源上报

为了估算集群总容量，CoordinatorServer 需要获知每台存活 TabletServer 的可用内存。默认情况下，每台 TabletServer 会从 cgroup 或操作系统信息中自动检测可用内存，并在注册时上报。CPU 容量也会一并上报（从 cgroup CPU 配额或 JVM 运行时自动检测），但目前仅用于资源上报展示，不参与 KV Leader 副本容量计算。

你可以显式覆盖自动检测到的值：

**conf/server.yaml**

```yaml
tablet-server.advertised-resource.cpu-cores: 8
tablet-server.advertised-resource.memory-size: 32gb
```

> [!NOTE]
>
> 这些选项仅控制 TabletServer 向 CoordinatorServer **通告（advertise）**的资源值，用于资源上报和 KV Leader 副本容量估算。它们不会配置 JVM 堆大小、预留内存、设置 cgroup CPU 配额或强制实施任何进程/容器资源限制。`tablet-server.advertised-resource.memory-size` 表示总可用容量，而非当前空闲内存。

### 容量计算方式

当 `kv.leader-replica.memory-reserved` 设置为正值时，CoordinatorServer 按以下方式计算容量：

1. 检查所有当前存活的 TabletServer。
2. 如果超过半数的 TabletServer 上报了内存值，则该限制**生效**；否则视为禁用——Coordinator 对集群内存缺乏足够可见性，无法安全估算容量。
3. 对于未上报内存的任何存活 TabletServer，Coordinator 使用**已上报内存的 TabletServer 的平均内存**进行替代。
4. 集群总估算内存等于所有已上报内存之和加上未上报服务器的替代平均内存。
5. `kvLeaderReplicaCapacity = totalEstimatedMemory / kv.leader-replica.memory-reserved`。

例如，当 `kv.leader-replica.memory-reserved: 8mb`，集群中有 4 台存活的 TabletServer，其中 3 台各上报 32GB 内存，1 台未上报内存：

- 4 台中有 3 台上报了内存（超过半数），因此限制生效。
- 未知服务器按已知服务器的平均值估算：32GB。
- 总估算内存 = 32GB × 4 = 128GB。
- 总容量 = 128GB / 8MB = 16,384 个 KV Leader 副本。

容量根据当前存活的 TabletServer 集合按需重新计算且不持久化；在 CoordinatorServer 成为 Leader 启动时以及每次检查建表或建分区请求时都会重新计算。

### 超出容量时的行为

当限制生效且某次 KV 表或分区创建请求（包括自动分区创建）会使集群中观测到的 KV Leader 副本数超过计算容量时，该请求将被拒绝并返回 `INSUFFICIENT_KV_LEADER_REPLICA_CAPACITY` 错误，客户端会收到 `InsufficientKvLeaderReplicaCapacityException`：

```text
Not enough KV leader replica capacity. observedKvLeaderReplicaCount=<count>, requestedKvLeaderReplicaCount=<count>, kvLeaderReplicaCapacity=<capacity>.
```

如果遇到该错误，你可以：

- 通过增加 TabletServer 数量或提升单台 TabletServer 的内存来扩容。
- 仅在现有估算值过低时才调大 `kv.leader-replica.memory-reserved`——无故调大该值会降低有效容量。
- 如需立即继续操作，可临时禁用限制（将 `kv.leader-replica.memory-reserved` 设为 `0`），之后重新调优再启用。

### 指标

CoordinatorServer 暴露两个 Gauge 指标用于监控：

| 指标 | 描述 |
| --- | --- |
| `kvLeaderReplicaCount` | 当前在整个集群中观测到的 KV Leader 副本数量。 |
| `kvLeaderReplicaCapacity` | 当前计算出的容量；若限制未启用则为 `-1`。 |

对比监控 `kvLeaderReplicaCount` 与 `kvLeaderReplicaCapacity`，即可在请求开始失败前提前预判集群是否接近容量上限。

### 示例：启用与禁用

**conf/server.yaml**

```yaml
# 步骤 1：按推荐的单个 KV Leader 副本估算值启用保护
kv.leader-replica.memory-reserved: 8mb

# 步骤 2（可选）：在 cgroup 可见性受限的 TabletServer 上覆盖自动检测的资源上报值
tablet-server.advertised-resource.memory-size: 64gb
tablet-server.advertised-resource.cpu-cores: 16

# 步骤 3：不再需要时禁用
kv.leader-replica.memory-reserved: 0
```
