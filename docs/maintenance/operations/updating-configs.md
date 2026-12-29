<!-- Source: https://fluss.apache.org/docs/maintenance/operations/updating-configs/ -->

# 动态更新配置

## 概述

Fluss 允许动态更新集群配置或表配置，无需重启集群或重建表。本节介绍如何修改并应用这些配置。

## 更新集群配置

从 Fluss 0.8 版本起，部分服务端配置可以在不重启服务器的情况下动态更新。

目前支持动态更新的服务端配置包括：

- `datalake.enabled`：控制集群是否启用湖仓表的创建和管理。当显式将该选项配置为 `true` 时，必须同时配置 `datalake.format`。
- `datalake.format`：指定湖仓格式，例如 `paimon`、`iceberg`。显式启用湖仓存储时，需与 `datalake.enabled = true` 配合使用。
- 以 `datalake.${datalake.format}` 为前缀的配置项。
- `log.retention.roll-active-segment.enabled`：控制在生效的本地清理 TTL 过期且高水位（high watermark）达到日志末尾偏移量（log end offset）后，是否允许滚动（roll）非空的活跃日志段（active segment）。详见 [TTL](https://fluss.apache.org/docs/table-design/data-distribution/ttl/#active-segment-rolling)。
- `kv.rocksdb.shared-rate-limiter.bytes-per-sec`：控制 TabletServer 上所有 RocksDB 实例共享的刷盘和压缩写入速率。该限流器始终处于启用状态。可设置为较低值（如 `100MB`）以限制速率，或设置为极大值以实质上禁用限流。
- `security.sasl.plain.credentials`：添加、修改或移除可通过 SASL/PLAIN 认证的用户，详见[认证](https://fluss.apache.org/docs/security/authentication/#managing-multiple-users)。
- `server.historical-partition.thread-pool.max-size`：修改用于历史分区操作的最大线程数。
- `netty.server.max-queued-historical-requests`：修改在触发新操作限流之前，允许的在途（in-flight）历史分区操作（包括查询和写入）的最大数量。

你可以使用 [Java 客户端](#使用-java-客户端)或 [Flink SQL](#使用-flink-sql) 更新集群配置。

**Tab: Java Client**

```java
// 启用 Paimon 格式的湖仓存储
admin.alterClusterConfigs(
        Arrays.asList(
                new AlterConfig(DATALAKE_ENABLED.key(), "true", AlterConfigOpType.SET),
                new AlterConfig(DATALAKE_FORMAT.key(), "paimon", AlterConfigOpType.SET)));

// 禁用湖仓存储
admin.alterClusterConfigs(
        Collections.singletonList(
                new AlterConfig(DATALAKE_ENABLED.key(), "false", AlterConfigOpType.SET)));

// 将 RocksDB 共享限流器设置为 200MB/秒
admin.alterClusterConfigs(
        Collections.singletonList(
                new AlterConfig(KV_SHARED_RATE_LIMITER_BYTES_PER_SEC.key(), "200MB", AlterConfigOpType.SET)));
```

`AlterConfig` 类包含三个属性：

- `key`：要修改的配置键（例如 `datalake.format`）
- `value`：要设置的配置值（例如 `paimon`）
- `opType`：操作类型，可为 `AlterConfigOpType.SET` 或 `AlterConfigOpType.DELETE`

**Tab: Flink SQL**

```sql
-- 切换到 Fluss Catalog（如果你的 Catalog 名称不同，请替换 'fluss_catalog'）
USE fluss_catalog;

-- 启用 Paimon 格式的湖仓存储
CALL sys.set_cluster_configs(
  config_pairs => 'datalake.enabled', 'true', 'datalake.format', 'paimon'
);

-- 禁用湖仓存储
CALL sys.set_cluster_configs(
  config_pairs => 'datalake.enabled', 'false'
);

-- 将 RocksDB 共享限流器设置为 200MB/秒
CALL sys.set_cluster_configs(
  config_pairs => 'kv.rocksdb.shared-rate-limiter.bytes-per-sec', '200MB'
);

-- 允许滚动已过期的活跃日志段
CALL sys.set_cluster_configs(
  config_pairs => 'log.retention.roll-active-segment.enabled', 'true'
);
```

有关 `get_cluster_configs`、`set_cluster_configs`、`append_cluster_configs`、`subtract_cluster_configs` 和 `reset_cluster_configs` 存储过程的详细文档，请参阅[存储过程（Procedures）](https://fluss.apache.org/docs/engine-flink/procedures/#cluster-configuration-procedures)。

## 更新表配置

表上的连接器选项（包括[存储选项](https://fluss.apache.org/docs/engine-flink/options/#storage-options)）可以通过 [ALTER TABLE ... SET](https://fluss.apache.org/docs/engine-flink/ddl/#alter-table) 语句动态更新。示例如下：

```sql
-- 为指定表启用湖仓存储
ALTER TABLE my_table SET ('table.datalake.enabled' = 'true');
```
