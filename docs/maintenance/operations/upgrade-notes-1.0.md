<!-- Source: https://fluss.apache.org/docs/maintenance/operations/upgrade-notes-1.0/ -->

# 从 v0.9 升级到 v1.0 升级说明

本文档说明从 Fluss v0.9 升级到 v1.0 之前需要了解的配置、行为与兼容性变更。更早版本的升级说明可在[历史升级说明归档](https://fluss.apache.org/docs/maintenance/operations/upgrade-notes-archive/)中查看。

Fluss v1.0 是毕业成为 Apache 顶级项目（Top-Level Project）后的首个发行版。发布产物不再带有 `-incubating` 后缀；请相应更新你的下载脚本和依赖版本号。

## 升级计划

### 建议升级顺序

请按以下顺序进行升级。未使用湖仓表的部署可跳过第二步。

1. **升级所有客户端和连接器。** 此步骤让应用程序做好使用 v1.0 特性的准备，并确保在创建任何新格式（clean）湖表之前，湖读取器已能够同时处理旧格式（legacy）和新格式（clean）的湖表 Schema。
2. **升级分层服务（Tiering Service）。** 新版分层服务将继续为已有表写入旧格式 Schema，并为新建表写入新格式（clean）Schema。
3. **升级 Fluss 集群。** 逐个升级 TabletServer，每次重启后等待集群恢复，然后再升级 CoordinatorServer。滚动升级步骤请参阅[升级 Fluss 服务端版本](https://fluss.apache.org/docs/maintenance/operations/upgrading/#upgrading-the-fluss-server-version)。

对于湖仓部署，由于 FIP-27 引入了湖表 Schema 变更，必须先升级读湖连接器和存储插件，再升级分层服务，最后升级 Fluss 集群。兼容性矩阵与回滚限制请参阅[湖表 Schema 变更（FIP-27）](#湖表-schema-变更fip-27)。

### 升级期间的兼容性

v0.9 客户端可以继续在 v1.0 集群上运行现有负载，但需注意本页所述的权限与格式变更。该兼容性不涵盖新特性：全量 KV 扫描（full KV scan）、多表订阅（multi-table subscription）、日志过滤下推（log filter pushdown）、列统计信息（column statistics）以及 KV 快照租约（KV snapshot leases）均要求服务端和客户端同时升级至 v1.0。特别地，在所有服务端以及读取受影响表的所有客户端完成升级之前，请保持 `table.statistics.columns` 为未设置状态；详见[列统计信息与 V1 日志批次格式](#列统计信息与-v1-日志批次格式)。

### 升级后的 CoordinatorServer 高可用（HA）

完成集群升级后，你可以添加 v1.0 版本的 Standby CoordinatorServer。只需为其配置与现有 Coordinator 相同的 `zookeeper.address` 和 `zookeeper.path.root`，它们会自动参与 ZooKeeper Leader 选举，无需额外开启 HA 特性开关。

在首次升级单节点 CoordinatorServer 期间，该进程停止时建表等管理操作仍会不可用。添加 Standby 节点后，后续重启可实现自动故障转移（尽管 Leader 选举期间管理操作仍可能短暂不可用）。详见 [CoordinatorServer 高可用](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/#fluss-coordinatorserver-high-availability-ha-setup)。

## 权限认证变更

本节适用于启用了鉴权（authorization）的集群。

### 修改 ACL 需要 `ALL` 权限

自 v1.0 起，创建或删除 ACL 需要对目标资源拥有 `ALL` 权限。在之前的版本中，拥有 `ALTER` 权限的用户即可修改 ACL。

升级前，请检查所有调用 `createAcls`、`dropAcls`、`CALL sys.add_acl` 或 `CALL sys.drop_acl` 的用户、角色、脚本或自动化任务，并为升级后仍需管理 ACL 的主体授予 `ALL` 权限。

### 新增 `DESCRIBE` 权限检查

若干只读接口现在会检查 v0.9 中未检查的权限：

- `listOffsets` 需要对表拥有 `DESCRIBE` 权限。
- 如果主体对数据库或表缺少 `DESCRIBE` 权限，`databaseExists` 和 `tableExists` 将分别返回 `false`，以隐藏资源的存在性。为兼容 Flink Catalog 初始化，`default` 数据库豁免 `databaseExists` 权限检查。

如果升级后应用程序报告某个已有数据库或表不存在，请在重新创建资源前先检查其权限，并授予相应的 `DESCRIBE` 权限以恢复访问。详见[授权与 ACL](https://fluss.apache.org/docs/security/authorization/)。

## 集群配置变更

### 调低默认分桶数量上限

在 v1.0 中，`max.bucket.num` 的默认值从 `128000` 调整为 **4096**，以降低分桶分配元数据超出 ZooKeeper 数据包大小限制的风险。该限制应用于每张非分区表，或分区表的**每个分区**（而非所有分区的分桶总和）。

创建分桶数超过配置上限的表或分区将失败并抛出 `TooManyBucketsException`。已有的表和分区不会被调整大小或删除，但在已有表中创建新分区（包括自动分区创建）会受新上限约束。如果你的业务要求单表或单分区超过 4096 个分桶，请在升级前显式配置合适的 `max.bucket.num`。已有的显式配置将继续覆盖默认值。详见[服务端配置](https://fluss.apache.org/docs/maintenance/configuration/)。

### 远程存储目录配置

新增的 `remote.data.dirs` 选项支持配置多个远程存储位置；当同时配置了 `remote.data.dirs` 和 `remote.data.dir` 时，`remote.data.dirs` 优先生效。现有的单目录配置仍可继续工作；新集群建议使用 `remote.data.dirs`。

迁移现有集群时，请将旧的 `remote.data.dir` 值保留为 `remote.data.dirs` 中的**第一项**。未显式指定存储位置的既有数据将按此默认目录解析。例如，若旧值为 `s3://bucket-a/fluss`，则应配置为：

```yaml
remote.data.dirs: s3://bucket-a/fluss,s3://bucket-b/fluss
```

有关远程目录放置策略，请参阅[服务端配置](https://fluss.apache.org/docs/maintenance/configuration/#common)。

### 本地多盘配置

TabletServer 可通过 `data.dirs` 使用多块本地磁盘。如果同时配置了 `data.dirs` 和 `data.dir`，`data.dirs` 优先生效。若未设置 `data.dirs`，现有的 `data.dir` 仍作为唯一本地数据目录。除非希望启用多盘，否则无需更改配置；更改配置时请保持原有数据目录可用。详见[服务端配置](https://fluss.apache.org/docs/maintenance/configuration/)。

### AWS 凭证提供器迁移至 AWS SDK v2

自 v1.0 起，Fluss S3 文件系统插件通过 Hadoop 3.4.3 使用 AWS SDK for Java v2。

如果 `s3.aws.credentials.provider`、`s3a.aws.credentials.provider` 或 `fs.s3a.aws.credentials.provider` 显式引用了 AWS SDK v1 的提供器，请在升级前将其更新为对应的 AWS SDK v2 类：

| AWS SDK v1 提供器 | AWS SDK v2 提供器 |
| --- | --- |
| `com.amazonaws.auth.ContainerCredentialsProvider` | `software.amazon.awssdk.auth.credentials.ContainerCredentialsProvider` |
| `com.amazonaws.auth.EnvironmentVariableCredentialsProvider` | `software.amazon.awssdk.auth.credentials.EnvironmentVariableCredentialsProvider` |
| `com.amazonaws.auth.InstanceProfileCredentialsProvider` | `software.amazon.awssdk.auth.credentials.InstanceProfileCredentialsProvider` |
| `com.amazonaws.auth.WebIdentityTokenCredentialsProvider` | `software.amazon.awssdk.auth.credentials.WebIdentityTokenFileCredentialsProvider` |
| `com.amazonaws.auth.profile.ProfileCredentialsProvider` | `software.amazon.awssdk.auth.credentials.ProfileCredentialsProvider` |

自定义凭证提供器现在必须实现 `software.amazon.awssdk.auth.credentials.AwsCredentialsProvider`，而非 `com.amazonaws.auth.AWSCredentialsProvider`。实现类应通过 `resolveCredentials()` 提供凭证，而非 SDK v1 的 `getCredentials()` 和 `refresh()` 方法。

使用静态访问密钥（static access keys）或默认 AWS 凭证提供器链的部署无需更改配置。

### 活跃日志段保留滚动（Active Segment Retention Rollout）

从 v0.9 升级集群时，请在整个升级过程中保持 `log.retention.roll-active-segment.enabled` 为禁用状态。这是默认行为，因此升级前和滚动升级期间无需修改配置。

待所有 CoordinatorServer 和 TabletServer 均升级至 v1.0 且升级完成后，可通过动态集群配置更新启用该选项：

```sql
CALL sys.set_cluster_configs(
  config_pairs => 'log.retention.roll-active-segment.enabled', 'true'
);
```

启用该选项后，当非空活跃本地日志段的有效本地清理 TTL 过期且所有记录均已提交时，允许对其进行滚动（roll）。对于分层日志，有效 TTL 为 `table.log.local-ttl`；若未配置本地选项，则为 `table.log.ttl`。滚动后的日志段随后可上传至远程存储并在本地清理，从而避免低流量表上已过期的活跃日志段被无限期保留。

有关日志段生命周期请参阅 [TTL](https://fluss.apache.org/docs/table-design/data-distribution/ttl/)，有关分层日志保留策略请参阅[远程存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/)，有关其他动态更新方式请参阅[动态更新配置](https://fluss.apache.org/docs/maintenance/operations/updating-configs/#updating-cluster-configs)。

## Flink 连接器变更

### 新发现的分区默认从 Earliest 开始读取

在 v0.9 中，流作业运行期间动态发现的新分区会遵循 `scan.startup.mode`。当配置为 `latest` 时，这可能会跳过分区创建与被发现之间写入的记录。

在 v1.0 中，初始发现时已存在的分区仍遵循 `scan.startup.mode`，而之后新发现的分区在日志读取时会从最早偏移量（earliest）开始读取，即使 `scan.startup.mode` 为 `latest` 也是如此。处于 `full` 模式的主键表仍保留基于快照的初始化行为，并在没有可用快照时回退至 earliest。

此前依赖 `latest` 来跳过新发现分区中已写入记录的作业，升级后将会读取这些记录。请检查下游是否存在依赖跳过补录数据的假设。详见[起始读取位置](https://fluss.apache.org/docs/engine-flink/reads/#start-reading-position)。

### 移除分桶级 Source Reader 指标

`fluss.reader` 指标组中按分桶统计的 `currentOffset` Gauge 指标不再注册，包括非分区表的 `fluss.reader.bucket.<n>.currentOffset` 和分区表的 `fluss.reader.partition.<id>.bucket.<n>.currentOffset`。请更新引用了这些指标的仪表盘和告警规则。标准的 `currentFetchEventTimeLag` 指标仍可用于监控读取延迟；详见 [Flink Source 指标](https://fluss.apache.org/docs/maintenance/observability/monitor-metrics/#source-metrics)。

## 客户端与日志格式变更

### JAAS 配置仅限使用 `PlainLoginModule`

兼容性选项 `client.security.sasl.jaas.config` 现在仅接受 `org.apache.fluss.security.auth.sasl.plain.PlainLoginModule`。引用其他登录模块的配置将在客户端初始化 SASL 认证时失败并抛出 `AuthenticationException`。

建议同时配置 `client.security.sasl.username` 和 `client.security.sasl.password`，而非嵌入 JAAS 字符串；迁移到这些专用选项后请移除旧的 JAAS 选项。详见 [SASL 客户端配置](https://fluss.apache.org/docs/security/authentication/#sasl-client-side-configuration)。

### 列统计信息与 V1 日志批次格式

在日志表上设置 `table.statistics.columns` 会为新写入的 Arrow 日志批次启用列统计信息，并使用扩展的 **V1** 日志批次格式。v0.9 及更早版本的客户端无法解码这些批次。默认情况下该选项未设置，不收集统计信息，批次保持与 v0.9 兼容的 **V0** 格式。

> [!WARNING]
>
> 在启用 `table.statistics.columns` 之前，请先将所有 Fluss 服务端以及读取受影响表的所有客户端升级至 v1.0。仅升级集群是不够的。之后禁用该选项也不会将已经写入的 V1 批次转换回 V0 格式。

只有携带统计信息写入的批次才能受益于该优化，已有批次不会被重写。配置示例与支持的谓词请参阅[过滤下推（Filter Pushdown）](https://fluss.apache.org/docs/engine-flink/reads/#filter-pushdown)。

## 湖仓变更

### 新增 `datalake.enabled` 集群配置

自 v1.0 起，Fluss 引入集群级配置 `datalake.enabled`，用于控制集群是否就绪以创建和管理湖仓表。

#### 行为变更

Fluss 在湖仓表配置方面的行为由 `datalake.enabled` 和 `datalake.format` 的组合决定，具体规则如下：

- 若未设置 `datalake.enabled`，Fluss 默认沿用旧行为：此时仅配置 `datalake.format` 即会自动启用湖仓表。
- 若将 `datalake.enabled` 设置为 `false`，湖仓功能保持禁用。此时 `datalake.format` 为可选参数；若显式配置了 `datalake.format`，它会为新建表预先绑定指定的湖格式，为未来集成做好准备，但不会立即激活湖仓表。
- 若将 `datalake.enabled` 设置为 `true`，湖仓功能完全启用。此时必须严格提供 `datalake.format`，配置才能生效。

#### 推荐配置

要为集群启用湖仓表，请同时配置这两个选项：

```yaml
datalake.enabled: true
datalake.format: paimon
```

如果希望预先绑定湖格式但暂不启用湖仓表，可配置为：

```yaml
datalake.enabled: false
datalake.format: paimon
```

当希望新建表提前携带湖格式，同时推迟在集群级别启用湖仓功能时，此模式非常有用。后续将 `datalake.enabled` 设置为 `true` 后，在此配置下创建的表无需重建即可直接开启 `table.datalake.enabled`。

#### 现有部署注意事项

如果你的现有部署或内部脚本仅设置了 `datalake.format`，只要保持 `datalake.enabled` 未设置，它们将继续按旧行为正常工作。

对于新的配置示例和运维规范，建议显式同时配置 `datalake.enabled` 与 `datalake.format`。

### 历史分区访问

通过 `table.datalake.historical-partition.enabled` 启用的历史分区访问功能默认禁用，且目前仅支持**单分区键的自动分区 Paimon 表**。启用后，日志表和主键表均支持向已过期分区写入数据，点查（lookup）也可访问已过期分区的数据。修改此选项后，请重启需要历史分区访问的现有写入和查询作业，以便客户端加载更新后的表配置。详见[修改表属性](https://fluss.apache.org/docs/engine-flink/ddl/#set-properties)。

### 湖表 Schema 变更（FIP-27）

从本版本开始，Fluss 创建的湖表采用**纯净（clean）**物理 Schema，仅包含用户定义的列。早期版本会在每张湖表末尾追加三个系统列（`__bucket`、`__offset`、`__timestamp`）；新创建的表不再添加这些列。

该变更适用于 Paimon 和 Iceberg 湖格式。Hudi 湖存储从未在公开发布版本中暴露过，因此仅使用纯净布局，以下兼容性说明不适用于 Hudi。

#### 纯净布局与旧版布局（Clean and Legacy Layouts）

- **纯净布局（Clean layout）**：新创建的湖表仅包含用户列。
- **旧版布局（Legacy layout）**：由早期 Fluss 版本创建的湖表仍保留末尾三个系统列。

现有的旧版表**不会**被迁移，且仍可正常读写。Fluss 直接根据物理 Schema 检测布局——携带系统列的表按旧版处理，否则按纯净布局处理——因此两种布局可共存。分层服务会继续为已带有系统列的表写入旧版布局，并为新创建的表写入纯净布局。

名称 `__bucket`、`__offset` 和 `__timestamp` 仍保留供 Fluss 内部使用。系统列默认禁用；未来任何按需重新启用系统列的行为均不在 FIP-27 范围内。

#### 兼容性矩阵

| 组件 | 旧版表（Legacy tables） | 纯净表（Clean tables） |
| --- | --- | --- |
| 新版湖存储插件 / 读湖 Flink 连接器 | 可读 | 可读 |
| 新版分层服务 | 写入旧版布局 | 写入纯净布局 |
| 旧版分层服务 | 支持 | **不支持** — 不得处理纯净表 |
| 使用 `FULL` 启动模式的旧版 Flink 连接器 | 可读 | **不可读** |

使用 `FULL` 启动模式的旧版 Flink 连接器假定系统列存在，因此无法读取新建的纯净湖表。请注意，`FULL` 是 `scan.startup.mode` 的**默认值**，因此未显式设置启动模式的旧版连接器同样受影响——升级前审计作业时，切勿只检查显式配置了 `FULL` 的作业。读湖 Flink 连接器必须与其对应的湖存储插件一并升级。

正是基于上述兼容性矩阵，才必须在升级 Fluss 集群之前先升级读湖连接器和存储插件，再升级分层服务。请遵循[建议升级顺序](#建议升级顺序)，避免旧版读取器或分层服务遇到无法处理的纯净表。

#### 回滚限制

一旦创建了纯净湖表，回滚到旧版分层服务或旧版读湖连接器是**不安全**的：这些组件假定系统列存在，无法正确读写纯净表。由于纯净表无法透明地回滚为旧版布局，请在规划升级时充分考虑这一点。
