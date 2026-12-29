<!-- Source: https://fluss.apache.org/docs/table-design/data-distribution/partitioning/ -->

# 分区（Partitioning）

## 分区表

在 Fluss 中，**分区表（Partitioned Table）**基于一个或多个分区键组织数据，为大规模数据集提供了提升查询性能和可管理性的手段。分区允许系统将数据划分为不同的分段，每个分段对应分区键的特定值。

对于分区表，Fluss 支持三种分区管理策略：

- **手动管理分区**：用户可以手动创建新分区或删除已有分区。有关如何创建或删除分区，请参阅 [添加分区](https://fluss.apache.org/docs/engine-flink/ddl/#add-partition) 和 [删除分区](https://fluss.apache.org/docs/engine-flink/ddl/#drop-partition)。
- **自动管理分区**：根据建表时配置的自动分区规则自动创建分区，并自动移除过期分区，防止数据无限增长。请参阅 [自动分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#auto-partitioning)。
- **动态创建分区**：根据写入表中的数据自动创建分区。请参阅 [动态分区](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/#dynamic-partitioning)。

这三种策略相互正交，可以在同一张表上共存。

> [!NOTE]
> 每个分区的分桶数在分区创建的那一刻即被固定：无论上述哪种策略创建了该分区，它都会采用表当前的 `bucket.num` 作为自身分桶数，并在整个生命周期内保持不变。使用 `ALTER TABLE ... SET ('bucket.num' = ...)` 修改 `bucket.num` 仅影响此后创建的分区——已有分区（包括为未来日期预创建的分区）会保留原有分桶数。请参阅[调整未来分区的分桶数](https://fluss.apache.org/docs/table-design/data-distribution/bucketing/#rescaling-bucket-count-for-future-partitions)。

### 多字段分区表

分区表（无论是主键表还是日志表）均支持基于多个字段配置分区键。这允许用户使用字段值组合来切分数据，实现更细粒度的数据组织、管理与查询优化。

例如，在 `Order` 主键表中，可以将分区键定义为 `(date, region)`。数据将存储在对应特定组合的分区中，例如 `date=2025-04-05, region=US`。用户可以在流式查询中利用分区裁剪（例如按 `region=US` 过滤），通过分区下推提升读取性能。

### 分区表的核心优势

- **提升查询性能**：通过将查询范围缩小到特定分区，系统读取的数据量更少，从而缩短查询执行时间。
- **数据组织清晰**：分区有助于从逻辑上组织数据，使其更易于管理和查询。
- **良好的可扩展性**：对大数据集进行分区可以将数据分布到更小、更易管理的块中，提升系统可扩展性。

## 限制条件

- 分区键必须是 Fluss 原生数据类型，且不能嵌套在 Map 或 List 中。
- 对于自动分区表，分区键可以是一个或多个。如果表只有一个分区键，则同时支持自动创建和自动过期分区；否则仅允许自动过期。
- 如果表是主键表，分区键必须是主键的子集。
- 自动分区规则只能在创建分区表时配置，但 `table.auto-partition.num-retention` 和 `table.auto-partition.num-precreate` 除外——这两项可以在建表后通过 `ALTER TABLE ... SET` 或 `ALTER TABLE ... RESET` 修改。对于具有多个分区键的表，`table.auto-partition.num-precreate` 必须保持为 `0`。

## 自动分区（Auto Partitioning）

### 示例

自动分区规则通过表选项进行配置。以下示例演示了使用 Flink SQL 创建一张支持自动分区的表 `site_access`：

**Flink SQL**

```sql
CREATE TABLE site_access(
  event_day STRING,
  site_id INT,
  city_code STRING,
  user_name STRING,
  pv BIGINT,
  PRIMARY KEY(event_day, site_id) NOT ENFORCED 
) PARTITIONED BY (event_day) WITH (
  'table.auto-partition.enabled' = 'true',
  'table.auto-partition.time-unit' = 'YEAR',
  'table.auto-partition.num-precreate' = '5',
  'table.auto-partition.num-retention' = '2',
  'table.auto-partition.time-zone' = 'Asia/Shanghai'
);
```

在此示例中，当自动分区任务运行时（Fluss 会在后台定期对所有表执行检查），系统会以 `YEAR` 为分区粒度预创建 5 个分区，保留 2 个历史分区，并将时区设置为 `Asia/Shanghai`。

### 表选项

| 选项 | 类型 | 是否必需 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| table.auto-partition.enabled | Boolean | 否 | false | 是否为该表启用自动分区。默认禁用。启用自动分区后，表的分区将自动创建。 |
| table.auto-partition.key | String | 否 | (无) | 当表使用多个分区键分区时，该配置定义用于自动分区的基于时间的分区键。自动分区通过将分区的时间值与当前系统时间比较，自动处理分区（包括创建新分区和移除过期分区）。在使用多个分区键（如复合分区策略）的表中，该选项决定以哪个键作为主时间维度来执行自动分区决策。如果表只有一个分区键，则无需此配置；否则必须指定。 |
| table.auto-partition.time-unit | ENUM | 否 | DAY | 自动创建分区的时间粒度。默认值为 `DAY`。有效值为 `HOUR`、`DAY`、`MONTH`、`QUARTER`、`YEAR`。若为 `HOUR`，自动创建分区格式为 `yyyyMMddHH`；若为 `DAY`，格式为 `yyyyMMdd`；若为 `MONTH`，格式为 `yyyyMM`；若为 `QUARTER`，格式为 `yyyyQ`；若为 `YEAR`，格式为 `yyyy`。 |
| table.auto-partition.time-format | String | 否 | 基于时间单位 | 自动创建分区的 `DateTimeFormatter` 格式模式。自定义格式必须按从大到小的时间单位顺序排列字段，包含 `table.auto-partition.time-unit` 所需的每个字段，并使用定宽数字字段。例如，`yyyy-MM-dd` 对于 `DAY` 是有效格式。 |
| table.auto-partition.num-precreate | Integer | 否 | 2 | 每次自动分区检查时要预创建的分区数量。例如，如果当前检查时间为 2024-11-11 且该值配置为 3，则会预创建 `20241111`、`20241112`、`20241113` 三个分区。如果某个分区已存在，则跳过创建。默认值为 2，即预创建 2 个分区；当 `table.auto-partition.time-unit` 为 `DAY`（默认）时，预创建当天和明天的分区。对于具有多个分区键的分区表，不支持预创建，若建表时未显式指定则会自动设为 0。该选项可在建表后通过 `ALTER TABLE ... SET` 或 `ALTER TABLE ... RESET` 修改。 |
| table.auto-partition.num-retention | Integer | 否 | 7 | 每次自动分区检查时为自动创建分区保留的历史分区数量。例如，如果当前检查时间为 2024-11-11、时间单位为 `DAY` 且该值配置为 3，则会保留历史分区 `20241108`、`20241109`、`20241110`，早于 `20241108` 的分区将被删除。默认值为 7。该选项可在建表后通过 `ALTER TABLE ... SET` 或 `ALTER TABLE ... RESET` 修改。 |
| table.auto-partition.time-zone | String | 否 | 系统时区 | 自动分区使用的时区，默认与系统时区相同。 |

### 历史分区访问（Historical Partition Access）

在使用历史分区访问之前，请确保已完成 [Paimon 服务端配置](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/#historical-partition-access-setup)。

自动分区最终会移除超出配置保留窗口的分区。一旦原始 Fluss 分区被移除，即使已有数据已经分层写入 Paimon，迟到记录也无法写入该分区，主键点查也无法在 Fluss 中找到其数据行。历史分区访问无需重建已过期分区即可提供读写访问能力。这是一项表级能力，与访问该表的计算引擎无关。

在符合条件的表上启用该能力：

```sql
ALTER TABLE my_partitioned_table SET (
  'table.datalake.historical-partition.enabled' = 'true'
);
```

> [!WARNING]
> 启用或禁用 `table.datalake.historical-partition.enabled` 后，请重启所有需要历史分区访问的已有写入作业和点查作业，以便客户端重新加载更新后的表配置。

启用后，Coordinator 会创建并保留一个内部系统分区 `__historical__`：

- **写入**：日志表和主键表会将发往过期分区的记录路由到该系统分区，同时保留每条记录的原始分区名。分层服务（Tiering Service）会将这些记录写回其原始 Paimon 分区。
- **读取**：即使原始 Fluss 分区已不存在，主键点查仍可继续解析对应行。历史读取目前仅支持主键点查。

该选项默认禁用，目前具有以下前置要求和限制：

- 表必须使用 Paimon 数据湖存储，且 `table.datalake.enabled` 和 `table.auto-partition.enabled` 均设为 `true`。
- 表必须恰好包含一个分区键。
- 启用历史分区访问期间无法调整分桶数，且在表的分桶数被调整过之后无法启用该选项。

禁用该选项会移除内部系统分区。

### 分区生成规则

自动分区表的时间单位 `auto-partition.time-unit` 可取值为 `HOUR`、`DAY`、`MONTH`、`QUARTER` 或 `YEAR`。自动分区将使用以下格式创建分区：

| 时间单位 | 分区格式 | 示例 |
| --- | --- | --- |
| HOUR | yyyyMMddHH | 2024091922 |
| DAY | yyyyMMdd | 20240919 |
| MONTH | yyyyMM | 202409 |
| QUARTER | yyyyQ | 20241 |
| YEAR | yyyy | 2024 |

可以使用 `table.auto-partition.time-format` 覆盖默认格式。自定义格式必须满足以下所有规则：

- 时间字段按从最大单位到最小单位的顺序排列。
- 包含影响所配置分区粒度的所有字段。
- 数字字段使用固定宽度：年份 4 位，月份、日期、小时各 2 位，季度 1 位。
- 不支持使用 `[` 和 `]` 的可选模式段，因为每个分区值都必须包含所有必需字段。

例如，`yyyy-MM-dd` 是有效的 `DAY` 格式；而 `MM-yyyy` 字段顺序错误、`yyyy-MM` 缺少日期、`yyyy-M-dd` 使用了变宽月份，因此都会被拒绝。生成的值还必须是有效的 Fluss 分区值：长度不超过 200 个 ASCII 字母、数字、下划线或连字符，且不能以保留前缀 `__` 开头。因此，`yyyy/MM/dd` 无效，因为不允许包含 `/`。字面量文本可以用引号括起，例如针对 `QUARTER` 使用 `yyyy-'Q'Q`。当自动分区键为 `DATE` 类型时，时间单位必须为 `DAY` 且格式必须为 `yyyy-MM-dd`。

禁用自动分区时，已配置的时间格式会被保留，仍用于校验手动创建的分区名，但会跳过保留期检查。

### Fluss 集群配置

以下是与 Fluss 集群和自动分区相关的配置项：

| 选项 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| auto-partition.check.interval | Duration | 10 minutes | 自动分区检查的时间间隔。默认设置为 10 分钟，表示每 10 分钟检查一次表的分区状态以判断是否满足自动分区条件；若不满足，则自动创建或删除分区。 |

## 动态分区（Dynamic Partitioning）

**动态分区**是客户端默认启用的特性，允许客户端根据写入表中的数据自动创建分区。当无法提前预知分区集合时，该特性尤为实用，省去了手动创建分区的操作。在使用多字段分区时它也特别有用，因为自动分区目前仅支持单字段分区的自动创建。

请注意，动态创建的分区受 Fluss 集群配置的 `max.partition.num` 限制，每个分区的分桶数受 `max.bucket.num` 限制。

### 客户端选项

| 选项 | 类型 | 是否必需 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| client.writer.dynamic-create-partition.enabled | Boolean | 否 | true | 是否为客户端写入器启用动态创建分区。启用后，如果在数据写入期间遇到尚不存在的新分区，将自动创建该分区。 |
