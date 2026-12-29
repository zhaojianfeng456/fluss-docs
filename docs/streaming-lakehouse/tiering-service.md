<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/tiering-service/ -->

# 分层服务（Tiering Service）

分层服务（Tiering Service）持续将 Fluss 中的实时数据压缩并分层写入所配置的数据湖格式（Paimon、Iceberg、Hudi 或 Lance），以实现高性价比的长期存储与分析能力。

## 概述

分层服务以 Apache Flink 作业的形式实现，主要负责：

- 从启用了湖仓存储的 Fluss 表中读取记录
- 将数据写入所配置的数据湖格式（Paimon、Iceberg、Hudi 或 Lance）
- 在 Fluss 与数据湖之间保持精确一次（exactly-once）语义
- 以增量方式运行，仅同步尚未分层的数据段

> [!WARNING]
>
> 切勿通过外部引擎修改由分层服务管理的数据湖表的 Schema。分层服务要求数据湖表的 Schema 与 Fluss 表的 Schema 保持同步，Schema 不一致会导致分层作业持续失败并循环重启，直到两者重新匹配为止。对于支持通过 Fluss 进行 Schema 演进的数据湖格式（Paimon 和 Iceberg），应改为在 Fluss 表上使用 `ALTER TABLE` 添加列。关于 Paimon 下的故障现象与恢复步骤，请参阅 [Schema 演进](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/#schema-evolution)。

如需深入了解分层服务的内部原理，请参阅以下系列博客：

- [Tiering Service Deep Dive — Part 1](https://fluss.apache.org/blog/fluss-tiering-service-deep-dive-part1/)
- [Tiering Service Deep Dive — Part 2](https://fluss.apache.org/blog/fluss-tiering-service-deep-dive-part2/)
- [Tiering Service Deep Dive — Part 3](https://fluss.apache.org/blog/fluss-tiering-service-deep-dive-part3/)

有关部署说明，请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。

## 架构

分层服务由三个 Flink 算子（Operator）组成：

| 算子 | 说明 |
| --- | --- |
| **TieringSource** | 从 Fluss 读取记录，并通过 LakeWriter 写入数据湖 |
| **TieringCommitter** | 提交批次，并同时推进 Fluss 和数据湖中的 Offset |
| **No-Op Sink** | Flink 拓扑所需的空 Sink |

### 工作原理

1. **Enumerator** 向 Fluss CoordinatorService 发送心跳并接收表元数据
2. **SplitGenerator** 计算 Fluss Offset 与数据湖 Snapshot Offset 之间的数据增量（delta）
3. 为缺失的数据范围创建 **Splits** 并分配给 Reader
4. **Readers** 从 Fluss TabletServer 拉取记录，并通过 LakeWriter 写入数据湖
5. **Committer** 执行两阶段提交：先提交到数据湖，然后更新 Fluss Coordinator
6. 按照 `table.datalake.freshness` 间隔重复上述周期

### Split 类型

| 表类型 | Split 类型 | 说明 |
| --- | --- | --- |
| 日志表（仅追加） | TieringLogSplit | 定义连续范围的起始与结束 Offset |
| 主键表 | TieringSnapshotSplit | 引用 Snapshot ID 和用于 CDC 回放的日志 Offset |

## 配置项

### 分层服务配置项

分层作业是一个独立的 Flink 作业，其启动参数分为三组：

- `--fluss.*` — Fluss 客户端配置，例如 `--fluss.bootstrap.servers localhost:9123`
- `--datalake.<format>.*` — 数据湖 Catalog/存储配置；Fluss 会在将剩余键传递给数据湖连接器之前剥离 `datalake.<format>.` 前缀
- `--lake.tiering.*` — 分层作业级别配置，例如 `--lake.tiering.auto-expire-snapshot true`

例如：

```shell
${FLINK_HOME}/bin/flink run \
    -Dparallelism.default=3 \
    /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format paimon \
    --datalake.paimon.metastore filesystem \
    --datalake.paimon.warehouse /tmp/paimon \
    --lake.tiering.auto-expire-snapshot true
```

以下 `--lake.tiering.*` 配置项在启动分层作业时设置：

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `lake.tiering.auto-expire-snapshot` | Boolean | false | 提交时自动触发快照过期 |
| `lake.tiering.io.tmp.dirs` | String | Flink 临时目录 | 用于存放临时 I/O 文件的本地目录。如未配置，将在每个 Flink 临时目录下使用 `fluss` 子目录。多个目录请使用逗号或系统路径分隔符分隔 |

### 表级配置项

以下 `table.datalake.*` 配置项在创建或修改表时按表配置，而非在分层作业上配置：

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `table.datalake.enabled` | Boolean | false | 为该表启用湖仓存储 |
| `table.datalake.freshness` | Duration | 3min | Fluss 与数据湖数据之间的最大延迟 |
| `table.datalake.auto-compaction` | Boolean | false | 在数据湖中自动触发 Compaction |
| `table.datalake.auto-expire-snapshot` | Boolean | false | 在数据湖中自动过期快照 |

## 扩缩容

分层服务是无状态的，可通过调整 Flink 并行度进行扩缩容：

```shell
${FLINK_HOME}/bin/flink run \
    -Dparallelism.default=6 \
    /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    ...
```

多个分层服务作业可以同时运行。它们由 Fluss 集群统一协调，以确保精确一次语义和自动负载均衡。

## 监控

用于监控分层服务的关键指标可通过 Flink 的指标系统获取。有关湖仓分层指标的详细信息，请参阅[监控指标](https://fluss.apache.org/docs/maintenance/observability/monitor-metrics/#tiering-service-metrics)。
