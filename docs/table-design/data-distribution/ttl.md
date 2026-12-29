<!-- Source: https://fluss.apache.org/docs/table-design/data-distribution/ttl/ -->

# 数据保留与 TTL

Fluss 提供三种数据保留机制，可以组合配置使用：

| 机制 | 过期对象 | 主要配置项 |
| --- | --- | --- |
| [日志保留（Log Retention）](#log-retention) | 日志表中的数据日志；主键表中的 Changelog | `table.log.ttl` |
| [KV 保留（KV Retention）](#kv-retention) | 主键表 KV 存储中的单行数据 | `table.kv.ttl` |
| [分区保留（Partition Retention）](#partition-retention) | 日志表或主键表中的整个时间分区 | `table.auto-partition.*` |

例如，主键表可以在保留当前行的同时，仅保留一天的 Changelog。过期清理是异步执行的，因此 TTL 并非数据删除或磁盘空间回收的精确截止时刻。

## 日志保留（Log Retention）

### 表日志 TTL

设置 `table.log.ttl` 来控制日志的保留时长。默认值为 **7 天**；设置为 `0ms` 表示禁用基于该 TTL 的过期清理。

- 对于**日志表**，它控制表数据的保留时间。
- 对于**主键表**，它控制可供消费者读取的 Changelog 历史时长。当前的 KV 行仍由 [KV 保留](#kv-retention) 控制。

### 本地日志 TTL

在启用[远程日志存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/#remote-log)（默认启用）的情况下，本地存储和远程存储承担不同职责：

- **本地存储是热数据层**，用于保存近期数据。它提供低延迟的实时尾部读取，并在默认的 Apache Arrow 日志格式下支持[列裁剪](https://fluss.apache.org/docs/engine-flink/reads/#column-pruning)，使流式消费者仅读取所需列。
- **远程存储是冷数据层**，即使本地副本已被移除，仍可在配置的日志保留期内保持较旧日志可读。它支持历史回放以及追赶超过本地窗口的消费者。远程日志读取通常具有更高的可用网络带宽，且不会影响 Fluss 集群的在线读写流量。

请合理规划本地保留时长，以覆盖尾部消费者所需的数据：包括预期的最大消费延迟、故障重启时间以及反压后追赶所需时间，并留出一定余量。远程保留时长则应根据消费者需要回放的历史跨度来规划。这样既能将热工作集保留在本地，又能利用远程存储保存更长的历史记录。

![本地热存储与远程冷存储及各自独立的清理策略](https://fluss.apache.org/assets/images/log-retention-29ea443a21480eba625ff5c3d5aecffe.png)

以下选项控制这两个存储层：

| 选项 | 默认值 | 效果 |
| --- | --- | --- |
| `table.log.ttl` | `7 d` | 控制远程日志的保留时长。 |
| `table.log.local-ttl` | 继承 `table.log.ttl` | 控制本地副本基于 TTL 的清理。设为 `0ms` 可禁用该清理策略。 |
| `table.log.tiered.local-segments` | `2` | 控制基于分段数量的清理策略所保留的最近本地日志分段数。必须大于 0。 |

当两个 TTL 均为正值时，`table.log.local-ttl` 不得超过 `table.log.ttl`。本地日志副本在上传到远程存储后，只要达到本地 TTL **或**分段数上限中的**任意一个**条件，即可被移除。将本地 TTL 设为 `0ms` 仍会保留基于分段数的清理策略。

例如，如果消费者通常最多延迟 30 分钟，且需要额外 1 小时用于重启和追赶，可以将 `table.log.local-ttl = '2 h'` 作为带余量的初始配置；如果消费者需要 7 天的回放历史，则设置 `table.log.ttl = '7 d'`。同时，请根据峰值写入速率和每个分桶的分段滚动频率合理设置 `table.log.tiered.local-segments`，以覆盖这 2 小时的热数据窗口。默认的 2 个分段**并不能**保证本地保留 2 小时数据：基于分段数的策略可能会在本地 TTL 到期之前就移除本地副本。超出剩余本地窗口的读取将访问远程存储。

上述三个表选项均支持 `ALTER TABLE ... SET` 和 `ALTER TABLE ... RESET`。请参阅 [更新配置](https://fluss.apache.org/docs/maintenance/operations/updating-configs/#updating-table-configs)。

### 活跃分段滚动（Active-segment Rolling）

对于低流量表，可以启用服务端选项 `log.retention.roll-active-segment.enabled`，使已过期的活跃日志即使在没有新数据写入的情况下，也能符合上传和清理条件。该选项**默认禁用**，并支持[动态集群更新](https://fluss.apache.org/docs/maintenance/operations/updating-configs/#updating-cluster-configs)。过期时间遵循上述生效的本地日志 TTL。

从 v0.9 升级时，请在所有 CoordinatorServer 和 TabletServer 均升级至 v1.0 且升级完成后，再启用该选项。之后可按 [1.0 升级说明](https://fluss.apache.org/docs/maintenance/operations/upgrade-notes-1.0/#active-segment-retention-rollout) 所述动态开启。

## KV 保留（KV Retention）

### 主键表的行级 TTL

创建主键表时可配置行级 TTL：

| 选项 | 默认值 | 效果 |
| --- | --- | --- |
| `table.kv.ttl` | 未设置时禁用 | 使单条 KV 行过期。配置时必须至少为 **1 毫秒**。 |
| `table.kv.ttl.time-column` | 未设置；使用处理时间 | 使用指定列的事件时间判断行是否过期。需配合 `table.kv.ttl` 使用。 |

![超过七天 KV TTL 的行被移除，其余行继续保留](https://fluss.apache.org/assets/images/kv-retention-a87698e134c73effb9f747d669bdcbb6.png)

例如，以下表按事件时间在 7 天后使行过期，同时保留 1 天的 Changelog：

**Flink SQL**

```sql
CREATE TABLE pk_table
(
    id BIGINT,
    event_time BIGINT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'bucket.num' = '4',
    'table.kv.ttl' = '7 d',
    'table.kv.ttl.time-column' = 'event_time',
    'table.log.ttl' = '1 d'
);
```

省略 `table.kv.ttl.time-column` 则使用处理时间（Processing Time）。若使用事件时间，该列必须为 `BIGINT`（纪元毫秒数）、`TIMESTAMP` 或 `TIMESTAMP_LTZ` 类型。`TIMESTAMP` 类型使用 TabletServer 的系统时区，各服务器之间必须保持时区一致。事件时间值为 `NULL` 的行不会因行级 TTL 而过期。

请注意以下影响与限制：

- 已过期的行在后台清理运行之前可能仍然可查询。
- KV TTL 清理**不会向 Changelog 发送 DELETE 记录**。因此，`$changelog`/`$binlog` 虚拟表以及 Changelog 消费者无法观测到因 TTL 清理而产生的 `DELETE` 事件。某行被清理后，再次写入相同主键会被视为插入（Insert）。
- 这两个选项必须在建表时配置，目前尚不支持修改或重置。
- 创建 KV-TTL 表之前，必须先将所有服务端升级至 **Fluss 1.0+**。此类表存在后，不支持降级至 1.0 以下版本。

已有的远程快照文件拥有独立的保留策略，由 [`kv.snapshot.num-retained`](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/#remote-snapshot-of-primary-key-table) 控制。

## 分区保留（Partition Retention）

当数据需要按整个时间分区过期时，请使用[自动分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#auto-partitioning)。它同时适用于日志表和主键表。

通过 `table.auto-partition.enabled = 'true'`（默认：`false`）启用，然后配置：

| 选项 | 默认值 | 效果 |
| --- | --- | --- |
| `table.auto-partition.time-unit` | `DAY` | 设置分区创建与过期的日历时间单位。 |
| `table.auto-partition.num-retention` | `7` | 在当前时间单位之前保留的历史时间单位数量。更早的分区将过期。 |
| `table.auto-partition.num-precreate` | `2` | 预创建的分区数量（包含当前分区）。不会延长保留期。 |
| `table.auto-partition.time-zone` | 系统时区 | 设置日历边界所使用的时区。 |

![保留三个历史日分区，并预创建当前及下一个分区](https://fluss.apache.org/assets/images/partition-retention-b4885a0cb0d570289263ddec528cceec.png)

对于按天分区且 `num-retention = '3'` 的表，在 11 月 11 日当天，除当前分区 11 月 11 日外，保留的历史分区为 11 月 8 日至 10 日。默认的预创建数量还会创建 11 月 12 日的分区。向较旧分区写入新行不会延长该分区的保留时间。

日志 TTL 和 KV TTL 可以使保留分区内的数据过期，但更长的日志 TTL 或 KV TTL 不会阻止分区本身过期。保留数量和预创建数量均支持 `ALTER TABLE ... SET` 和 `ALTER TABLE ... RESET`。完整示例和多字段分区规则请参阅 [分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)。

对于数据湖表，已经分层写入数据湖的数据在 Fluss 日志或分区过期后仍可通过联合读取（Union Read）访问，详见 [数据湖数据保留](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/#data-retention)。

完整配置参考请参阅 [Flink 连接器选项](https://fluss.apache.org/docs/engine-flink/options/#storage-options) 和 [服务端配置](https://fluss.apache.org/docs/maintenance/configuration/#log)。
