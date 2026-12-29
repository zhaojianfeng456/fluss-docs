<!-- Source: https://fluss.apache.org/docs/install-deploy/deploying-with-docker/ -->

# 使用 Docker 部署

本指南介绍如何使用 Docker 运行 Fluss 集群。我们将介绍 [Docker 环境的前置条件](#前置条件)，以及如何使用 [`docker run` 命令](#使用-docker-部署) 或 [`docker compose` 文件](#使用-docker-compose-部署) 快速创建 Fluss 集群。

## 前置条件

**硬件**

推荐配置：4 核 CPU，16GB 内存。

**软件**

Docker 以及 Docker Compose 插件。所有命令均在 Docker 27.4.0 和 Docker Compose v2.30.3 环境下测试通过。

## 使用 Docker 部署

以下简要介绍如何使用 `docker run` 命令快速创建一个完整的 Fluss 测试集群。

### 创建共享 tmpfs 卷

创建一个共享 tmpfs 卷：

```bash
docker volume create shared-tmpfs
```

### 创建网络

在 Docker 中创建一个隔离的 bridge 网络：

```bash
docker network create fluss-demo
```

### 启动 ZooKeeper

以守护进程模式启动 ZooKeeper。这是一个单节点 ZooKeeper 部署。ZooKeeper 是 Fluss 的中心元数据存储，在生产环境中应采用多副本集群部署。更多信息请参阅 [Running zookeeper cluster](https://zookeeper.apache.org/doc/r3.6.0/zookeeperStarted.html#sc_RunningReplicatedZooKeeper)。

```bash
docker run \
    --name zookeeper \
    --network=fluss-demo \
    --restart always \
    -p 2181:2181 \
    -d zookeeper:3.9.2
```

### 启动 Fluss CoordinatorServer

你可以根据需要启动一个或多个 CoordinatorServer。对于生产环境，请确保部署多个 CoordinatorServer 以实现高可用（HA）。

#### 启动单个 CoordinatorServer

如果仅用于简单测试，可以只以守护进程模式启动一个 CoordinatorServer 并连接到 ZooKeeper。命令如下：

```bash
docker run \
    --name coordinator-server \
    --network=fluss-demo \
    --env FLUSS_PROPERTIES="zookeeper.address: zookeeper:2181
bind.listeners: INTERNAL://coordinator-server:0, CLIENT://coordinator-server:9123
advertised.listeners: CLIENT://localhost:9123
internal.listener.name: INTERNAL
" \
    -p 9123:9123 \
    -d apache/fluss:1.0.0 coordinatorServer
```

#### 启动 CoordinatorServer HA

要启用 CoordinatorServer HA，请以守护进程模式启动第二个 CoordinatorServer 并连接到同一个 ZooKeeper。这些 CoordinatorServer 会通过 ZooKeeper 参与 Leader 选举：有且仅有一个会被选举为 Leader，另一个则作为 Standby 运行。命令如下：

```bash
docker run \
    --name coordinator-server-1 \
    --network=fluss-demo \
    --env FLUSS_PROPERTIES="zookeeper.address: zookeeper:2181
bind.listeners: INTERNAL://coordinator-server-1:0, CLIENT://coordinator-server-1:9123
advertised.listeners: CLIENT://localhost:9127
internal.listener.name: INTERNAL
" \
    -p 9127:9123 \
    -d apache/fluss:1.0.0 coordinatorServer
```

启用 CoordinatorServer HA 时，请在 `bootstrap.servers` 中列出所有 CoordinatorServer 实例的地址，以便在某个 Coordinator 宕机时客户端仍能连接到存活的节点，例如 `'bootstrap.servers' = 'localhost:9123,localhost:9127'`。

### 启动 Fluss TabletServer

你可以根据需要启动一个或多个 TabletServer。对于生产环境，请确保部署多个 TabletServer。

#### 启动单个 TabletServer

如果仅用于简单测试，可以只以守护进程模式启动一个 TabletServer 并连接到 ZooKeeper。命令如下：

```bash
docker run \
    --name tablet-server \
    --network=fluss-demo \
    --env FLUSS_PROPERTIES="zookeeper.address: zookeeper:2181
bind.listeners: INTERNAL://tablet-server:0, CLIENT://tablet-server:9123
advertised.listeners: CLIENT://localhost:9124
internal.listener.name: INTERNAL
tablet-server.id: 0
kv.snapshot.interval: 0s
data.dir: /tmp/fluss/data
remote.data.dir: /tmp/fluss/remote-data" \
    -p 9124:9123 \
    --volume shared-tmpfs:/tmp/fluss \
    -d apache/fluss:1.0.0 tabletServer
```

#### 启动多个 TabletServer

在生产环境中，你需要启动多个 Fluss TabletServer 节点。下面我们以守护进程模式启动 3 个 Fluss TabletServer 节点并连接到 ZooKeeper。命令如下：

1. 启动 tablet-server-0

```bash
docker run \
    --name tablet-server-0 \
    --network=fluss-demo \
    --env FLUSS_PROPERTIES="zookeeper.address: zookeeper:2181
bind.listeners: INTERNAL://tablet-server-0:0, CLIENT://tablet-server-0:9123
advertised.listeners: CLIENT://localhost:9124
internal.listener.name: INTERNAL
tablet-server.id: 0
kv.snapshot.interval: 0s
data.dir: /tmp/fluss/data/tablet-server-0
remote.data.dir: /tmp/fluss/remote-data" \
    -p 9124:9123 \
    --volume shared-tmpfs:/tmp/fluss \
    -d apache/fluss:1.0.0 tabletServer
```

2. 启动 tablet-server-1

```bash
docker run \
    --name tablet-server-1 \
    --network=fluss-demo \
    --env FLUSS_PROPERTIES="zookeeper.address: zookeeper:2181
bind.listeners: INTERNAL://tablet-server-1:0, CLIENT://tablet-server-1:9123
advertised.listeners: CLIENT://localhost:9125
internal.listener.name: INTERNAL
tablet-server.id: 1
kv.snapshot.interval: 0s
data.dir: /tmp/fluss/data/tablet-server-1
remote.data.dir: /tmp/fluss/remote-data" \
    -p 9125:9123 \
    --volume shared-tmpfs:/tmp/fluss \
    -d apache/fluss:1.0.0 tabletServer
```

3. 启动 tablet-server-2

```bash
docker run \
    --name tablet-server-2 \
    --network=fluss-demo \
    --env FLUSS_PROPERTIES="zookeeper.address: zookeeper:2181
bind.listeners: INTERNAL://tablet-server-2:0, CLIENT://tablet-server-2:9123
advertised.listeners: CLIENT://localhost:9126
internal.listener.name: INTERNAL
tablet-server.id: 2
kv.snapshot.interval: 0s
data.dir: /tmp/fluss/data/tablet-server-2
remote.data.dir: /tmp/fluss/remote-data" \
    -p 9126:9123 \
    --volume shared-tmpfs:/tmp/fluss \
    -d apache/fluss:1.0.0 tabletServer
```

现在所有 Fluss 相关组件都已运行。

运行以下命令检查 Fluss 集群状态：

```bash
docker container ls -a
```

## 使用 Docker Compose 部署

以下简要介绍如何使用 `docker compose up -d` 命令以后台模式快速创建一个完整的 Fluss 测试集群。

### 创建 docker-compose.yml 文件

#### 使用单个 TabletServer 启动 Fluss 集群的 Compose 文件

你可以使用以下 `docker-compose.yml` 文件启动一个包含 1 个 `CoordinatorServer` 和 1 个 `TabletServer` 的 Fluss 集群。

```yaml
services:
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      - zookeeper
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://coordinator-server:0, CLIENT://coordinator-server:9123
        advertised.listeners: CLIENT://localhost:9123
        internal.listener.name: INTERNAL
        remote.data.dir: /tmp/fluss/remote-data
    ports:
      - "9123:9123"
  tablet-server:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://tablet-server:0, CLIENT://tablet-server:9123
        advertised.listeners: CLIENT://localhost:9124
        internal.listener.name: INTERNAL
        tablet-server.id: 0
        kv.snapshot.interval: 0s
        data.dir: /tmp/fluss/data
        remote.data.dir: /tmp/fluss/remote-data
    ports:
        - "9124:9123"
    volumes:
      - shared-tmpfs:/tmp/fluss
  zookeeper:
    restart: always
    image: zookeeper:3.9.2

volumes:
  shared-tmpfs:
    driver: local
    driver_opts:
      type: "tmpfs"
      device: "tmpfs"
```

#### 使用多个 CoordinatorServer 和 TabletServer 启动 Fluss 集群的 Compose 文件

你可以使用以下 `docker-compose.yml` 文件启动一个包含 2 个 `CoordinatorServer`（HA）和 3 个 `TabletServer` 的 Fluss 集群。

```yaml
services:
  coordinator-server-0:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      - zookeeper
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://coordinator-server-0:0, CLIENT://coordinator-server-0:9123
        advertised.listeners: CLIENT://localhost:9123
        internal.listener.name: INTERNAL
        remote.data.dir: /tmp/fluss/remote-data
    ports:
      - "9123:9123"
  coordinator-server-1:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      - zookeeper
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://coordinator-server-1:0, CLIENT://coordinator-server-1:9123
        advertised.listeners: CLIENT://localhost:9127
        internal.listener.name: INTERNAL
        remote.data.dir: /tmp/fluss/remote-data
    ports:
      - "9127:9123"
  tablet-server-0:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server-0
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://tablet-server-0:0, CLIENT://tablet-server-0:9123
        advertised.listeners: CLIENT://localhost:9124
        internal.listener.name: INTERNAL
        tablet-server.id: 0
        kv.snapshot.interval: 0s
        data.dir: /tmp/fluss/data/tablet-server-0
        remote.data.dir: /tmp/fluss/remote-data
    ports:
      - "9124:9123"
    volumes:
      - shared-tmpfs:/tmp/fluss
  tablet-server-1:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server-0
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://tablet-server-1:0, CLIENT://tablet-server-1:9123
        advertised.listeners: CLIENT://localhost:9125
        internal.listener.name: INTERNAL
        tablet-server.id: 1
        kv.snapshot.interval: 0s
        data.dir: /tmp/fluss/data/tablet-server-1
        remote.data.dir: /tmp/fluss/remote-data
    ports:
      - "9125:9123"
    volumes:
      - shared-tmpfs:/tmp/fluss
  tablet-server-2:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server-0
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://tablet-server-2:0, CLIENT://tablet-server-2:9123
        advertised.listeners: CLIENT://localhost:9126
        internal.listener.name: INTERNAL
        tablet-server.id: 2
        kv.snapshot.interval: 0s
        data.dir: /tmp/fluss/data/tablet-server-2
        remote.data.dir: /tmp/fluss/remote-data
    ports:
      - "9126:9123"
    volumes:
      - shared-tmpfs:/tmp/fluss
  zookeeper:
    restart: always
    image: zookeeper:3.9.2

volumes:
  shared-tmpfs:
    driver: local
    driver_opts:
      type: "tmpfs"
      device: "tmpfs"
```

### 启动组件

保存 `docker-compose.yml` 文件，并在同一目录下执行 `docker compose up -d` 命令创建集群。

运行以下命令检查容器状态：

```bash
docker container ls -a
```

## 与 Fluss 交互

Fluss 集群启动后，你可以使用 **Fluss Client**（例如 Flink SQL Client）与 Fluss 进行交互。以下小节将演示如何构建 Flink 集群并使用 **Flink SQL Client** 与 Fluss 交互。

#### 启动 Flink 集群

你可以参考 [Flink 环境准备](https://fluss.apache.org/docs/engine-flink/getting-started/#preparation-when-using-flink-sql-client) 启动一个 Flink Standalone 集群。

**注意**：请确保已将 [Fluss Flink connector JAR](https://fluss.apache.org/docs/engine-flink/getting-started/#dependencies) 复制到 Flink 安装目录的 `lib` 目录下。

```shell
bin/start-cluster.sh 
```

### 进入 SQL Client

使用以下命令进入 Flink SQL CLI：

```shell
bin/sql-client.sh
```

### 创建 Fluss Catalog

使用以下 SQL 创建 Fluss Catalog：

- 单个 CoordinatorServer：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'localhost:9123'
);
```

- CoordinatorServer HA：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
  'type' = 'fluss',
  'bootstrap.servers' = 'localhost:9123,localhost:9127'
);
```

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

### 使用 Fluss 进行更多操作

创建 Catalog 后，你可以使用 Flink SQL Client 对 Fluss 执行更多操作，例如建表、插入数据、查询数据等。更多详情请参阅 [Flink 快速入门](https://fluss.apache.org/docs/engine-flink/getting-started/)。
