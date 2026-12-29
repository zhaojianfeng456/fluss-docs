<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/ -->

# 远程存储

与本地磁盘相比，远程存储通常指更具成本效益且具备容错能力的存储系统，例如 S3、HDFS、OSS 等。关于如何配置远程存储的更多详细信息，请参阅[文件系统](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)文档。

对于日志表，Fluss 使用远程存储来存放分层后的日志段数据。对于主键表，Fluss 使用远程存储来存放 Snapshot 以及用于 Changelog 的分层日志段。

Flink 的 [`remove_orphan_files`](https://fluss.apache.org/docs/engine-flink/actions/#remove_orphan_files) Action 可以清理远程存储中符合条件的孤立文件。有关清理范围和用法，请参阅该 Action 文档。

## 远程日志

作为一种流式存储，Fluss 中的数据主要通过尾部读取（tail reads）的方式进行流式消费。为了实现尾部读取的低延迟，Fluss 会将近期数据存储在本地磁盘中。但对于较旧的数据，为了降低本地磁盘成本，Fluss 会将数据从本地异步迁移到远程存储（如 S3、HDFS 或 OSS）。

### 远程日志相关的集群配置

默认情况下，Fluss 每隔 1 分钟将本地日志段复制到远程存储。该时间间隔由配置项 `remote.log.task-interval-duration` 控制。如果不想将日志段复制到远程存储，可以将 `remote.log.task-interval-duration` 设置为 0。

下表列出了所有用于在集群级别控制日志段分层行为的配置项：

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| remote.log.task-interval-duration | Duration | 1min | 远程日志管理器运行定时任务（如复制日志段、清理远程日志段、删除本地日志段等）的时间间隔。如果设为 `0s`，则表示禁用远程日志存储。 |
| remote.log.index-file-cache-size | MemorySize | 1gb | 在本地存储中分配用于缓存从远程存储拉取的索引文件的总空间大小。 |
| remote.log-manager.thread-pool-size | Integer | 4 | 用于调度复制日志段、拉取远程日志索引以及清理远程日志段等任务的线程池大小。 |
| remote.log.data-transfer-thread-num | Integer | 4 | 服务端用于传输（下载和上传）远程日志文件（包括数据文件、索引文件和远程日志元数据文件）的线程数。 |

### 远程日志相关的表配置

已滚动（rolled）的本地日志段复制到远程存储后，即可被删除以减少本地磁盘占用。尚未复制的日志段永远不会触发本地 TTL 清理。

使用以下表选项控制本地保留策略：

- `table.log.local-ttl` 控制基于 TTL 的清理。未配置时默认继承 `table.log.ttl`。将其设为 `0ms` 可禁用基于 TTL 的本地清理。当两个 TTL 均为正值时，本地 TTL 必须小于或等于 `table.log.ttl`。
- `table.log.tiered.local-segments` 保留指定数量的近期本地日志段，使其免受基于数量的清理（默认值为 2）。超出该数量的已复制日志段即使在本地 TTL 到期之前也可以被删除。

这两种清理策略相互独立：已复制的本地日志段在超出配置的段数量，或其本地 TTL 到期时，均可被删除。

`table.log.ttl` 独立控制表日志数据（包括其远程副本）的保留时间。有关活跃本地日志段经历滚动、上传、本地清理和远程过期的完整生命周期，请参阅 [TTL](https://fluss.apache.org/docs/table-design/data-distribution/ttl/)。服务端的远程日志设置请参阅[服务端配置](https://fluss.apache.org/docs/maintenance/configuration/#log-tiered-storage)。

## 主键表的远程 Snapshot

在 Fluss 中，一张主键表会分布到多个分桶中。对于主键表的每个分桶，Fluss 在本地磁盘中始终只保留一个副本，没有 Follower 副本。

因此，为了应对本地磁盘永久损坏的容错需求，Fluss 会定期为主键表副本创建 Snapshot 并上传到远程存储。Snapshot 会记录执行快照时下一条未读取的 Changelog 对应的 Log Offset。当持有该副本的机器发生故障时，Fluss 可以在其他存活机器上通过从远程存储下载 Snapshot 并应用自上次 Snapshot 以来的 Changelog 来恢复该副本。

此外，借助 Snapshot 和一致的 Log Offset，Fluss 客户端可以从全量读取阶段（读取 Snapshot）无缝切换到增量阶段（从一致的 Log Offset 订阅 Changelog），且不会出现任何数据重复或丢失。

### 远程 Snapshot 相关的集群配置

下表列出了所有用于在集群级别控制 Snapshot 行为的配置项：

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| kv.snapshot.interval | Duration | 10min | 对 KV 数据执行周期性 Snapshot 的时间间隔。 |
| kv.snapshot.scheduler-thread-num | Integer | 1 | 服务端用于为所有副本调度 KV 数据 Snapshot 的线程数。 |
| kv.snapshot.transfer-thread-num | Integer | 4 | 服务端用于传输（下载和上传）KV Snapshot 文件的线程数。 |
| kv.snapshot.num-retained | Integer | 2 | 保留的已完成 Snapshot 的最大数量。建议将其设置为较大的值，以避免客户端仍在读取 Snapshot 时服务端将其删除。 |
