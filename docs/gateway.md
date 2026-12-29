<!-- Source: https://fluss.apache.org/docs/gateway/ -->

# Fluss Gateway

> [!CAUTION]
>
> Fluss Gateway 在 Fluss 1.0 中作为预览版引入。其 API 与配置可能在后续版本中发生变化。

Fluss Gateway 是一个无状态 REST 服务，支持元数据管理、DDL 操作以及感知 Schema 的批量写入。任意 Gateway 实例都可以处理任意请求，因此可以在负载均衡器后水平扩展多个实例。

如需查看端到端实战教程——通过 Gateway 写入事件并通过 Paimon Lakehouse 进行查询——请参阅 [将 HTTP 事件写入实时湖仓](https://fluss.apache.org/docs/quickstart/gateway-lakehouse/)。有关如何以二进制发行版或容器方式运行 Gateway，请参阅 [部署 Fluss Gateway](https://fluss.apache.org/docs/install-deploy/deploying-gateway/)。

## 能力与限制

| 领域 | 支持的操作 |
| --- | --- |
| 服务 | 健康检查、就绪检查、集群发现以及 OpenAPI 3.1 |
| 元数据 | 列出数据库、表和分区；查看表详情 |
| 数据库 DDL | 创建和删除数据库 |
| 表 DDL | 创建、校验、修改和删除表 |
| 分区 DDL | 添加和删除分区 |
| 记录 | 批量追加（append）、更新插入（upsert）、部分更新（partial update）和删除（delete） |

1.0 预览版暂不支持 HTTP 调用方认证、终端用户身份透传、主键查询或前缀查询、日志扫描或其他记录读取操作。

## 开始之前

### 配置

为每个 Fluss 集群配置 `gateway.cluster.<id>.bootstrap.servers`。下文示例使用名为 `default` 的集群以及监听在 `127.0.0.1:8080` 的 REST 监听器。

环境变量会覆盖配置文件中的设置：将配置键转为大写，并在各段之间使用双下划线连接。例如，`gateway.cluster.default.bootstrap.servers` 映射为 `FLUSS_GATEWAY__CLUSTER__DEFAULT__BOOTSTRAP__SERVERS`。

完整的配置项与默认值请参阅 [`conf/gateway.yaml`](https://github.com/apache/fluss/blob/main/fluss-gateway/conf/gateway.yaml)。

### 安全

1.0 预览版仅实现了 `trust` 模式：REST 监听器不会对调用方进行身份认证，也不终止 TLS。`password`、`token` 和 `trusted-header` 为保留值，不会对请求提供保护。

请将 Gateway 部署在终止 TLS 且经过认证的 Ingress 之后。容器默认监听 `0.0.0.0`；请通过网络控制限制对 REST 端口和 Prometheus 端口的访问。

Gateway 为每个 Fluss 集群使用一条共享服务连接。启用 SASL/PLAIN 时，Fluss 会以配置的服务账号身份对所有请求进行鉴权，不会转发 HTTP 调用方身份。请仅授予服务账号所需的最小权限，并避免将其凭据留在镜像或源码仓库中。

### 健康检查

`GET /health` 报告进程存活状态。`GET /ready` 报告 Gateway 是否接受请求，但不检查 Fluss 连通性。如果 Fluss 不可用，`/ready` 仍可能返回 HTTP 200，而元数据、DDL 或写入请求会返回带有 `Retry-After` 的 HTTP 503。

有关受管部署中的探针与排空行为，请参阅 [健康检查与优雅关闭](https://fluss.apache.org/docs/install-deploy/deploying-gateway/#health-checks-and-graceful-shutdown)。

## 创建表与写入记录

设置示例中使用的端点和资源名称：

```bash
GATEWAY_URL=http://127.0.0.1:8080
CLUSTER=default
DATABASE=gateway_demo
```

### 创建数据库

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases" \
  -d "{\"database\":\"$DATABASE\"}"
```

### 创建日志表并追加记录

省略 `primary_key` 即可创建日志表：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables" \
  -d '{
    "table_name": "events",
    "columns": [
      {"name": "event_id", "data_type": {"type": "BIGINT"}, "nullable": false},
      {"name": "message", "data_type": {"type": "STRING"}, "nullable": false}
    ],
    "distribution": {"bucket_count": 1, "bucket_keys": []}
  }'
```

追加字段与表 Schema 匹配的行：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/events/records" \
  -d '{
    "entries": [
      {"id": "event-1", "append": {"event_id": "1", "message": "created"}},
      {"id": "event-2", "append": {"event_id": "2", "message": "updated"}}
    ]
  }'
```

当 JSON 数值精度不足时，请对 `BIGINT` 和 `DECIMAL` 值使用十进制字符串表示。

### 创建主键表并修改记录

设置 `primary_key` 即可创建主键表。分桶键（bucket keys）必须是主键的子集：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables" \
  -d '{
    "table_name": "users",
    "columns": [
      {"name": "user_id", "data_type": {"type": "INTEGER"}, "nullable": false},
      {"name": "name", "data_type": {"type": "STRING"}, "nullable": true},
      {"name": "note", "data_type": {"type": "STRING"}, "nullable": true}
    ],
    "primary_key": ["user_id"],
    "distribution": {"bucket_count": 1, "bucket_keys": ["user_id"]}
  }'
```

对于不含自增列的主键表，省略 `partial_update_columns` 会使 `upsert` 执行整行写入。未提供的可空列将被写入 null：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/users/records" \
  -d '{
    "entries": [
      {"id": "user-1", "upsert": {"user_id": 1, "name": "Alice", "note": "active"}},
      {"id": "user-2", "upsert": {"user_id": 2, "name": "Bob", "note": "active"}}
    ]
  }'
```

包含自增列的表是个例外：必须提供 `partial_update_columns`，且必须包含所有主键列，同时不能包含自增列。省略 `partial_update_columns` 或指定自增列都会返回 HTTP 400。

执行部分更新时，需要列出主键列和目标更新列。表中所有非主键、非自增列都必须允许为 null；未列出的列会保留原值：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/users/records" \
  -d '{
    "partial_update_columns": ["user_id", "note"],
    "entries": [
      {"id": "user-1-note", "upsert": {"user_id": 1, "note": "updated"}}
    ]
  }'
```

按主键删除行：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/users/records" \
  -d '{"entries": [{"id": "delete-user-2", "delete": {"user_id": 2}}]}'
```

### 检查写入结果

成功写入两行的批次会返回如下结果：

```json
{
  "row_count": 2,
  "success_count": 2,
  "error_count": 0,
  "successes": [{"id": "user-1"}, {"id": "user-2"}],
  "failures": []
}
```

- 每个条目必须且只能包含 `append`、`upsert` 或 `delete` 中的一个。
- 条目 `id` 在单次请求内必须唯一。它用于关联处理结果，但不是跨请求的幂等键。
- HTTP 200 响应中仍可能包含部分失败。请同时检查 `successes` 和 `failures`。
- Schema 校验错误会在提交任何行之前以 HTTP 400 拒绝整个批次。
- 从调用方视角看，投递语义为至少一次（at-least-once）。重试可能导致日志表重复追加，而 `timeout` 结果对应的写入也可能已经生效。

默认单次请求限制为 10,000 行和 32 MiB。超出任一限制时，Gateway 返回 HTTP 413；当写入并发准入或限流配额耗尽时，返回带有 `Retry-After` 的 HTTP 429。

## 查看元数据与清理资源

查看 `users` 表详情：

```bash
curl -sS --fail-with-body \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/users"
```

Gateway 元数据 API 仅返回 Schema，不返回表记录。在当前版本中，请使用原生 Fluss 客户端读取记录。

在删除数据库之前先删除表：

```bash
curl -sS --fail-with-body -X DELETE \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/users"
curl -sS --fail-with-body -X DELETE \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/events"
curl -sS --fail-with-body -X DELETE \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE"
```

删除非空数据库会返回 HTTP 409。

## API 参考

`GET /v1/openapi.json` 返回生成的 OpenAPI 文档。有关表结构变更、分区、数据类型、分页和错误码的详细信息，请参阅 [源规范文件](https://github.com/apache/fluss/blob/main/fluss-gateway/openapi.yaml)。
