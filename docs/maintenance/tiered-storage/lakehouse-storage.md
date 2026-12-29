<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/ -->

# 湖仓存储

Fluss 利用 Apache Paimon、Apache Iceberg、Apache Hudi 和 Lance 等广为人知的湖仓存储方案作为分层存储层。分层服务（Tiering Service）会持续将 Fluss 数据分层写入湖仓存储，随后这些数据既可以由 Fluss 客户端以流式方式读取，也可以由 Flink、Spark、StarRocks 等外部系统直接访问。

有关部署说明，请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。

有关架构详情，请参阅[分层服务](https://fluss.apache.org/docs/streaming-lakehouse/tiering-service/)。

## 依赖项

Apache Fluss 将基于 Flink 的分层服务 JAR 包发布到了 Maven Central：

| Artifact | Jar |
| --- | --- |
| Fluss Flink tiering service | [fluss-flink-tiering-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-tiering/1.0.0/fluss-flink-tiering-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-flink-tiering</artifactId>
  <version>1.0.0</version>
</dependency>
```

请按照[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 文件。

## 集群配置

湖仓存储在 `server.yaml` 中使用 `datalake.` 前缀进行配置：

**server.yaml**

```yaml
datalake.format: paimon
datalake.paimon.metastore: filesystem
datalake.paimon.warehouse: /tmp/paimon
```

Fluss 会移除配置中的 `datalake.<format>.` 前缀，并使用剩余配置来创建数据湖 Catalog。

有关各格式的详细配置，请参阅：

- [Paimon](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/)
- [Iceberg](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/)
- [Hudi](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/hudi/)
- [Lance](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/lance/)

## 表级选项

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `table.datalake.enabled` | Boolean | false | 为此表启用湖仓存储 |
| `table.datalake.freshness` | Duration | 3min | Fluss 与数据湖表之间的最大延迟 |
| `table.datalake.format` | String | - | 数据湖格式（paimon、iceberg、hudi、lance），默认继承集群配置 |
| `table.datalake.auto-compaction` | Boolean | false | 在数据湖中自动触发合并（compaction） |
| `table.datalake.auto-expire-snapshot` | Boolean | false | 在数据湖中自动过期 Snapshot |

示例：

**Flink SQL**

```sql
CREATE TABLE my_table (
    id BIGINT PRIMARY KEY NOT ENFORCED,
    name STRING
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '1min'
);
```

## 分层服务选项

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `lake.tiering.auto-expire-snapshot` | Boolean | false | 即使 `table.datalake.auto-expire-snapshot` 为 `false`，也在提交时自动触发 Snapshot 过期 |
| `lake.tiering.io.tmp.dirs` | String | Flink 临时目录 | 用于存放临时 I/O 文件的本地目录。如果未配置，则在每个 Flink 临时目录下使用 `fluss` 子目录。多个目录之间用逗号或系统路径分隔符分隔 |

## 数据保留

在结合联合读取 (Union Read) 使用湖仓存储时：

- **过期的 Fluss 日志数据**（由 `table.log.ttl` 控制）如果此前已分层入湖，仍可通过数据湖访问
- **已清理的分区**（由 `table.auto-partition.num-retention` 控制）如果此前已分层入湖，仍可通过数据湖访问

这使得 Fluss 只需存储近期数据，而由数据湖作为完整的历史归档存储。
