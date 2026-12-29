<!-- Source: https://fluss.apache.org/docs/maintenance/configuration/ -->

# 服务端配置

所有配置均可在 Fluss 配置文件 `conf/server.yaml` 中进行设置。

配置会在 Fluss 进程启动时解析并生效。大多数配置文件的更改都需要重启相关进程。支持动态更新的配置项列在[更新配置](https://fluss.apache.org/docs/maintenance/operations/updating-configs/#updating-cluster-configs)文档中。

用户可以按 `key: value` 的格式组织配置，例如：

**conf/server.yaml**

```yaml
default.bucket.number: 8
default.replication.factor: 3
remote.data.dir: /home/fluss/data
remote.fs.write-buffer-size: 10mb
auto-partition.check.interval: 5min
```

服务端配置指用于指定服务器运行参数的一组配置项。大多数设置只能在集群启动时配置。下方明确标注为支持动态更新的配置项，可以在 Fluss 集群运行期间进行修改。

## 通用配置

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| bind.listeners | String | (None) | 服务端用于绑定并接受连接的网络地址和端口，定义了服务端监听传入请求的网卡接口和端口。格式为 `{listener_name}://{host}:{port}`，可指定多个地址，用逗号分隔。将 `host` 设为 `0.0.0.0` 可绑定所有可用接口，但这在生产环境中存在安全风险，不建议在生产环境使用。`listener_name` 用作配置中该地址的标识符。例如，`internal.listener.name` 指定用于服务端内部通信的地址。如果配置了多个地址，请确保 `listener_name` 的值唯一。 |
| advertised.listeners | String | (None) | 向外通告供客户端连接的地址和端口。在分布式环境中，当绑定地址无法被外部直接访问时需要配置该项。格式与 `bind.listeners` 相同（`{listener_name}://{host}:{port}`）。如果未显式配置，默认使用 `bind.listeners` 的值。 |
| internal.listener.name | String | FLUSS | 用于服务端内部通信的监听器名称。 |
| security.protocol.map | Map | (none) | 定义每个监听器对应认证协议的映射关系。格式为 `listenerName1:protocol1,listenerName2:protocol2`，例如 `INTERNAL:PLAINTEXT,CLIENT:GSSAPI`。每个监听器都可以关联一个特定的认证协议。未包含在此映射中的监听器默认使用 `PLAINTEXT`，不需要认证。 |
| `security.${protocol}.*` | String | (none) | 特定协议的配置属性。例如，用于 SASL 认证设置的 `security.sasl.jaas.config`。 |
| default.bucket.number | Integer | 1 | Fluss 集群中表的默认分桶数。这是一个集群级参数，集群中所有未指定分桶数的表都将使用该值作为分桶数。 |
| default.replication.factor | Integer | 1 | Fluss 集群中表日志的默认副本数。这是一个集群级参数，集群中所有未指定副本数的表都将使用该值作为副本数。 |
| remote.data.dir | String | (None) | 在 Fluss 支持的文件系统中，用于存储 KV Snapshot 数据文件以及日志分层存储中远程日志的目录。升级到 `remote.data.dirs` 时，请确保将该值作为新配置中的第一个条目。对于新集群，建议改用 `remote.data.dirs`。如果配置了 `remote.data.dirs`，该值将被忽略。 |
| remote.data.dirs | List<String> | (None) | 在 Fluss 支持的文件系统中，以逗号分隔的多个目录列表，用于存储表/分区的 KV Snapshot 数据文件和远程日志文件。如果配置了该项，当创建新表或新分区时，系统会根据 `remote.data.dirs.strategy` 指定的策略（默认为 `ROUND_ROBIN`）从该列表中选择一个目录。如果未配置，系统将使用 `remote.data.dir` 作为所有数据的唯一远程数据目录。 |
| remote.data.dirs.strategy | Enum | ROUND_ROBIN | 从 `remote.data.dirs` 中选择远程数据目录的策略。可选策略为：[ROUND_ROBIN, WEIGHTED_ROUND_ROBIN]，默认策略为 `ROUND_ROBIN`。<br>`ROUND_ROBIN`：采用轮询方式从可用的远程目录中选择一个。<br>`WEIGHTED_ROUND_ROBIN`：根据 `remote.data.dirs.weights` 中配置的权重从可用的远程目录中选择一个。 |
| remote.data.dirs.weights | List<Integer> | (None) | 远程数据目录的权重列表。该列表按相同顺序对应 `remote.data.dirs` 中的各个目录。当 `remote.data.dirs.strategy` 设置为 `WEIGHTED_ROUND_ROBIN` 时必须配置该项，且其长度必须与 `remote.data.dirs` 一致；否则将被忽略。 |
| remote.fs.write-buffer-size | MemorySize | 4kb | 将本地文件写入远程文件系统时的默认写缓冲区大小。 |
| plugin.classloader.parent-first-patterns.additional | List<String> | (None) | 以分号分隔的模式列表，用于指定哪些类应始终优先通过插件父 ClassLoader 解析。模式是一个简单的前缀，用于匹配全限定类名。这些模式会追加到 `classloader.parent-first-patterns.default` 之后。 |
| plugin.classloader.parent-first-patterns.default | String | java.,<br>org.apache.fluss.,<br>javax.annotation.,<br>org.slf4j,<br>org.apache.log4j,<br>org.apache.logging,<br>org.apache.commons.logging,<br>ch.qos.logback | 以分号分隔的模式列表，用于指定哪些类应始终优先通过插件父 ClassLoader 解析。模式是一个简单的前缀，用于匹配全限定类名。通常不需要修改此设置。 |
| auto-partition.check.interval | Duration | 10min | 自动分区检查的时间间隔。默认值为 10 分钟。 |
| allow.create.log.tables | Boolean | true | 是否允许创建日志表。设置为 `false` 时，创建日志表（无主键的表）的尝试将被拒绝。默认值为 `true`。 |
| allow.create.kv.tables | Boolean | true | 是否允许创建 KV 表（主键表）。设置为 `false` 时，创建 KV 表（带主键的表）的尝试将被拒绝。默认值为 `true`。 |
| max.partition.num | Integer | 1000 | 限制分区表可创建的最大分区数，以避免创建过多分区。 |
| max.bucket.num | Integer | 4096 | 非分区表或分区表的每个分区可创建的最大分桶数。默认值为 4096。该默认值上限旨在降低分配信息 znode 超过 ZooKeeper 数据包大小限制的风险。 |
| kv.leader-replica.memory-reserved | MemorySize | 0 bytes | 每个 KV Leader 副本的预估内存消耗，供 CoordinatorServer 计算集群级 KV Leader 副本容量。该值不会在 TabletServer 上实际预留或强制限制内存。默认值 `0` 表示禁用基于内存的 KV Leader 副本容量控制。设置为正值即可启用。启用时，基于空 KV Leader 副本的实测内存消耗，推荐值为 `8 MB`。 |
| acl.notification.expiration-time | Duration | 15min | ACL 通知在过期前的有效持续时间。该配置决定了 ACL 通知被视为有效的时间窗口。超过该时长后，通知将失效并被丢弃。默认值为 15 分钟。此设置对于确保 ACL 变更及时传播且不会超出必要时间保持有效非常重要。 |
| authorizer.enabled | Boolean | false | 指定是否启用授权功能。如果启用，系统将根据配置中定义的授权规则执行访问控制。如果禁用，所有用户均可访问所有操作和资源。 |
| authorizer.type | String | default | 指定用于访问控制的授权器类型。该值对应授权插件的标识符。默认值为 `default`，表示内置授权器实现。可以通过提供匹配的插件标识符来实现自定义授权器。 |
| super.users | String | (None) | 以分号分隔的超级用户列表，这些用户对所有操作和资源拥有不受限制的访问权限。注意分隔符为分号（因为 SSL 用户名可能包含逗号），每个超级用户应按 `principal_type:principal_name` 格式指定，例如 `User:admin;User:bob`。该配置对于定义系统中的管理员权限至关重要。 |
| server.io-pool.size | Integer | 10 | 用于在 CoordinatorServer 和 TabletServer 上运行阻塞操作的 IO 线程池大小，包括丢弃不必要的 Snapshot 文件、传输 KV Snapshot 文件以及传输远程日志文件。如果遇到 IO 操作缓慢的情况，可以增大该值。默认值为 10。 |

## 运行环境

以下配置项用于控制 Fluss 服务端进程的启动环境，例如 JVM 选项以及进程 ID 文件的存放目录。它们配置在 `conf/server.yaml` 中，在通过 `bin/` 下的启动脚本启动 CoordinatorServer 和 TabletServer 时生效。

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| env.java.home | String | (None) | 用于运行 Fluss 进程的 JDK/JRE 路径。如果未设置，将使用系统的 `JAVA_HOME` 或 `PATH` 中找到的 `java` 可执行文件。 |
| env.java.opts.all | String | (None) | 应用于所有 Fluss 服务端进程（即 CoordinatorServer 和 TabletServer）的 JVM 选项，例如 `-Xmx4g -XX:+UseG1GC`。当未预先设置 `FLUSS_ENV_JAVA_OPTS` 时，启动脚本会在配置的选项前添加 `-XX:+IgnoreUnrecognizedVMOptions`，并在 JDK 18+ 上追加 `-Djava.security.manager=allow`。 |
| env.java.opts.coordinator-server | String | (None) | 仅应用于 CoordinatorServer 进程的附加 JVM 选项，会追加在 `env.java.opts.all` 之后。 |
| env.java.opts.tablet-server | String | (None) | 仅应用于 TabletServer 进程的附加 JVM 选项，会追加在 `env.java.opts.all` 之后。 |
| env.pid.dir | String | /tmp | 存储正在运行的 Fluss 进程的 `*.pid` 文件的目录。 |

> [!NOTE]
>
> 与日志相关的环境配置项（`env.log.dir`、`env.log.level`、`env.log.max` 和 `env.stdout-err.redirect-to-file`）请参阅[日志（Logging）](https://fluss.apache.org/docs/maintenance/observability/logging/)文档。

## CoordinatorServer

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| coordinator.io-pool.size | Integer | 10 | **已弃用**：此配置项已弃用，请改用 `server.io-pool.size`。用于在 CoordinatorServer 上运行阻塞操作的 IO 线程池大小，包括丢弃不必要的 Snapshot 文件。如果遇到清理不必要 Snapshot 文件缓慢的情况，可以增大该值。默认值为 10。 |
| coordinator.producer-offsets.ttl | Duration | 24h | Producer Offsets 的 TTL（生存时间）。超过此 TTL 的 Producer Offsets 将由 CoordinatorServer 自动清理。Producer Offsets 用于在 Flink 作业完成首次 Checkpoint 之前发生故障转移时的回滚恢复（undo recovery）。默认值为 24 小时。 |
| coordinator.producer-offsets.cleanup-interval | Duration | 1h | 清理过期的 Producer Offsets 以及远程存储中孤立文件的时间间隔。清理任务会定期运行，以移除过期的 Offsets 以及因操作未完成而遗留的孤立文件。默认值为 1 小时。 |
| coordinator.control-request.retry-backoff | Duration | 100ms | Coordinator 在遇到短暂的 RPC 层故障后，重试向 TabletServer 发送控制面请求前的退避等待时长。 |
| coordinator.control-request.timeout | Duration | 30s | 发送线程等待控制面请求响应的超时时间，超时后将其视为失败并进行重试。 |
| coordinator.lifecycle-throttler.inflight-timeout | Duration | 3min | Coordinator 的 `TableLifecycleThrottler` 中正在执行（in-flight）的删除事件的超时时间。如果某个删除事件已获准执行，但在该超时时间内未收到对应的完成回调，限流器将放弃对该删除事件的跟踪，并继续放行下一个待处理的删除事件。 |
| coordinator.lifecycle-throttler.timeout-check-interval | Duration | 1min | Coordinator 的 `TableLifecycleThrottler` 定期扫描正在执行的删除事件是否超时的时间间隔。 |
| coordinator.offline-leader.retry-delay | Duration | 1min | 在离线 Leader 被标记为离线后，Coordinator 在存活 TabletServer 上重试这些离线 Leader 之前的延迟时间。这使因 TabletServer 临时状态（如磁盘写保护）而被拒绝的 Leader 在恢复后能够重新参与选举。 |

## TabletServer

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| tablet-server.id | Integer | (None) | TabletServer 的 ID。 |
| tablet-server.rack | String | (None) | TabletServer 所在的机架（rack）。该配置将用于机架感知的分桶分配以增强容错能力。示例：`RACK1`、`cn-hangzhou-server10`。 |
| data.dir | String | /tmp/fluss-data | 控制 Fluss 存储本地数据的目录。默认值为 `/tmp/fluss-data`。 |
| server.writer-id.expiration-time | Duration | 7d | TabletServer 在未收到客户端任何写请求的情况下，使相关状态过期前的等待时间。默认值为 7 天。 |
| server.writer-id.expiration-check-interval | Duration | 10min | 检查并移除因超过 `server.writer-id.expiration-time` 而过期的 writer ID 的时间间隔。默认值为 10 分钟。 |
| server.background.threads | Integer | 10 | 用于各种后台处理任务的线程数。默认值为 10。 |
| server.buffer.memory-size | MemorySize | 256mb | 服务端可使用的总内存字节数，例如用于缓冲预写日志（write-ahead-log）行数据。 |
| server.buffer.page-size | MemorySize | 128kb | 内存缓冲区（`server.buffer.memory-size`）中每个内存页的大小。 |
| server.buffer.per-request-memory-size | MemorySize | 16mb | 写入器每次分配的最小字节数，向下取整为 `server.buffer.page-size` 的最接近倍数。它必须大于或等于 `server.buffer.page-size`。此选项允许批量分配内存，从而借助连续段（contiguous segments）提高 CPU 缓存友好性。 |
| server.buffer.wait-timeout | Duration | 2^(63)-1ns | 定义缓冲池在等待内存段时的最大阻塞时间。 |
| tablet-server.controlled-shutdown.max-retries | Integer | 3 | 在受控关闭（controlled shutdown）过程中，执行非优雅关闭前尝试转移 Leader 角色的最大次数。 |
| tablet-server.controlled-shutdown.retry-interval | Duration | 1000ms | 在受控关闭过程中，尝试转移 Leader 角色的重试时间间隔。 |
| server.data-disk.write-limit-ratio | Double | 0.85 | 当 TabletServer 数据磁盘使用率达到该比例时拒绝写入。当使用率达到或低于 `server.data-disk.write-recover-ratio` 时恢复写入。监控器会报告所有独立文件存储中的最高使用率，确保单块接近写满的磁盘不会被其他低使用率磁盘掩盖。设为 `1.0` 可完全禁用磁盘使用率保护。有效范围为 `(server.data-disk.write-recover-ratio, 1.0]`。动态调低这两个比例时，请在同一请求中一起更新，或先调低 `server.data-disk.write-recover-ratio`。此配置支持动态更新，无需重启服务器。 |
| server.data-disk.write-recover-ratio | Double | 0.80 | 当 TabletServer 数据磁盘使用率达到或低于该比例时恢复写入。有效范围为 `(0.0, server.data-disk.write-limit-ratio)`。此配置支持动态更新，无需重启服务器。 |
| server.data-disk.check-interval | Duration | 30s | TabletServer 为写保护状态机采样本地数据磁盘使用率的时间间隔。较短的间隔可以缩小磁盘超过限制比例后仍允许写入流入的时间窗口，代价是稍微增加 `statvfs` 调用频率（该调用在内存中执行，开销极低）。默认的 30 秒适用于典型写入负载。 |
| server.historical-partition.thread-pool.max-size | Integer | 10 | 用于历史分区操作（如数据湖点查与写入）的最大线程数。此配置支持动态更新，无需重启服务器。 |

## ZooKeeper

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| zookeeper.address | String | (None) | 当使用 ZooKeeper 运行 Fluss 时所连接的 ZooKeeper 地址。 |
| zookeeper.path.root | String | /fluss | Fluss 在 ZooKeeper 中存储数据的根路径。 |
| zookeeper.client.session-timeout | Duration | 60s | 定义 ZooKeeper 会话的超时时间（毫秒）。 |
| zookeeper.client.connection-timeout | Duration | 15s | 定义 ZooKeeper 的连接超时时间（毫秒）。 |
| zookeeper.client.retry-wait | Duration | 5s | 定义连续两次重试之间的等待间隔（毫秒）。 |
| zookeeper.client.max-retry-attempts | Integer | 3 | 定义客户端放弃连接前的最大重试次数。 |
| zookeeper.client.tolerate-suspended-connections | Boolean | false | 定义是否将挂起（suspended）的 ZooKeeper 连接视为会导致 Leader 信息失效的错误。如果将该项设为 `true`，Fluss 将等待直到 ZooKeeper 连接被标记为丢失（lost）时才会撤销组件的 Leader 角色。这会使 Fluss 对短暂的连接不稳定更具韧性，但代价是更容易与 ZooKeeper 产生时序问题。 |
| zookeeper.client.ensemble-tracker | Boolean | true | 定义 Curator 是否应启用 ensemble tracker。在 CuratorFramework 通过负载均衡器或虚拟 IP（VIP）访问 ZooKeeper 集群的某些场景下非常有用。默认的 Curator EnsembleTracking 逻辑会监听 `CuratorEventType.GET_CONFIG` 事件并修改 ZooKeeper 连接字符串。当 ZooKeeper 运行在虚拟 IP 之后时，这不是期望的行为。在某些配置下，EnsembleTracking 可能导致 ZooKeeper 连接字符串被设置为无法解析的主机名。 |
| zookeeper.client.config-path | String | (None) | ZooKeeper 客户端读取其配置的文件路径。这允许每个 ZooKeeper 客户端实例加载自己的配置文件，而无需依赖共享的 JVM 级环境设置，从而实现对 ZooKeeper 客户端行为的精细控制。 |
| zookeeper.client.max-inflight-requests | Integer | 100 | 客户端在阻塞之前可以向 ZooKeeper 发送的最大未确认请求数。 |
| zookeeper.client.max-buffer-size | Integer | 104857600 | ZooKeeper 客户端的最大缓冲区大小（字节），默认为 100 MiB。该项会设置客户端的 `jute.maxbuffer` 属性，并在配置了 `zookeeper.client.config-path` 时覆盖其中的对应值。ZooKeeper 服务端的 `jute.maxbuffer` 限制需要单独配置。 |

## Netty

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| netty.server.num-network-threads | Integer | 3 | 服务端用于从网络接收请求和向网络发送响应的线程数。 |
| netty.server.num-worker-threads | Integer | 8 | 服务端用于处理请求的线程数，处理过程可能包含磁盘和远程 I/O。 |
| netty.server.max-queued-requests | Integer | 500 | 在阻塞 I/O 线程之前，允许在工作线程队列中排队的请求数。 |
| netty.server.max-queued-historical-requests | Integer | 50 | 在对新操作进行限流之前，允许的最大正在执行的历史分区操作数（包括运行中和排队中的点查与写入）。此配置支持动态更新，无需重启服务器。 |
| netty.server.max-request-size | MemorySize | 100mb | 服务端可接收的单个请求的最大大小。该项在 Netty 管道层面限制最大帧长度，以保护服务端免受恶意客户端发送超大请求耗尽服务器内存的影响。 |
| netty.connection.max-idle-time | Duration | 10min | 在超过该配置指定的时间后关闭空闲连接。 |
| netty.client.num-network-threads | Integer | 4 | 客户端用于向网络发送请求和从网络接收响应的线程数。默认值为 4。 |

## 日志（Log）

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| log.segment.file-size | MemorySize | 1024m | 控制日志段（segment）文件的大小。数据保留和清理始终以单个文件为单位进行，因此较大的段文件意味着更少的文件数量，但保留控制的粒度较粗。 |
| log.index.file-size | MemorySize | 10m | 控制将 Offset 映射到文件位置的索引文件大小。我们会预分配该索引文件，并在日志滚动（roll）后将其缩减至实际大小。通常不需要修改此设置。 |
| log.index.interval-size | MemorySize | 4k | 控制 Fluss 向其 Offset 索引添加索引条目的频率。默认设置确保大约每 4096 字节索引一条消息。更密集的索引可以让读取更接近日志中的精确位置，但会增大索引文件。通常不需要修改此设置。 |
| log.file-preallocate | Boolean | false | 设为 `true` 时，创建新日志段时会在磁盘上预分配文件空间。 |
| log.flush.interval-messages | Long | Long.MAX_VALUE | 允许指定强制对写入日志的数据执行 `fsync` 刷盘的消息间隔。例如，如果设为 1，则在每条消息后执行 `fsync`；如果设为 5，则每 5 条消息执行一次 `fsync`。 |
| log.flush.offset.checkpoint-interval | Duration | 1min | 更新作为日志恢复点的最后一次刷盘持久化记录的频率。默认设置为 60 秒。 |
| log.retention.check-interval | Duration | 5min | 日志管理器检查本地日志段是否满足 TTL 清理条件的频率。该值必须大于 0。 |
| log.retention.roll-active-segment.enabled | Boolean | false | 当有效的本地清理 TTL 到期且 High Watermark 达到 Log End Offset 时，是否滚动（roll）非空的活跃日志段。滚动后，该日志段即可用于远程上传及后续的本地清理。此选项默认禁用，并支持[动态更新](https://fluss.apache.org/docs/maintenance/operations/updating-configs/#updating-cluster-configs)。 |
| log.replica.high-watermark.checkpoint-interval | Duration | 5s | 将 High Watermark 保存到磁盘的频率。默认设置为 5 秒。 |
| log.replica.max-lag-time | Duration | 30s | 如果 Follower 副本至少在此时间内未发送任何拉取日志请求，或未能追上 Leader 的 Log End Offset，Leader 将把该 Follower 副本从 ISR 中移除。 |
| log.replica.write-operation-purge-number | Integer | 1000 | 写操作管理器的清理阈值（以请求数计），默认值为 1000。 |
| log.replica.fetch-operation-purge-number | Integer | 1000 | 拉取日志操作管理器的清理阈值（以请求数计），默认值为 1000。 |
| log.replica.fetcher-number | Integer | 1 | 从每个源 TabletServer 复制日志记录的 fetcher 线程数。每个 TabletServer 上的 fetcher 总数受限于该参数乘以集群中的 TabletServer 数量。增大该值可以提高 Follower 和 Leader TabletServer 上的 I/O 并行度，但会增加 CPU 和内存占用。 |
| log.replica.fetch.backoff-interval | Duration | 1s | 当拉取分桶数据发生错误时的休眠等待时间。 |
| log.replica.fetch.max-bytes | MemorySize | 16mb | 服务端针对来自 Follower 的拉取请求所返回的最大数据量。记录按批次拉取，如果拉取请求中第一个非空分桶的首个记录批次大于此值，仍会返回该记录批次以确保拉取能够继续推进。因此，这并非绝对上限。请注意，fetcher 会并行执行多个拉取请求。 |
| log.replica.fetch.max-bytes-for-bucket | MemorySize | 1mb | 服务端针对来自 Follower 的拉取请求中单个表分桶所返回的最大数据量。记录按批次拉取，最大字节数由此选项配置。 |
| log.replica.fetch.min-bytes | MemorySize | 1b | 服务端响应每个来自 Follower 的拉取日志请求所期望的最小字节数。如果数据不足，则最多等待 `log.replica.fetch.wait-max-time` 后返回。 |
| log.replica.fetch.wait-max-time | Duration | 500ms | 等待足够字节以响应来自 Follower 的拉取日志请求的最长时间。该值在任何时候都应小于 `log.replica.max-lag-time`，以防止低吞吐量表的 ISR 频繁缩容。 |
| log.replica.min-in-sync-replicas-number | Integer | 1 | 当写入器将 `client.writer.acks` 设为 all（-1）时，此配置指定写入被视为成功所必须确认的最少副本数。如果无法满足该最小值，写入器将抛出异常（`NotEnoughReplicas`）。将此配置与 `client.writer.acks` 配合使用，可以提供更高的数据持久性保障。典型场景是创建副本数为 3 的表，将该配置设为 2，并以 `acks = -1` 写入，从而确保在多数副本未收到写入时写入器能够抛出异常。 |

## 日志分层存储

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| remote.log.task-interval-duration | Duration | 1min | 远程日志管理器运行定时任务（如复制日志段、清理远程日志段、删除本地日志段等）的时间间隔。如果设为 `0s`，则表示禁用远程日志存储。 |
| remote.log.task-max-upload-segments | Integer | 5 | 每次分层任务执行时上传到远程存储的最大日志段数量。该项限制单次上传批次大小，以防在存在大量待上传日志段积压时压垮远程存储。 |
| remote.log.index-file-cache-size | MemorySize | 1gb | 在本地存储中分配用于缓存从远程存储拉取的索引文件的总空间大小。 |
| remote.log-manager.thread-pool-size | Integer | 4 | 用于调度复制日志段、拉取远程日志索引以及清理远程日志段等任务的线程池大小。 |
| remote.log.data-transfer-thread-num | Integer | 4 | **已弃用**：此配置项已弃用，请改用 `server.io-pool.size`。服务端用于传输（下载和上传）远程日志文件（包括数据文件、索引文件和远程日志元数据文件）的线程数。 |

## KV 存储

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| kv.snapshot.interval | Duration | 10min | 对 KV 数据执行周期性 Snapshot 的时间间隔。默认设置为 10 分钟。 |
| kv.snapshot.scheduler-thread-num | Integer | 1 | 服务端用于为所有副本调度 KV 数据 Snapshot 的线程数。 |
| kv.snapshot.transfer-thread-num | Integer | 4 | **已弃用**：此配置项已弃用，请改用 `server.io-pool.size`。服务端用于传输（下载和上传）KV Snapshot 文件的线程数。 |
| kv.snapshot.num-retained | Integer | 2 | 保留的已完成 Snapshot 的最大数量。 |
| kv.snapshot.lease-expiration-check-interval | Duration | 10min | 检查 KV Snapshot 租约（lease）是否过期的时间间隔。默认设置为 10 分钟。 |
| kv.rocksdb.thread.num | Integer | 2 | 后台并发执行刷盘（flush）和合并（compaction）任务的最大线程数（按表的每个分桶计）。默认值为 `2`。 |
| kv.rocksdb.files.open | Integer | -1 | DB 可使用的最大打开文件数（按表的每个分桶计），`-1` 表示无限制。默认值为 `-1`。 |
| kv.rocksdb.log.max-file-size | MemorySize | 25mb | RocksDB 信息日志文件的最大大小。如果日志文件超过此大小，将创建一个新文件。如果设为 `0`，所有日志都将写入同一个日志文件。默认最大文件大小为 `25MB`。 |
| kv.rocksdb.log.file-num | Integer | 4 | RocksDB 保留的信息日志文件的最大数量（默认设置：4）。 |
| kv.rocksdb.log.dir | String | `${FLUSS_HOME}/log/rocksdb` | RocksDB 信息日志文件的存放目录。如果为空（Fluss 默认设置），日志文件将与 Fluss 日志位于同一目录。如果非空，将使用该目录，并以数据目录的绝对路径作为日志文件名的前缀。如果将此选项设置为不存在的位置（例如 `/dev/null`），RocksDB 将像之前一样在其自身的数据库目录下创建日志。 |
| kv.rocksdb.log.level | Enum | INFO_LEVEL | RocksDB 的信息日志级别。可选日志级别为 `DEBUG_LEVEL`、`INFO_LEVEL`、`WARN_LEVEL`、`ERROR_LEVEL`、`FATAL_LEVEL`、`HEADER_LEVEL`、`NUM_INFO_LOG_LEVELS`。如果未设置，Fluss 将使用 `INFO_LEVEL`。注意：RocksDB 信息日志不会写入 Fluss 的 TabletServer 日志，且除非相应配置 `kv.rocksdb.log.dir`、`kv.rocksdb.log.max-file-size` 和 `kv.rocksdb.log.file-num`，否则没有滚动策略。如果没有滚动策略，调高日志级别可能会导致磁盘空间占用不受控制！除非排查 RocksDB 问题，否则无需修改 RocksDB 日志级别。 |
| kv.rocksdb.write-batch-size | MemorySize | 2mb | RocksDB 批量写入消耗的最大内存大小，如果该配置设为 `0`，则仅按条目数量刷写。 |
| kv.rocksdb.compaction.style | Enum | LEVEL | DB 的合并（compaction）策略。可选策略为 `LEVEL`、`FIFO`、`UNIVERSAL` 或 `NONE`，Fluss 默认选择 `LEVEL`。 |
| kv.rocksdb.compaction.level.use-dynamic-size | Boolean | false | 如果为 `true`，RocksDB 将动态选择每个层级的目标大小。对于空 DB，RocksDB 会将最后一层作为基础层（base level），即将 L0 数据合并到最后一层，直到其超过 `max_bytes_for_level_base`，然后再对倒数第二层重复此过程，依此类推。默认值为 `false`。更多信息请参阅 RocksDB [文档](https://github.com/facebook/rocksdb/wiki/Leveled-Compaction#level_compaction_dynamic_level_bytes-is-true)。 |
| kv.rocksdb.compression.per.level | Enum | LZ4,LZ4,LZ4,LZ4,LZ4,ZSTD,ZSTD | 以逗号分隔的压缩类型列表。不同层级可以采用不同的压缩策略。在许多场景下，较低层级使用快速压缩算法，而数据量更大的较高层级使用速度较慢但压缩率更高的算法。列表中的第 N 个元素对应第 N-1 层的压缩类型。当 `kv.rocksdb.compaction.level.use-dynamic-size` 为 `true` 时，`compression_per_level[0]` 仍决定 L0，但其他元素基于基础层，可能与信息日志中看到的层级不完全对应。注意：如果列表长度小于层级数，未定义的更低层级将使用列表中的最后一个压缩类型。可选值包括 `NO`、`SNAPPY`、`LZ4`、`ZSTD`。有关压缩类型的更多信息，请参阅[文档](https://github.com/facebook/rocksdb/wiki/Compression)。默认值为 `LZ4,LZ4,LZ4,LZ4,LZ4,ZSTD,ZSTD`，表示 L0 到 L4 使用 LZ4 压缩，L5 到 L6 使用 ZSTD 压缩。LZ4 是一种轻量级压缩算法，通常在空间和 CPU 占用之间取得良好平衡；ZSTD 比 LZ4 更节省空间，但更消耗 CPU。不同机器可根据 CPU 和 I/O 资源选择压缩策略。默认值适用于 CPU 资源充足的场景；如果发现写入大量数据时系统 I/O 压力不大但 CPU 资源不足，可以用 I/O 资源换取 CPU 资源，将压缩策略改为 `NO,NO,NO,LZ4,LZ4,ZSTD,ZSTD`。 |
| kv.rocksdb.compaction.level.target-file-size-base | MemorySize | 64mb | 合并（compaction）的目标文件大小，决定了 L1 层文件的大小。默认值为 `64MB`。 |
| kv.rocksdb.compaction.level.max-size-level-base | MemorySize | 256mb | 基础层（level base）文件总大小的上限（字节）。默认值为 `256MB`。 |
| kv.rocksdb.writebuffer.size | MemorySize | 64mb | 在转换为磁盘上的有序文件之前，在内存中（由磁盘上的无序日志支持）累积的数据量。默认写缓冲区大小为 `64MB`。 |
| kv.rocksdb.writebuffer.count | Integer | 2 | 在内存中累积的最大写缓冲区数量。默认值为 `2`。 |
| kv.rocksdb.writebuffer.number-to-merge | Integer | 1 | 在写入存储之前需要合并在一起的最小写缓冲区数量。默认值为 `1`。 |
| kv.rocksdb.block.blocksize | MemorySize | 4kb | 每个数据块中打包的用户数据的近似大小（字节）。默认块大小为 `4KB`。 |
| kv.rocksdb.block.cache-size | MemorySize | 8mb | 每个 RocksDB 实例中用于数据块的缓存大小。默认块缓存大小为 `8MB`。当 `kv.rocksdb.shared-block-cache.size` 大于 `0` 时，此选项将被忽略。 |
| kv.rocksdb.shared-block-cache.size | MemorySize | 0b | TabletServer 中所有 RocksDB 实例共享块缓存的软容量上限。设为 `0` 表示禁用共享缓存，此时每个 Tablet 创建各自独立的缓存。设为正值则启用一个由所有 KV Tablet 共享的缓存。这不是进程内存的硬限制。 |
| kv.rocksdb.shared-write-buffer.size | MemorySize | 0b | TabletServer 中所有 KV Tablet 的 RocksDB memtable 共享软内存上限。达到此限制会使 RocksDB 更积极地刷写 memtable，但这不是进程内存的硬限制。设为 `0` 表示禁用共享写缓冲区管理器。修改此配置需要重启 TabletServer。 |
| kv.rocksdb.block.cache-index-and-filter-blocks | Boolean | false | 如果为 `true`，索引块和过滤器块将与所有其他数据块一起存储在块缓存中。这有助于限制内存使用，使 RocksDB 使用的总内存受限于块缓存大小。默认值为 `false`。 |
| kv.rocksdb.block.cache-index-and-filter-blocks-with-high-priority | Boolean | false | 如果为 `true` 且启用了 `cache_index_and_filter_blocks`，索引块和过滤器块将以高优先级存储在块缓存中，使其比数据块更不容易被淘汰。默认值为 `false`。 |
| kv.rocksdb.block.pin-l0-filter-and-index-blocks-in-cache | Boolean | false | 如果为 `true` 且启用了 `cache_index_and_filter_blocks`，L0 层的索引块和过滤器块将被固定（pin）在块缓存中而不会被淘汰。这有助于避免 L0 索引/过滤器块缓存未命中导致的性能下降。默认值为 `false`。 |
| kv.rocksdb.block.pin-top-level-index-and-filter | Boolean | false | 如果为 `true`，分区索引/过滤器块的顶层索引将被固定在块缓存中而不会被淘汰。默认值为 `false`。 |
| kv.rocksdb.use-bloom-filter | Boolean | true | 如果为 `true`，每个新创建的 SST 文件都将包含布隆过滤器（Bloom filter）。默认启用。 |
| kv.rocksdb.bloom-filter.bits-per-key | Double | 10.0 | 布隆过滤器为每个键使用的位数，仅在启用布隆过滤器时生效。默认值为 `10.0`。 |
| kv.rocksdb.bloom-filter.block-based-mode | Boolean | false | 如果为 `true`，RocksDB 将使用基于块的过滤器（block-based filter）而不是全量过滤器（full filter），仅在启用布隆过滤器时生效。默认值为 `false`。 |
| kv.rocksdb.shared-rate-limiter-bytes-per-sec | MemorySize | Long.MAX_VALUE | TabletServer 上所有 RocksDB 实例共享的刷盘和合并操作的每秒字节速率限制。限速器始终处于启用状态。默认值为 `Long.MAX_VALUE`（实际上无限制）。可设为较低的值（例如 `100MB`）以限制速率。此配置支持动态更新，无需重启服务器。更多详情请参阅[更新配置](https://fluss.apache.org/docs/maintenance/operations/updating-configs/)。 |
| kv.backpressure.l0-slowdown-trigger | Integer | 8 | Fluss 开始向客户端发出主动反压（backpressure）信号的 L0 文件数量阈值。该值应低于底层存储引擎自身的 L0 减速阈值（RocksDB `level0_slowdown_writes_trigger`，默认为 `20`），以便客户端在存储引擎被迫自行限速之前就开始限流。该值与存储引擎阈值之间的差距构成了限流平滑爬坡窗口。默认值为 `8`。 |
| kv.flush.thread-num | Integer | 10 | 服务端用于将主键表写入异步刷写到 RocksDB 的线程数。默认值为 `10`。 |
| client.writer.kv-backpressure.max-throttle | Duration | 3s | 客户端响应服务端捎带的 KV 反压信号时，对每个分桶施加的限流延迟上限。限流延迟按 `max_throttle * p^2` 计算，其中 `p` 是服务端报告的归一化压力值，范围为 `[0, 1)`。一旦服务端以 `StorageBackpressureException` 拒绝写入，客户端也会将该值用作初始重试退避时间，从而实现从限流到拒绝的平滑过渡。默认值为 3 秒。 |
| kv.recover.log-record-batch.max-size | MemorySize | 16mb | 在恢复 KV 期间，拉取日志以应用到 KV 时的最大拉取大小。 |
| kv.recover.remote-log.prefetch-num | Integer | 4 | KV 恢复期间允许已下载但尚未消费的最大远程日志段数量。较大的值可以让更多远程存储下载与消费重叠执行，代价是消耗额外的本地磁盘空间。设为 `1` 则保持历史行为（单步预取）。默认值为 `4`。 |
| kv.recover.remote-log.download-threads | Integer | 3 | KV 恢复期间用于下载远程日志段的线程数。应小于或等于 `kv.recover.remote-log.prefetch-num`。默认值为 `3`。 |
| kv.scanner.ttl | Duration | 10min | 服务端空闲 KV 扫描器（scanner）会话的生存时间（TTL）。在此期间未收到请求的扫描器将自动过期并释放其资源。默认值为 10 分钟。 |
| kv.scanner.expiration-interval | Duration | 30s | 服务端检查并移除过期 KV 扫描器会话的时间间隔。默认值为 30 秒。 |
| kv.scanner.max-per-bucket | Integer | 8 | 每个分桶允许的最大并发 KV 扫描器会话数。超出此限制的新扫描请求将被拒绝并返回错误。默认值为 `8`。 |
| kv.scanner.max-per-server | Integer | 200 | 单个 TabletServer 上所有分桶允许的最大并发 KV 扫描器会话总数。超出此限制的新扫描请求将被拒绝并返回错误。默认值为 `200`。 |
| kv.scanner.max-batch-size | MemorySize | 10mb | 服务端对 KV 全量扫描响应单批负载大小的上限。实际生效的批次大小为 `min(client-requested batch_size_bytes, 此配置值)`，用于防止客户端传入过大的批次大小导致 TabletServer 内存溢出（OOM）。默认值为 `10mb`。 |

## 指标（Metrics）

更多指标示例请参阅[可观测性 - 指标报告器](https://fluss.apache.org/docs/maintenance/observability/metric-reporters/)。

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| metrics.reporters | List | (None) | 可选的报告器名称列表。如果配置了该项，则仅启动名称在列表中的报告器。 |
| metrics.reporter.prometheus.port | String | 9249 | Prometheus 报告器监听的端口。为了能够在同一主机上运行多个报告器实例（例如 TabletServer 与 CoordinatorServer 同机部署时），建议使用端口范围，如 `9250-9260`。 |
| metrics.reporter.jmx.port | String | (None) | 供 JMX 客户端连接的 JMXServer 端口。如果未设置，JMXServer 将不会启动。为了能够在同一主机上运行多个报告器实例（例如 TabletServer 与 CoordinatorServer 同机部署时），建议使用端口范围，如 `9990-9999`。 |
| metrics.reporter.prometheus-push.host-url | String | (None) | PushGateway 服务器的主机 URL，包含协议（scheme）、主机名和端口。 |
| metrics.reporter.prometheus-push.job-name | String | (None) | 推送指标时使用的作业名称（job name）。 |
| metrics.reporter.prometheus-push.push-interval | String | 10 seconds | 向 Prometheus PushGateway 推送指标的时间间隔，默认为 `10 SECONDS`。 |
| metrics.reporter.prometheus-push.random-job-name-suffix | Boolean | true | 指定是否在作业名称后追加随机后缀，默认为 `true`。当同一主机上运行多个报告器实例时非常有用。 |
| metrics.reporter.prometheus-push.delete-on-shutdown | Boolean | true | 指定关闭时是否从 PushGateway 删除指标，默认为 `true`。Fluss 会尽力删除指标，但不保证一定成功。 |
| metrics.reporter.prometheus-push.grouping-key | String | (None) | 指定分组键（grouping key），即所有指标的分组和全局标签。标签名与值之间用 `=` 分隔，多个标签之间用 `;` 分隔，例如 `k1=v1;k2=v2`。 |
| metrics.reporter.prometheus-push.username | String | (None) | Prometheus PushGateway 的 Basic Auth 用户名。留空则禁用认证。 |
| metrics.reporter.prometheus-push.password | String | (None) | Prometheus PushGateway 的 Basic Auth 密码。仅在配置了用户名时生效。 |

## 湖仓（Lakehouse）

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| datalake.enabled | Boolean | (None) | Fluss 集群是否已就绪以创建和管理湖仓表。如果未设置，Fluss 保持原有行为，即配置 `datalake.format` 即同时启用湖仓表。如果设为 `false`，Fluss 会为新建表预先绑定数据湖格式，但尚不允许创建湖仓表。如果设为 `true`，Fluss 完全启用湖仓表。显式将此选项设为 `true` 时，还必须配置 `datalake.format`。 |
| datalake.format | Enum | (None) | Fluss 用作湖仓存储的数据湖格式。目前支持的格式包括 Paimon、Iceberg、Hudi 和 Lance。未来还将支持更多数据湖格式，例如 DeltaLake。 |

## Kafka

> [!WARNING]
>
> Kafka 协议兼容性仍在开发中。

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| kafka.enabled | Boolean | false | 是否启用 Fluss Kafka。默认禁用。设为 `true` 时将启用 Fluss Kafka。 |
| kafka.listener.names | String | KAFKA | 用于 Kafka 线协议通信的监听器名称。支持多个监听器名称，用逗号分隔。 |
| kafka.database | String | kafka | Fluss Kafka 使用的数据库。默认数据库为 `kafka`。 |
| kafka.connection.max-idle-time | Duration | 60s | 在超过该配置指定的时间后关闭 Kafka 空闲连接。 |
