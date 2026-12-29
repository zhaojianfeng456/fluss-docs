<!-- Source: https://fluss.apache.org/docs/maintenance/observability/monitor-metrics/ -->

# 监控指标（Monitor Metrics）

Fluss 内置了一套指标系统，用于度量集群和表的运行行为，例如活跃 CoordinatorServer 数量、表数量、写入字节数、写入记录数等。

Fluss 支持多种指标类型：**Counter（计数器）**、**Gauge（仪表盘）**、**Histogram（直方图）** 和 **Meter（计量器）**。

- `Gauge`：提供某一时间点上任意类型的瞬时值。
- `Counter`：通过递增和递减对数值进行计数。
- `Histogram`：度量一组数值的统计分布，包括最小值、最大值、均值、标准差和分位数。
- `Meter`：通过 Gauge 导出 Meter 的速率。

Fluss 客户端还内置了用于度量**写入**和**读取** Fluss 集群操作的指标，这些指标可以桥接到 Flink 的标准连接器指标（Flink connector standard metrics）。

## 作用域（Scope）

每个指标都会分配一个标识符和一组用于上报的键值对。

标识符使用 `metrics.scope.delimiter` 进行分隔。目前 `metrics.scope.delimiter` 不可配置，而是由具体的指标报告器决定。以 Prometheus 为例，作用域使用 `_` 分隔，形如 `A_B_C`，且 Fluss 指标始终以 `fluss` 开头，即 `fluss_A_B_C`。

这些键值对称为**变量（variables）**，用于过滤指标。变量的数量和顺序没有限制，且区分大小写。

## 报告器（Reporter）

