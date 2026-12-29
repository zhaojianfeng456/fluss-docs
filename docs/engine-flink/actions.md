<!-- Source: https://fluss.apache.org/docs/engine-flink/actions/ -->

# Flink Actions

Fluss 在 Flink 连接器 jar 包中内置了运维作业，称为 actions。使用 `flink run` 运行一个 action：

```shell
<FLINK_HOME>/bin/flink run fluss-flink-1.20-1.0.0.jar <action> [options]
```

传入 `--help` 可列出所有可用的 actions，传入 `<action> --help` 可打印某个 action 的选项。请使用与你的 Flink 运行时匹配的 Flink 1.19 或更高版本的连接器，并搭配支持该 action 元数据 API 的 Fluss 集群。Actions 会直接访问远程存储，因此远程存储对应的 [filesystem jar](https://fluss.apache.org/downloads/#filesystem-jars) 必须放置在 `<FLINK_HOME>/lib` 目录下。

## remove_orphan_files

从 Fluss 远程存储中移除符合条件的孤立文件（orphan files），例如上传失败或删表中断后遗留的文件。该 action 以 Flink 批作业的方式运行：它会从 CoordinatorServer 获取活跃的日志 manifest 和 KV Snapshot，扫描对应的 `log/` 和 `kv/` 目录，并删除未被引用且早于截止时间（cutoff）的可识别文件。数据湖（Lakehouse）数据不在其清理范围内。

对于现有表，清理范围涵盖具有已提交 manifest 的分桶中的远程日志文件，以及具有活跃 KV Snapshot 的分桶中的私有快照文件。共享的 SST 文件会被保留。在 CoordinatorServer 已知的数据库中，如果启用了下方对应选项，清理范围还可以包含孤立的表目录和分区目录。

```shell
<FLINK_HOME>/bin/flink run fluss-flink-1.20-1.0.0.jar remove_orphan_files \
    --bootstrap-server localhost:9123 \
    --all-databases \
    --dry-run
```

| 选项 | 默认值 | 描述 |
| --- | --- | --- |
| `--bootstrap-server` | （必填） | Fluss bootstrap servers，例如 `localhost:9123`。 |
| `--database` | （必填） | 要清理的数据库。`--database` 和 `--all-databases` 必须且只能指定其一，两者互斥。 |
| `--all-databases` | （必填） | 清理所有数据库。`--database` 和 `--all-databases` 必须且只能指定其一，两者互斥。 |
| `--table` | （无） | 将清理范围限制为 `--database` 中的单张表。同时会禁用该数据库的孤立表扫描。 |
| `--older-than` | 当前时间 - 3 天 | 带时区偏移的 ISO-8601 时间戳形式的截止时间，例如 `2024-01-01T00:00:00Z`。仅删除修改时间早于该时间的文件。必须至少为 1 天前。请选择长于预期上传和恢复操作耗时的保留间隔，并确保文件系统提供准确的修改时间。 |
| `--dry-run` | false | 仅报告将要删除的内容，而不实际执行删除。 |
| `--parallelism` | Flink 默认值 | 扫描与删除阶段的并行度。 |
| `--remote-fs-op-rate-limit-per-second` | 100 | 作业级别的远程文件系统操作（列举、读取 manifest 和删除）尽力而为（best-effort）的目标速率限制。扫描与删除阶段会将其拆分到 `--parallelism` 个 subtask 上，每个 subtask 至少为 1 op/s；当并行度超过配置的目标值时，总扫描速率可能会超过该目标值。 |
| `--allow-delete-manifest` | false | 同时删除孤立的 `.manifest` 文件。默认保留这些文件，因为删除活跃的 manifest 文件会破坏分桶的元数据链。 |
| `--allow-clean-orphan-tables` | false | 清理 CoordinatorServer 已不再知晓的表目录中符合条件的文件。默认情况下，它们仅会在审计日志中记录为 `action=skip_orphan_table`。 |
| `--allow-clean-orphan-partitions` | false | 清理 CoordinatorServer 已不再知晓的分区目录中符合条件的文件。默认情况下，它们仅会在审计日志中记录为 `action=skip_orphan_partition`。 |
| `--conf <key>=<value>` | （无） | 额外配置，可重复指定。`fs.*` 键用于配置远程文件系统访问；`client.*` 键用于配置 Fluss 客户端，参见 [身份认证](https://fluss.apache.org/docs/security/authentication/)。在范围枚举阶段，客户端命名空间中可能也需要文件系统设置。对于 OSS，请同时提供匹配的 `fs.oss.*` 和 `client.fs.oss.*` 设置（例如 `fs.oss.region` 和 `client.fs.oss.region`）。可接受的键取决于所使用的文件系统插件。 |

注意事项：

- 在 dry-run 模式下，可通过 `would_delete` 事件检查候选文件。该模式下的汇总删除计数和回收字节数统计代表计划执行的工作量，而非对存储的实际更改。目录计数仅包含检查时已经为空的目录。
- 请先使用 `--dry-run` 运行，并在 Flink TaskManager 日志中检查 `fluss.orphan.audit` logger 的输出。每行日志都包含一个 `action=`，例如 `would_delete`、`would_delete_dir`、`deleted`、`dir_deleted`、`skip_unknown`、`skip_orphan_table`、`skip_orphan_partition` 或 `bucket_aborted`，此外还会有一条 `action=summary` 日志报告汇总计数器。请将跳过和失败事件与汇总信息结合起来审查，以了解哪些路径已被处理；仅作业完成并不意味着每个路径都已被清理。如需列出孤立表目录或分区目录中的文件，请将 `--dry-run` 与对应的 `--allow-clean-orphan-*` 参数结合使用。
- 主键表 `shared/` 目录下的共享 SST 文件会被保留，即使位于孤立表目录或分区目录中也是如此。当前版本的 action 不会解析共享 SST 的引用关系。
- 截止时间在作业启动时固定。文件是否符合清理条件取决于其文件系统修改时间与该截止时间的相对关系。
