<!-- Source: https://fluss.apache.org/docs/quickstart/gateway-lakehouse/ -->

# 将 HTTP 事件摄入实时湖仓

本快速入门演示应用程序如何通过 Fluss Gateway REST API 向 Fluss 发送 JSON 格式的订单事件。写入的数据行可立即在 Fluss 中查询，并由湖仓分层服务（Lakehouse Tiering Service）持续分层至 Paimon——全程无需额外的消息队列、数据摄入作业或 Paimon 写入程序。

在本快速入门中，你将完成以下操作：

- 使用 Docker Compose 启动 Fluss、Fluss Gateway、Flink、Paimon 和 RustFS；
- 通过 Gateway REST API 创建启用湖仓集成的表；
- 通过 HTTP 写入 JSON 格式的订单记录；
- 在尚未发生分层前，立即通过 Flink SQL 读回刚写入的记录；
- 验证数据行已持续分层至 Paimon。
![通过 Fluss Gateway 进行 HTTP 摄入与湖仓分层的流程图](https://fluss.apache.org/assets/images/gateway-lakehouse-light-3e246f2817de18a76e7c9ee6413ae009.png)![通过 Fluss Gateway 进行 HTTP 摄入与湖仓分层的流程图](https://fluss.apache.org/assets/images/gateway-lakehouse-dark-f673aa6f18156997c9f08e4eb5d906b0.png)

> [!CAUTION]
>
> Fluss Gateway 是 Fluss 1.0 引入的预览特性。本快速入门使用无认证的 `trust` 模式，仅适用于本地开发。规划生产部署前，请务必阅读 [Fluss Gateway 安全说明](https://fluss.apache.org/docs/next/gateway/#security)。
> Gateway 目前尚不支持读取记录；本指南通过 Flink SQL 读取并验证数据。

## 环境准备

### 前置条件

在开始之前，请确保你的机器上已安装 [Docker](https://docs.docker.com/engine/install/) 以及 [Docker Compose 插件](https://docs.docker.com/compose/install/linux/)。

> [!NOTE]
>
> 我们建议使用较新版本的 Docker 和 [Compose v2](https://docs.docker.com/compose/releases/migrate/)（Compose v1 经少量调整后也可能可用）。

### 启动所需组件

1. 为本指南创建一个工作目录。

```shell
mkdir fluss-quickstart-gateway-lakehouse
cd fluss-quickstart-gateway-lakehouse
```

2. 创建一个 `lib` 目录，并下载 Fluss 服务端所需的 Paimon S3 插件 JAR 包：

```shell
mkdir lib
curl -fL -o "lib/paimon-s3-2.0.0.jar" \
  "https://repo.maven.apache.org/maven2/org/apache/paimon/paimon-s3/2.0.0/paimon-s3-2.0.0.jar"
```

> [!NOTE]
>
> `apache/fluss-quickstart-flink` 镜像已内置本指南所需的 Flink 端依赖，仅需额外下载 Fluss 服务端的 `paimon-s3` 插件并挂载到 Fluss 容器中。

3. 创建一个 `docker-compose.yml` 文件，内容如下：

```yaml
services:
  #begin RustFS (S3-compatible storage)
  rustfs:
    image: rustfs/rustfs:1.0.0-alpha.83
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      - RUSTFS_ACCESS_KEY=rustfsadmin
      - RUSTFS_SECRET_KEY=rustfsadmin
      - RUSTFS_CONSOLE_ENABLE=true
    volumes:
      - rustfs-data:/data
    command: /data
  rustfs-init:
    image: rustfs/rc:v0.1.36
    depends_on:
      - rustfs
    entrypoint: >
      /bin/sh -c "
      until rc alias set rustfs http://rustfs:9000 rustfsadmin rustfsadmin; do
        echo 'Waiting for RustFS...';
        sleep 1;
      done;
      rc mb --ignore-existing rustfs/fluss;
      "
  #end
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      zookeeper:
        condition: service_started
      rustfs-init:
        condition: service_completed_successfully
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: FLUSS://coordinator-server:9123
        remote.data.dir: s3://fluss/remote-data
        s3.endpoint: http://rustfs:9000
        s3.access-key: rustfsadmin
        s3.secret-key: rustfsadmin
        s3.region: us-east-1
        s3.path-style-access: true
        s3.assumed.role.arn: arn:aws:iam::000000000000:role/rustfsadmin
        s3.assumed.role.sts.endpoint: http://rustfs:9000
        datalake.enabled: true
        datalake.format: paimon
        datalake.paimon.metastore: filesystem
        datalake.paimon.warehouse: s3://fluss/paimon
        datalake.paimon.s3.endpoint: http://rustfs:9000
        datalake.paimon.s3.access-key: rustfsadmin
        datalake.paimon.s3.secret-key: rustfsadmin
        datalake.paimon.s3.path.style.access: true
    volumes:
      - ./lib/paimon-s3-2.0.0.jar:/opt/fluss/plugins/paimon/paimon-s3-2.0.0.jar
  tablet-server:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: FLUSS://tablet-server:9123
        data.dir: /tmp/fluss/data
        remote.data.dir: s3://fluss/remote-data
        s3.endpoint: http://rustfs:9000
        s3.access-key: rustfsadmin
        s3.secret-key: rustfsadmin
        s3.region: us-east-1
        s3.path-style-access: true
        s3.assumed.role.arn: arn:aws:iam::000000000000:role/rustfsadmin
        s3.assumed.role.sts.endpoint: http://rustfs:9000
        datalake.enabled: true
        datalake.format: paimon
        datalake.paimon.metastore: filesystem
        datalake.paimon.warehouse: s3://fluss/paimon
        datalake.paimon.s3.endpoint: http://rustfs:9000
        datalake.paimon.s3.access-key: rustfsadmin
        datalake.paimon.s3.secret-key: rustfsadmin
        datalake.paimon.s3.path.style.access: true
    volumes:
      - ./lib/paimon-s3-2.0.0.jar:/opt/fluss/plugins/paimon/paimon-s3-2.0.0.jar
  zookeeper:
    restart: always
    image: zookeeper:3.9.2
  #begin Fluss Gateway
  gateway:
    image: apache/fluss-gateway:1.0.0
    depends_on:
      - coordinator-server
    ports:
      - "8080:8080"
    environment:
      - FLUSS_GATEWAY__CLUSTER__DEFAULT__BOOTSTRAP__SERVERS=coordinator-server:9123
  #end
  jobmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    ports:
      - "8083:8081"
    entrypoint: ["/opt/flink/init_paimon.sh"]
    command: ["jobmanager"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
  taskmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    entrypoint: ["/opt/flink/init_paimon.sh"]
    command: ["taskmanager"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        taskmanager.numberOfTaskSlots: 10
        taskmanager.memory.process.size: 2048m
        taskmanager.memory.task.off-heap.size: 128m
  sql-client:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    entrypoint: ["/opt/flink/init_paimon.sh"]
    command: ["/opt/sql-client/sql-client"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        rest.address: jobmanager

volumes:
  rustfs-data:
```

该 Docker Compose 环境包含以下容器：

- **Fluss 集群**：一个 Fluss `CoordinatorServer`、一个 Fluss `TabletServer` 和一个 `ZooKeeper` 服务。
- **Fluss Gateway**：一个无状态 REST 服务，在本指南中用于建表和写入记录，监听在 `localhost:8080`。
- **Flink 集群**：一个 Flink `JobManager`、一个 Flink `TaskManager` 以及一个 Flink SQL 客户端容器，用于运行湖仓分层服务与查询结果。
- **RustFS**：兼容 S3 的存储系统，同时用作 Fluss 远程存储和 Paimon 的文件系统仓库（warehouse）。

> [!TIP]
>
> 本快速入门示例使用 [RustFS](https://github.com/rustfs/rustfs) 替代 S3；在生产环境中，建议将其配置为云对象存储文件系统。有关如何配置云文件系统，请参阅 [文件系统概览](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)。

4. 启动所有容器。

```shell
docker compose up -d
docker compose ps --status running --quiet \
  rustfs coordinator-server tablet-server zookeeper gateway jobmanager taskmanager | wc -l
```

第二条命令的预期输出为 `7`。如果输出结果小于 `7`，说明有常驻容器启动失败，请运行 `docker compose ps -a` 进行排查。

> [!NOTE]
>
> 上述计数排除了一次性任务 `rustfs-init` 和交互式服务 `sql-client`。执行 `docker compose up -d` 后，`sql-client` 服务由于未附加交互式终端可能会退出，这属于正常现象。稍后你会通过 `docker compose run --rm sql-client` 启动一个新的 SQL 客户端容器。

5. 等待 Gateway 可以正常连通 Fluss：

```shell
until curl -fsS \
  http://localhost:8080/v1/clusters/default/databases >/dev/null; do
  sleep 2
done
```

> [!NOTE]
>
> 后续所有涉及 `docker compose` 的命令均应在包含 `docker-compose.yml` 文件的工作目录中执行。

恭喜，环境已全部准备就绪！

## 通过 Gateway 创建启用数据湖集成的表

设置后续示例中使用的端点和资源名称：

```bash
GATEWAY_URL=http://localhost:8080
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

### 创建启用湖仓集成的表

在建表请求的 `configs` 中设置 `table.datalake.enabled` 和 `table.datalake.freshness`——这与 `lakehouse.md` 指南中在 Flink SQL 里通过 `WITH (...)` 设置的属性完全一致：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables" \
  -d '{
    "table_name": "orders",
    "columns": [
      {"name": "order_id", "data_type": {"type": "INTEGER"}, "nullable": false},
      {"name": "customer", "data_type": {"type": "STRING"}, "nullable": true},
      {"name": "amount_cents", "data_type": {"type": "BIGINT"}, "nullable": true},
      {"name": "status", "data_type": {"type": "STRING"}, "nullable": true}
    ],
    "primary_key": ["order_id"],
    "distribution": {"bucket_count": 1, "bucket_keys": ["order_id"]},
    "configs": {
      "table.datalake.enabled": "true",
      "table.datalake.freshness": "30s"
    }
  }'
```

> [!NOTE]
>
> `amount_cents` 以整型“分”为单位存储订单金额，以保持 HTTP 请求负载简洁。

### 写入记录

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/orders/records" \
  -d '{
    "entries": [
      {"id": "order-1", "upsert": {"order_id": 1, "customer": "Alice", "amount_cents": 4599, "status": "placed"}},
      {"id": "order-2", "upsert": {"order_id": 2, "customer": "Bob", "amount_cents": 12000, "status": "placed"}},
      {"id": "order-3", "upsert": {"order_id": 3, "customer": "Carol", "amount_cents": 750, "status": "placed"}}
    ]
  }'
```

> [!NOTE]
>
> 此处的 `amount_cents` 数值完全处于 JSON 数字的安全精度范围内。对于超出 JSON 数字精度（大于 2^53）的 `BIGINT` 或 `DECIMAL` 值，请改用十进制字符串传递，例如 `"amount_cents": "9999999999999999"`。

成功响应如下：

```json
{
  "row_count": 3,
  "success_count": 3,
  "error_count": 0,
  "successes": [{"id": "order-1"}, {"id": "order-2"}, {"id": "order-3"}],
  "failures": []
}
```

## 立即查询

打开 Flink SQL 客户端：

```shell
docker compose run --rm sql-client
```

创建 Fluss Catalog 并切换至该 Catalog：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'paimon.s3.access-key' = 'rustfsadmin',
    'paimon.s3.secret-key' = 'rustfsadmin'
);
```

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

**Flink SQL**

```sql
USE gateway_demo;
```

**Flink SQL**

```sql
SET 'sql-client.execution.result-mode' = 'tableau';
```

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'batch';
```

写入后即可立即查询该表，无需等待数据分层：

**Flink SQL**

```sql
SELECT order_id, customer, amount_cents, status FROM orders;
```

尽管 Paimon 尚未提交首个快照，查询结果已包含全部三条订单记录。联合读取（Union Read）会直接从 Fluss 获取最新数据行，并与已分层的数据自动合并：

```text
+----------+----------+---------------+---------+
| order_id | customer | amount_cents  | status  |
+----------+----------+---------------+---------+
|        1 |    Alice |          4599 | placed  |
|        2 |      Bob |         12000 | placed  |
|        3 |    Carol |           750 | placed  |
+----------+----------+---------------+---------+
```

## 启动湖仓分层服务

保持当前 SQL 客户端开启。打开另一个终端，进入包含 `docker-compose.yml` 的目录，以后台分离模式提交湖仓分层服务 Flink 作业：

```shell
docker compose exec jobmanager \
    /opt/flink/bin/flink run -d \
    /opt/flink/opt/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers coordinator-server:9123 \
    --datalake.format paimon \
    --datalake.paimon.metastore filesystem \
    --datalake.paimon.warehouse s3://fluss/paimon \
    --datalake.paimon.s3.endpoint http://rustfs:9000 \
    --datalake.paimon.s3.access.key rustfsadmin \
    --datalake.paimon.s3.secret.key rustfsadmin \
    --datalake.paimon.s3.path.style.access true
```

此时 [Flink Web UI](http://localhost:8083/) 中应显示一个正在运行的分层作业。

## 验证 Paimon 中的数据

返回刚才打开的 SQL 客户端。等待约 30 秒后，检查 Paimon 快照：

**Flink SQL**

```sql
SELECT snapshot_id, total_record_count
FROM orders$lake$snapshots
ORDER BY snapshot_id;
```

随后检查湖仓表中的行数：

**Flink SQL**

```sql
SELECT COUNT(*) AS lake_rows FROM orders$lake;
```

分层周期提交数据行后，该计数值将变为 `3`。

为了直观对比两种查询形式的差异，请在另一个终端中通过 Gateway 再写入一条记录。如果是在新打开的终端中，请重新设置之前使用的环境变量：

```bash
GATEWAY_URL=http://localhost:8080
CLUSTER=default
DATABASE=gateway_demo
```

然后继续执行写入：

```bash
curl -sS --fail-with-body -X POST \
  -H 'Content-Type: application/json' \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/orders/records" \
  -d '{"entries": [{"id": "order-4", "upsert": {"order_id": 4, "customer": "Dave", "amount_cents": 2200, "status": "placed"}}]}'
```

返回先前打开的 SQL 客户端并查询统一视图：

**Flink SQL**

```sql
SELECT order_id, customer, amount_cents, status
FROM orders
ORDER BY order_id;
```

`order_id = 4` 会立即出现。此时，仅查湖仓的视图预期仍只包含前三条订单，因为新记录尚未完成分层。等待约 30 秒让下一个分层周期完成，然后查询仅湖仓视图：

**Flink SQL**

```sql
SELECT order_id, customer, amount_cents, status
FROM orders$lake
ORDER BY order_id;
```

待分层服务提交新数据后，查询结果中便会包含 `order_id = 4`。

两种查询形式服务于不同场景：

| 查询 | 读取的数据 | 预期新鲜度 |
| --- | --- | --- |
| `SELECT ... FROM orders` | Fluss 热数据 + 最新 Paimon 快照 | 亚秒级 |
| `SELECT ... FROM orders$lake` | 仅 Paimon 数据 | 约 30 秒分层窗口 |

### 退出 SQL Client

**Flink SQL**

```sql
exit;
```

## 本快速入门演示了什么

应用程序仅向 Gateway 发送 HTTP 请求——无需消息队列或生产者、无需专用的 Flink 摄入作业、无需编写 Paimon 写入程序，也无需为流层和湖层分别维护表定义。湖仓分层服务虽然运行在 Flink 之上，但它是服务于所有启用湖仓集成的 Fluss 表的共享基础设施，而非需要应用团队自行编写或运维的业务代码。

## 预览版限制

- Gateway 1.0 预览版仅实现了 `trust` 安全模式——不执行调用方身份认证，也不终止 TLS。请勿在生产环境中直接暴露 `$GATEWAY_URL`，务必将其部署在具备身份认证与 TLS 终止能力的入口网关之后。
- Gateway 暂不支持记录读取、主键/前缀点查或日志扫描——这也是本指南通过 Flink SQL 读回数据的原因。
- 写入请求返回 HTTP 200 仍可能包含部分失败的记录；请务必同时检查响应体中的 `successes` 和 `failures`。

详见完整的 [Fluss Gateway 参考文档](https://fluss.apache.org/docs/next/gateway/)。

## 清理环境

退出 SQL 客户端后，通过 Gateway 删除表和数据库，然后停止并清理容器：

```bash
curl -sS --fail-with-body -X DELETE \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE/tables/orders"
curl -sS --fail-with-body -X DELETE \
  "$GATEWAY_URL/v1/clusters/$CLUSTER/databases/$DATABASE"
```

```shell
docker compose down -v
```

## 了解更多

现在你已经跑通了 Fluss Gateway 与实时湖仓的完整流程，可以进一步查阅 [Fluss Gateway 参考文档](https://fluss.apache.org/docs/next/gateway/) 了解完整 REST API，或阅读 [Lakestream 快速入门](https://fluss.apache.org/docs/quickstart/lakehouse/) 了解等价的全 Flink SQL 工作流。