有关如何配置 Fluss 指标报告器的信息，请参阅[指标报告器](https://fluss.apache.org/docs/maintenance/observability/metric-reporters/)页面。

## 指标列表

默认情况下，Fluss 提供**集群状态**指标、**表状态**指标以及桥接到 **Flink 连接器**的标准指标。本节是所有这些指标的完整参考。

下表通常包含 5 列：

- “Scope（作用域）”列描述用于生成系统作用域的格式。例如，如果单元格内容为 `tabletserver`，则使用 `fluss_tabletserver` 的作用域格式。如果单元格包含多个以斜杠分隔的值，则表示该指标会针对不同实体多次上报（例如同时针对 `tabletserver` 和 `coordinator`）。
- （可选）“Infix（中缀）”列描述附加到作用域之后的中缀。
- “Metrics（指标名）”列列出在给定作用域和中缀下注册的所有指标名称。
- “Description（描述）”列说明对应指标度量的内容。
- “Type（类型）”列说明该度量使用的指标类型。

因此，可以按以下规则推导指标的完整标识符：

1. 首先取前缀 `fluss_`。
2. 根据“Scope”列拼接对应的作用域格式。
3. 如有“Infix”列的值则追加该值，并遵循 `metrics.scope.delimiter` 的分隔规则。
4. 追加指标名称。
5. 例如，在 Prometheus 中某个指标的完整名称形如 `fluss_tabletserver_status_JVM_CPU_load`。

### CPU

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **coordinator/tabletserver** | status_JVM_CPU | load | JVM 最近的 CPU 使用率。 | Gauge |
| time | JVM 使用的 CPU 时间。 | Gauge |  |  |

### 内存（Memory）

内存相关指标依赖于 Oracle 的内存管理实现（同样包含在 OpenJDK 的 HotSpot 实现中）。使用其他 JVM 实现（如 IBM J9）时，部分指标可能无法暴露。

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **coordinator/tabletserver** | status_JVM_memory | heap_used | 当前已使用的堆内存大小（字节）。 | Gauge |
| heap_committed | 保证可供 JVM 使用的堆内存大小（字节）。 | Gauge |  |  |
| heap_max | 可用于内存管理的最大堆内存大小（字节）。<br> 该值不一定等于通过 `-Xmx` 或等效 Fluss 配置参数指定的最大值。部分 GC 算法会分配无法供用户代码使用的堆内存，因此不会通过堆指标暴露出来。 | Gauge |  |  |
| nonHeap_used | 当前已使用的非堆内存大小（字节）。 | Gauge |  |  |
| nonHeap_committed | 保证可供 JVM 使用的非堆内存大小（字节）。 | Gauge |  |  |
| nonHeap_max | 可用于内存管理的最大非堆内存大小（字节）。 | Gauge |  |  |
| metaspace_used | Metaspace 内存池中当前已使用的内存大小（字节）。 | Gauge |  |  |
| metaspace_committed | 保证可供 JVM 使用的 Metaspace 内存池大小（字节）。 | Gauge |  |  |
| metaspace_max | 可用于内存管理的 Metaspace 内存池最大大小（字节）。 | Gauge |  |  |
| direct_count | 直接缓冲区池（direct buffer pool）中的缓冲区数量。 | Gauge |  |  |
| direct_memoryUsed | JVM 为直接缓冲区池使用的内存大小（字节）。 | Gauge |  |  |
| direct_totalCapacity | 直接缓冲区池中所有缓冲区的总容量（字节）。 | Gauge |  |  |
| mapped_count | 映射缓冲区池（mapped buffer pool）中的缓冲区数量。 | Gauge |  |  |
| mapped_memoryUsed | JVM 为映射缓冲区池使用的内存大小（字节）。 | Gauge |  |  |
| mapped_totalCapacity | 映射缓冲区池中所有缓冲区的总容量（字节）。 | Gauge |  |  |

### 线程（Threads）

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **coordinator/tabletserver** | status_JVM_threads | count | 存活线程总数。 | Gauge |

### 垃圾回收（GarbageCollection）

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **coordinator/tabletserver** | status_JVM_GC | <Collector/all>_count | 指定（或全部）垃圾回收器已发生的回收总次数。 | Gauge |
| <Collector/all>_time | 指定（或全部）垃圾回收器执行垃圾回收的总耗时。 | Gauge |  |  |
| <Collector/all>_timeMsPerSecond | 指定（或全部）垃圾回收器每秒用于垃圾回收的时间（毫秒）。 | Gauge |  |  |

### Netty

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **coordinator/tabletserver/client** | netty | usedDirectMemory | Netty 使用的直接内存字节数。 | Gauge |
| numDirectArenas | Netty 中的直接内存 arena 数量。 | Gauge |  |  |
| numAllocationsPerSecond | 每秒通过 arena 完成的分配次数。 | Meter |  |  |
| numHugeAllocationsPerSecond | 每秒通过 arena 完成的大块内存（huge）分配次数。 | Meter |  |  |

### CoordinatorServer

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **coordinator** | - | activeCoordinatorCount | 当前集群中活跃的 CoordinatorServer（仅 Leader）数量。 | Gauge |
| aliveCoordinatorCount | 当前集群中存活的 CoordinatorServer（包括 Leader 和 Standby）数量。 | Gauge |  |  |
| activeTabletServerCount | 当前集群中活跃的 TabletServer 数量。 | Gauge |  |  |
| offlineBucketCount | 当前集群中离线分桶（offline bucket）的总数。 | Gauge |  |  |
| tableCount | 当前集群中的表总数。 | Gauge |  |  |
| bucketCount | 当前集群中的分桶总数。 | Gauge |  |  |
| partitionCount | 当前集群中的分区总数。 | Gauge |  |  |
| kvSnapshotLeaseCount | 当前集群中的 KV 快照租约（lease）总数。 | Gauge |  |  |
| leasedKvSnapshotCount | 当前集群中已租用的 KV 快照总数。 | Gauge |  |  |
| replicasToDeleteCount | 当前集群中正在删除的副本总数。 | Gauge |  |  |
| pendingLeaderActivationCount | 当前正在等待目标 TabletServer 返回 Leader 激活确认的分桶数量。若该值持续非零，会阻止集群健康检查 API 报告 `GREEN`，并在滚动升级期间阻塞就绪门控（readiness gate）；若无限期保持非零，说明激活过程卡住，需要进行排查。 | Gauge |  |  |
| event | eventQueueSize | 当前在 Coordinator 事件队列中等待处理的事件数量。该指标带有 `event_type` 标签以区分不同类型的 Coordinator 事件。 | Gauge |  |
| eventQueueTimeMs | 事件在队列中等待处理所花费的时间。 | Histogram |  |  |
| eventProcessingTimeMs | Coordinator 事件处理器处理事件所花费的时间。该指标带有 `event_type` 标签以区分不同类型的 Coordinator 事件。 | Histogram |  |  |
| physicalStorage | remoteKvSize | 远程 KV 存储的物理存储大小。 | Gauge |  |
| table | bucketCount | 每张表的分桶数量。 | Gauge |  |
| partitionCount | 每张表的分区数量。 | Gauge |  |  |
| table_bucket | numKvSnapshots | 每个表分桶的 KV 快照数量。 | Gauge |  |
| allKvSnapshotSize | 每个表分桶的所有 KV 快照总大小。 | Gauge |  |  |
| lakeTiering | pendingTablesCount | 等待分层的表数量。 | Gauge |  |
| runningTablesCount | 当前正在执行分层的表数量。 | Gauge |  |  |
| lakeTiering_table | tierLag | 距离该表上次成功完成分层操作以来的时间（毫秒）。对于从未完成过分层的新注册表，该延迟从表注册时间起算。 | Gauge |  |
| tieredTimestamp | 该表上次成功完成分层操作的 Epoch 时间戳（毫秒）。对于从未完成过分层的新注册表，该值为表注册时间。 | Gauge |  |  |
| tierDuration | 该表上次分层操作的持续时间（毫秒）。 | Gauge |  |  |
| failuresTotal | 该表分层失败的总次数。 | Counter |  |  |
| fileSize | 上一轮分层完成后，湖表的累计文件总大小（字节）。若尚未完成过分层，则返回 -1。 | Gauge |  |  |
| recordCount | 上一轮分层完成后，湖表的累计记录总数。若尚未完成过分层，则返回 -1。 | Gauge |  |  |
| pendingTime | 该表在分层待处理队列中已等待的时间（毫秒）。当表当前不处于待处理状态时返回 0。 | Gauge |  |  |
| freshness | 用户为该表配置的数据新鲜度间隔（毫秒）。 | Gauge |  |  |

### TabletServer

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **tabletserver** | - | messagesInPerSecond | 每秒写入该服务器的消息数。 | Meter |
| bytesInPerSecond | 每秒写入该服务器的字节数。 | Meter |  |  |
| bytesOutPerSecond | 每秒从该服务器读取的字节数。 | Meter |  |  |
| replicationBytesInPerSecond | 用于数据同步而写入 Follower 副本的字节数。 | Meter |  |  |
| replicationBytesOutPerSecond | 用于数据同步而从 Leader 副本读取的字节数。 | Meter |  |  |
| leaderCount | 该 TabletServer 上的 Leader 副本总数。 | Gauge |  |  |
| replicaCount | 该 TabletServer 上的副本总数（包括 Follower 副本）。 | Gauge |  |  |
| writerIdCount | Writer ID 的数量。 | Gauge |  |  |
| delayedWriteCount | 该 TabletServer 上的延迟写（delayed write）数量。 | Gauge |  |  |
| delayedFetchCount | 该 TabletServer 上的延迟拉取日志（delayed fetch log）操作数量。 | Gauge |  |  |
| delayedWriteExpiresPerSecond | 该 TabletServer 上每秒过期的延迟写操作次数。 | Meter |  |  |
| delayedFetchFromFollowerExpiresPerSecond | 该 TabletServer 上每秒过期的来自 Follower 的延迟拉取日志操作次数。 | Meter |  |  |
| delayedFetchFromClientExpiresPerSecond | 该 TabletServer 上每秒过期的来自客户端的延迟拉取日志操作次数。 | Meter |  |  |
| underMinIsr | 该服务器上处于最小同步副本数（min ISR）以下的分桶数量。 | Gauge |  |  |
| underReplicated | 该服务器上未达到副本因子（replication factor）的分桶数量。 | Gauge |  |  |
| atMinIsr | 该服务器上刚好处于最小同步副本数（min ISR）的分桶数量。 | Gauge |  |  |
| isrExpandsPerSecond | 每秒 ISR 扩展次数。 | Meter |  |  |
| isrShrinksPerSecond | 每秒 ISR 收缩次数。 | Meter |  |  |
| failedIsrUpdatesPerSecond | 每秒 ISR 更新失败次数。 | Meter |  |  |
| logFlushPerSecond | 每秒日志刷盘次数。 | Meter |  |  |
| logFlushLatencyMs | 日志刷盘延迟（毫秒）。 | Histogram |  |  |
| kvFlushPerSecond | 每秒 KV 预写缓冲区（pre-write buffer）刷入底层 RocksDB 的次数。 | Meter |  |  |
| kvFlushLatencyMs | KV 预写缓冲区刷入底层 RocksDB 的延迟（毫秒）。 | Histogram |  |  |
| preWriteBufferTruncateAsDuplicatedPerSecond | 每秒因批次重复导致 KV 预写缓冲区截断的次数。 | Meter |  |  |
| preWriteBufferTruncateAsErrorPerSecond | 每秒因将 CDC 写入日志时发生错误而导致 KV 预写缓冲区截断的次数。 | Meter |  |  |
| kvWalMemoryPoolUsage | 当前从该服务器主键表全局 WAL 内存池中分配的内存大小（字节）。该内存池容量由 `server.buffer.memory-size` 配置。 | Gauge |  |  |
| kvWalMemoryPoolCapacity | 该服务器主键表全局 WAL 内存池的总容量（字节）。 | Gauge |  |  |
| historical | inflightRequests | 已接收但尚未完成的历史请求数量。 | Gauge |  |
| lookupCacheDiskSize | 当前历史查询（historical lookup）缓存在本地磁盘上的占用空间（字节）。 | Gauge |  |  |
| lookupCacheTableCount | 当前保留在历史查询缓存中的表查询器（table lookuper）数量。 | Gauge |  |  |
| lookupCacheCapacityEvictions | 由于缓存最多保留十张表而被淘汰的缓存表查询器累计数量。 | Counter |  |  |
| logicalStorage | logSize | 该 TabletServer 管理的日志逻辑存储大小。 | Gauge |  |
| kvSize | 该 TabletServer 管理的 KV 逻辑存储大小。 | Gauge |  |  |
| physicalStorage | localSize | 该 TabletServer 的本地物理存储大小。 | Gauge |  |
| remoteLogSize | 该 TabletServer 管理的远程日志物理存储大小。 | Gauge |  |  |
| user | bytesIn | 写入该服务器的总字节数，带有 `user` 名称、`database` 名称和 `table` 名称标签。 | Counter |  |
| bytesOut | 从该服务器读取的总字节数，带有 `user` 名称、`database` 名称和 `table` 名称标签。 | Counter |  |  |
| bytesInPerSecond | 每秒写入该服务器的字节数，带有 `user` 标签。 | Meter |  |  |
| bytesOutPerSecond | 每秒从该服务器读取的字节数，带有 `user` 标签。 | Meter |  |  |

### 请求（Request）

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **coordinator** | request | requestQueueSize | CoordinatorServer 节点网络等待队列的大小。 | Gauge |
| request_processor_index | requestQueueSize | CoordinatorServer 节点网络等待队列的大小，带有 `processor_index` 标签。 | Gauge |  |
| tabletserver | request | requestQueueSize | TabletServer 节点网络等待队列的大小。 | Gauge |
| request_processor_index | requestQueueSize | TabletServer 节点网络等待队列的大小，带有 `processor_index` 标签。 | Gauge |  |
| request_produceLog request_putKv request_historicalPutKv request_lookup request_historicalLookup request_prefixLookup request_metadata request_fetchLogClient request_fetchLogFollower | requestsPerSecond | 每种请求类型每秒处理的请求总数。 | Meter |  |
| errorsPerSecond | 每种请求类型每秒处理的错误请求总数。 | Meter |  |  |
| requestBytes | 每种请求类型的请求字节大小。 | Histogram |  |  |
| totalTimeMs | 每种请求类型的总耗时，等于 `requestQueueTimeMs + requestProcessTimeMs + responseSendTimeMs`。 | Histogram |  |  |
| requestProcessTimeMs | 当前 TabletServer 节点处理请求所花费的时间。 | Histogram |  |  |
| requestQueueTimeMs | 每种请求类型在网络等待队列中的等待时间。 | Histogram |  |  |
| responseSendTimeMs | 每种请求类型发送响应的时间。 | Histogram |  |  |
| request_error | errorsPerSecond | 按请求类型和 `error` 名称统计的每秒失败 RPC 响应数量。每个失败的 RPC 响应记录一次事件；不包含 `NONE` 及成功响应分桶中的错误。仅在对应的请求/错误首次出现后才会生成该指标序列。 | Meter |  |
| client | request | bytesInPerSecond | 每秒从其他服务器返回的数据字节数。 | Gauge |
| bytesOutPerSecond | 每秒从客户端发送到其他服务器的数据字节数。 | Meter |  |  |
| requestsPerSecond | 每秒从此客户端发送到其他服务器的请求数。 | Meter |  |  |
| responsesPerSecond | 每秒从其他服务器返回的响应数。 | Meter |  |  |
| requestLatencyMs | 请求延迟。 | Gauge |  |  |
| requestsInFlight | 此客户端发往其他服务器的在途（in-flight）请求数量。 | Gauge |  |  |

### 表与分桶（Table/Bucket）

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **tabletserver** | table | messagesInPerSecond | 每秒写入该表的消息数。 | Meter |
| bytesInPerSecond | 每秒写入该表的字节数。 | Meter |  |  |
| bytesOutPerSecond | 每秒从该表读取的字节数。 | Meter |  |  |
| totalProduceLogRequestsPerSecond | 每秒向该表写入日志的 produce log 请求数。 | Meter |  |  |
| failedProduceLogRequestsPerSecond | 每秒向该表写入日志失败的 produce log 请求数。 | Meter |  |  |
| totalFetchLogRequestsPerSecond | 每秒从该表读取日志的 fetch log 请求数。 | Meter |  |  |
| failedFetchLogRequestsPerSecond | 每秒从该表读取日志失败的 fetch log 请求数。 | Meter |  |  |
| totalPutKvRequestsPerSecond | 每秒向该表写入 KV 的 put kv 请求数。 | Meter |  |  |
| failedPutKvRequestsPerSecond | 每秒向该表写入 KV 失败的 put kv 请求数。 | Meter |  |  |
| totalLookupRequestsPerSecond | 每秒按主键从该表查询值的 lookup 请求数。 | Meter |  |  |
| failedLookupRequestsPerSecond | 每秒按主键从该表查询值失败的 lookup 请求数。 | Meter |  |  |
| totalLimitScanRequestsPerSecond | 每秒带 limit 条件扫描该表记录的 limit scan 请求数。 | Meter |  |  |
| failedLimitScanRequestsPerSecond | 每秒带 limit 条件扫描该表记录失败的 limit scan 请求数。 | Meter |  |  |
| totalPrefixLookupRequestsPerSecond | 每秒按前缀键从该表查询值的 prefix lookup 请求数。 | Meter |  |  |
| failedPrefixLookupRequestsPerSecond | 每秒按前缀键从该表查询值失败的 prefix lookup 请求数。 | Meter |  |  |
| remoteLogCopyBytesPerSecond | 每秒复制到远程存储的日志字节数。 | Meter |  |  |
| remoteLogCopyRequestsPerSecond | 每秒将本地日志复制到远程存储的请求数。 | Meter |  |  |
| remoteLogCopyErrorPerSecond | 每秒将本地日志复制到远程存储失败的请求数。 | Meter |  |  |
| remoteLogDeleteRequestsPerSecond | 每秒在日志 TTL 过期后删除远程日志的请求数。 | Meter |  |  |
| remoteLogDeleteErrorPerSecond | 每秒在日志 TTL 过期后删除远程日志失败的请求数。 | Meter |  |  |
| table_historical | totalPutKvRequestsPerSecond | 每秒发往该表的历史 put kv 请求数。 | Meter |  |
| failedPutKvRequestsPerSecond | 每秒发往该表的意外失败的历史 put kv 请求数。 | Meter |  |  |
| totalLookupRequestsPerSecond | 每秒发往该表的历史 lookup 请求数。 | Meter |  |  |
| failedLookupRequestsPerSecond | 每秒发往该表的意外失败的历史 lookup 请求数。 | Meter |  |  |
| lakeLookupsPerSecond | 每秒对该表执行的历史湖点查（lake point lookup）次数，带有 `lookup_file_downloaded` 标签。 | Meter |  |  |
| lakeLookupTimeMs | 对该表执行历史湖点查所花费的时间（毫秒），带有 `lookup_file_downloaded` 标签。 | Histogram |  |  |
| table_bucket_log | numSegments | 该表分桶在本地存储中的日志段（segment）数量。 | Gauge |  |
| startOffset | 该表分桶在本地存储中的起始偏移量（start offset）。 | Gauge |  |  |
| endOffset | 该表分桶在本地存储中的结束偏移量（end offset）。 | Gauge |  |  |
| table_bucket_lakeTiering | pendingRecords | 该表分桶最新日志记录与最新已分层入湖日志记录之间的记录数延迟。若未启用行数统计（WAL 模式或 v0.9 旧表）且尚未完成过分层，则返回 -1。 | Gauge |  |
| timestampLag | 该表分桶最新日志记录与最新已分层入湖日志记录之间的时间戳延迟（毫秒）。 | Gauge |  |  |
| pendingRecordsLag | 自该表分桶中最旧的已提交记录进入待入湖分层状态以来经过的时间（毫秒）。当没有待入湖分层的已提交记录时返回 0。 | Gauge |  |  |
| table_bucket_remoteLog | numSegments | 该表分桶在远程存储中的日志段数量。 | Gauge |  |
| startOffset | 该表分桶在远程存储中的起始偏移量。 | Gauge |  |  |
| endOffset | 该表分桶在远程存储中的结束偏移量。 | Gauge |  |  |
| size | 每秒写入该表的字节数。 | Gauge |  |  |
| table_bucket_physicalStorage | localLogSize | 该表分桶在此 TabletServer 上所有本地日志段的物理大小（字节）。该指标同时针对 Leader 和 Follower 副本上报，并包含 partition 和 bucket 变量。按分区或表以及跨 TabletServer 求和，即可得到包含副本在内的对应本地日志占用空间。 | Gauge |  |
| table_bucket_logicalStorage | logSize | 该表分桶的日志逻辑存储大小。 | Gauge |  |
| kvSize | 该表分桶的 KV 逻辑存储大小。 | Gauge |  |  |

对于 `lakeLookupsPerSecond` 和 `lakeLookupTimeMs`，`lookup_file_downloaded="true"` 表示本次查询至少下载了一个本地查询文件；`false` 表示未下载本地查询文件。

### RocksDB

RocksDB 指标用于洞察 Fluss 底层 RocksDB 存储引擎的性能和健康状况。这些指标分为表级指标（从表的所有分桶聚合而来）和服务器级指标（从服务器上的所有表聚合而来）。

#### 表级 RocksDB 指标（Max 聚合）

这些指标使用 Max 聚合，展示某张表所有分桶中的最大值，有助于定位性能最差的分桶。

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **tabletserver** | table | rocksdbWriteStallMicrosMax | 该表所有分桶中的最大写入停顿（write stall）持续时间（微秒）。当 RocksDB 因压缩（compaction）压力或内存限制需要降低写入速度时会发生写入停顿。 | Gauge |
| rocksdbGetLatencyMicrosMax | 该表所有分桶中的最大 Get 操作延迟（微秒），代表所有分桶中最慢的读操作。 | Gauge |  |  |
| rocksdbWriteLatencyMicrosMax | 该表所有分桶中的最大 Write 操作延迟（微秒），代表所有分桶中最慢的写操作。 | Gauge |  |  |
| rocksdbNumFilesAtLevel0Max | 该表所有分桶中的最大 L0 文件数。L0 文件数过高表明存在压缩压力，可能影响读性能。 | Gauge |  |  |
| rocksdbFlushPendingMax | 该表所有分桶中的最大待刷盘（flush pending）指示值。大于 0 表示存在分桶有待处理的刷盘操作。 | Gauge |  |  |
| rocksdbCompactionPendingMax | 该表所有分桶中的最大待压缩（compaction pending）指示值。大于 0 表示存在分桶有待处理的压缩操作。 | Gauge |  |  |
| rocksdbCompactionTimeMicrosMax | 该表所有分桶中的最大压缩耗时（微秒），代表所有分桶中耗时最长的压缩操作。 | Gauge |  |  |

#### 表级 RocksDB 指标（Sum 聚合）

这些指标使用 Sum 聚合，展示某张表所有分桶的总值，提供表级 I/O 和存储操作的整体视图。

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **tabletserver** | table | rocksdbBytesReadTotal | 该表所有分桶读取的总字节数，包括用户读取和内部读取（如压缩读取）。 | Gauge |
| rocksdbBytesWrittenTotal | 该表所有分桶写入的总字节数，包括用户写入和内部写入（如压缩写入）。 | Gauge |  |  |
| rocksdbFlushBytesWrittenTotal | 该表所有分桶刷盘写入的总字节数，代表从 memtable 刷新到持久化存储的数据量。 | Gauge |  |  |
| rocksdbCompactionBytesReadTotal | 该表所有分桶压缩期间读取的总字节数，代表压缩操作中读取的数据量。 | Gauge |  |  |
| rocksdbCompactionBytesWrittenTotal | 该表所有分桶压缩期间写入的总字节数，代表压缩操作中写入的数据量。 | Gauge |  |  |

#### 服务器级 RocksDB 指标

这些指标提供服务器级别的 RocksDB 资源使用视图。总内存指标汇总了各表的使用量，而共享块缓存（shared block cache）指标则报告服务器拥有的单个共享缓存。

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **tabletserver** | - | rocksdbMemoryUsageTotal | 该服务器上所有 RocksDB 实例的总内存使用量（字节），包括 memtable、table reader 和 block cache。当 `kv.rocksdb.shared-block-cache.size` 大于 0 时，共享块缓存的使用量仅统计一次，以避免在各 tablet 间重复计算。 | Gauge |
| rocksdbSharedBlockCacheUsage | 该服务器共享 RocksDB 块缓存的内存使用量（字节）。禁用共享块缓存时报告为 0。 | Gauge |  |  |
| rocksdbSharedBlockCacheCapacity | 该服务器共享 RocksDB 块缓存配置的软容量（字节）。禁用共享块缓存时报告为 0。这不是进程内存的硬限制。 | Gauge |  |  |
| rocksdbSharedBlockCachePinnedUsage | 该服务器共享 RocksDB 块缓存中的固定（pinned）内存使用量（字节）。禁用共享块缓存时报告为 0。 | Gauge |  |  |
| rocksdbSharedWriteBufferUsage | 计入该服务器共享 RocksDB 写缓冲区管理器（write buffer manager）的近似内存（字节）。这是一个逻辑核算值，并非进程 RSS 或硬内存上限。它不会叠加到 `rocksdbMemoryUsageTotal` 中，因为后者的 memtable 部分已包含相同的内存。 | Gauge |  |  |
| rocksdbSharedWriteBufferCapacity | 该服务器共享 RocksDB 写缓冲区管理器配置的软容量（字节）。禁用共享写缓冲区管理器时报告为 0。 | Gauge |  |  |

#### 表级 RocksDB 内存指标（Sum 聚合）

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **tabletserver** | table | rocksdbMemTableMemoryUsageTotal | 该表所有分桶的 memtable 总内存使用量（字节）。 | Gauge |
| rocksdbMemTableUnFlushedMemoryUsageTotal | 该表所有分桶未刷盘的 memtable 总内存使用量（字节）。 | Gauge |  |  |
| rocksdbTableReadersMemoryUsageTotal | 该表所有分桶的 table reader（索引和过滤器）总内存使用量（字节）。 | Gauge |  |  |
| rocksdbBlockCacheMemoryUsageTotal | 该表所有分桶的 block cache 总内存使用量（字节）。当 `kv.rocksdb.shared-block-cache.size` 大于 0 时，由于共享缓存使用量无法归属到单个表，该指标报告为 0，改为在服务器级别通过 `rocksdbSharedBlockCacheUsage` 上报。 | Gauge |  |  |
| rocksdbBlockCachePinnedUsageTotal | 该表所有分桶在 block cache 中的固定（pinned）总内存（字节）。当 `kv.rocksdb.shared-block-cache.size` 大于 0 时，由于共享固定内存使用量无法归属到单个表，该指标报告为 0，改为在服务器级别通过 `rocksdbSharedBlockCachePinnedUsage` 上报。 | Gauge |  |  |

### KV 反压（KV Backpressure）

KV 反压指标报告主键表基于 RocksDB 计算出的协作式反压（cooperative backpressure）信号。这些指标从表的所有分桶聚合而来，暴露两个核心信号：峰值压力强度和累计硬拒绝次数。

| Scope | Infix | Metrics | Description | Type |
| --- | --- | --- | --- | --- |
| **tabletserver** | table | kvBackpressureMaxPressure | 该表所有分桶中的最大归一化反压值，范围为 `[0, 1)`。接近 `1` 表示最热分桶已逼近存储引擎的硬拒绝触发阈值。 | Gauge |
| kvBackpressureRejectionsTotal | 自进程启动以来，该表因 `StorageBackpressureException` 被拒绝的写请求总数。 | Counter |  |  |

### Flink 连接器标准指标

使用 Flink 进行读写时，Fluss 实现了若干关键的 Flink 连接器标准指标，用于度量 Source 延迟和 Sink 输出，详见 [FLIP-33: Standardize Connector Metrics](https://cwiki.apache.org/confluence/display/FLINK/FLIP-33%3A+Standardize+Connector+Metrics)。以下列出已实现的 Flink Source / Sink 指标。

有关如何使用 Flink 指标的详细信息，请参阅 [Flink Metrics](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/ops/metrics/#system-metrics)。

#### Source 指标

| Metrics Name | Level | Description | Type |
| --- | --- | --- | --- |
| currentEmitEventTimeLag | Flink Source Operator | 记录从 Source 发出时间与文件创建时间之间的时间差。 | Gauge |
| currentFetchEventTimeLag | Flink Source Operator | 读取数据文件时间与文件创建时间之间的时间差。 | Gauge |
| pendingRecords | Flink Source Operator | 当前 Source 拉取偏移量之后可用的日志记录数。仅统计流式日志部分，不包含快照和湖表记录。 | Gauge |

#### Sink 指标

| Metrics Name | Level | Description | Type |
| --- | --- | --- | --- |
| numBytesOut | Table | 输出的总字节数。 | Counter |
| numBytesOutPerSecond | Table | 每秒输出的字节数。 | Meter |
| numRecordsOut | Table | 输出的总记录数。 | Counter |
| numRecordsOutPerSecond | Table | 每秒输出的记录数。 | Meter |

### 分层服务指标（Tiering Service Metrics）

这些指标由运行湖分层服务（Lake Tiering Service）时基于 Flink 的分层 Source Reader 暴露。所有指标均注册在 `fluss.tieringService` 指标组下，该指标组是 Flink `SourceReaderMetricGroup` 的子组。

| Metrics Name | Level | Description | Type |
| --- | --- | --- | --- |
| readBytes | Flink Source Operator | 自该分层作业启动以来从 Fluss 记录中读取的累计字节数。对于快照路径，度量单条 BinaryRow 的大小；对于日志路径，度量日志拉取的批次级字节大小。 | Counter |
| readBytesPerSecond | Flink Source Operator | 读取吞吐速率（字节/秒），基于 `readBytes` 计数器按 60 秒滑动窗口计算得出。 | Meter |
