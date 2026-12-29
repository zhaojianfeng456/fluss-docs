<!-- Source: https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/ -->

# 部署分布式集群

本页介绍如何在物理机上为 Fluss 部署*分布式集群*。

## 环境要求

### 硬件要求

Fluss 可运行在所有*类 UNIX 环境*上，例如 **Linux**、**Mac OS X**。要构建分布式集群，你至少需要两台节点。本文档提供了一个在四台节点上部署分布式集群的简单示例。

### 软件要求

在开始搭建系统之前，请确保集群中的**每个节点**都安装了 **Java 11** 或更高版本。由于官方发布的二进制包基于 Java 11 编译，因此不支持 Java 8。虽然 Fluss 可以在 Java 11 上运行，但**强烈推荐使用 Java 17 或更高版本**以获得更好的性能。

此外，你还需要一个正在运行的 3.6.0 或更高版本的 **ZooKeeper** 集群。我们不建议使用低于 3.6.0 版本的 ZooKeeper。有关如何部署分布式 ZooKeeper 集群的更多信息，请参阅 [Running Replicated ZooKeeper](https://zookeeper.apache.org/doc/r3.6.0/zookeeperStarted.html#sc_RunningReplicatedZooKeeper)。

如果你的集群不满足这些软件要求，请先进行安装或升级。

### `JAVA_HOME` 配置

Fluss 要求在所有节点上设置 `JAVA_HOME` 环境变量，并指向你的 Java 安装目录。

## 安装 Fluss

本节将介绍如何在四台机器上搭建一个包含一个 CoordinatorServer 和多个 TabletServer 的 Fluss 集群。假设你在 `192.168.10/24` 子网中有四台节点，IP 地址分配如下：

- Node0：`192.168.10.100`
- Node1：`192.168.10.101`
- Node2：`192.168.10.102`
- Node3：`192.168.10.103`

Node0 将部署一个 CoordinatorServer 实例；Node1、Node2 和 Node3 将分别部署一个 TabletServer 实例。

### 准备工作

1. 确保已部署 ZooKeeper。这里假设 ZooKeeper 监听在 `192.168.10.199:2181`。
2. 下载 Fluss

前往 [下载页面](https://fluss.apache.org/downloads/) 下载最新的 Fluss 发行版。下载完成后，将压缩包复制到所有节点并解压：

```shell
tar -xzf fluss-1.0.0-bin.tgz
cd fluss-1.0.0/
```

### 配置 Fluss

解压归档文件后，你需要为分布式部署配置 Fluss。我们将使用*默认配置文件*（`conf/server.yaml`）来配置 Fluss。请按如下方式修改每个节点上的 `server.yaml`。

**Node0**

**server.yaml**

```yaml
# coordinator server
bind.listeners: FLUSS://192.168.10.100:9123

zookeeper.address: 192.168.10.199:2181
zookeeper.path.root: /fluss

# 在分布式模式下运行时，请务必指向远程路径——
# 例如 OSS 使用 oss://bucket/path，HDFS 使用 hdfs://namenode:port/path。
# 否则查询会因 “No such file or directory” 错误而失败。
remote.data.dir: hdfs://namenode:port/tmp/fluss-remote-data
```

**Node1**

**server.yaml**

```yaml
# tablet server
bind.listeners: FLUSS://192.168.10.101:9123 # 或者将端口设为 0 以分配随机端口
tablet-server.id: 1

zookeeper.address: 192.168.10.199:2181
zookeeper.path.root: /fluss

# 在分布式模式下运行时，请务必指向远程路径——
# 例如 OSS 使用 oss://bucket/path，HDFS 使用 hdfs://namenode:port/path。
# 否则查询会因 “No such file or directory” 错误而失败。
remote.data.dir: hdfs://namenode:port/tmp/fluss-remote-data
```

**Node2**

**server.yaml**

```yaml
# tablet server
bind.listeners: FLUSS://192.168.10.102:9123 # 或者将端口设为 0 以分配随机端口
tablet-server.id: 2

zookeeper.address: 192.168.10.199:2181
zookeeper.path.root: /fluss

# 在分布式模式下运行时，请务必指向远程路径——
# 例如 OSS 使用 oss://bucket/path，HDFS 使用 hdfs://namenode:port/path。
# 否则查询会因 “No such file or directory” 错误而失败。
remote.data.dir: hdfs://namenode:port/tmp/fluss-remote-data
```

**Node3**

**server.yaml**

```yaml
# tablet server
bind.listeners: FLUSS://192.168.10.103:9123 # 或者将端口设为 0 以分配随机端口
tablet-server.id: 3

zookeeper.address: 192.168.10.199:2181
zookeeper.path.root: /fluss

# 在分布式模式下运行时，请务必指向远程路径——
# 例如 OSS 使用 oss://bucket/path，HDFS 使用 hdfs://namenode:port/path。
# 否则查询会因 “No such file or directory” 错误而失败。
remote.data.dir: hdfs://namenode:port/tmp/fluss-remote-data
```

> [!NOTE]
>
> - `tablet-server.id` 是 TabletServer 的唯一 ID。如果你有多个 TabletServer，应为每个 TabletServer 设置不同的 ID。
> - 在本示例中，我们仅设置了必需的配置项。有关其他配置项的更多详情，请参阅 [配置](https://fluss.apache.org/docs/maintenance/configuration/)。

### 启动 Fluss

要部署分布式 Fluss 集群，应先在 **Node0** 上启动一个 CoordinatorServer 实例，然后再分别在 **Node1**、**Node2** 和 **Node3** 上启动 TabletServer 实例。

**CoordinatorServer**

在 **Node0** 上按如下方式启动 CoordinatorServer：

```shell
./bin/coordinator-server.sh start
```

**TabletServer**

在 **Node1**、**Node2** 和 **Node3** 上按如下方式启动 TabletServer：

```shell
./bin/tablet-server.sh start
```

完成上述步骤后，你就成功部署了一个分布式 Fluss 集群。

## Fluss CoordinatorServer 高可用（HA）部署

默认情况下，上述分布式集群示例仅在 Node0 上部署了单个 CoordinatorServer，这对管理操作（例如创建数据库/表）而言存在单点故障。Fluss 基于 ZooKeeper Leader 选举机制内置了对 CoordinatorServer 高可用（HA）的支持，无需额外配置选项。

### 工作原理

当多个 CoordinatorServer 实例指向同一个 ZooKeeper 集群时，它们会参与 Leader 选举。其中有且仅有一个实例会被选举为 **leader** 并提供完整的协调服务；其余实例作为 **standby** 运行。如果 Leader 发生故障，某个 Standby 实例会被提升为新的 Leader，并递增 coordinator epoch 以隔离（fence off）旧的 Leader。

> [!NOTE]
>
> 在故障转移期间，管理操作（例如创建/删除表）会暂时不可用。如果没有 TabletServer 发生故障，数据读写不受影响。选举新 Leader 的耗时上限取决于 `zookeeper.client.session-timeout`（默认为 60 秒）。

### 配置 CoordinatorServer HA

要启用 HA，只需在不同节点上启动至少两个 CoordinatorServer 实例，且全部配置相同的 `zookeeper.address` 和 `zookeeper.path.root`。除分布式部署本身所需的配置外，无需添加任何额外配置项。

在上述四节点示例的基础上，我们在新节点上添加第二个 CoordinatorServer：

**Node4**

**server.yaml**

```yaml
# coordinator server
bind.listeners: FLUSS://192.168.10.104:9123

zookeeper.address: 192.168.10.199:2181
zookeeper.path.root: /fluss

# 在分布式模式下运行时，请务必指向远程路径——
# 例如 OSS 使用 oss://bucket/path，HDFS 使用 hdfs://namenode:port/path。
# 否则查询会因 “No such file or directory” 错误而失败。
remote.data.dir: hdfs://namenode:port/tmp/fluss-remote-data
```

### 启动 CoordinatorServer HA

要部署启用 CoordinatorServer HA 的 Fluss 集群，请先在 **Node0** 上启动一个 CoordinatorServer 实例，然后在 **Node4** 上启动第二个 CoordinatorServer 实例。

**CoordinatorServer**

在 **Node0** 和 **Node4** 上按如下方式启动 CoordinatorServer：

```shell
./bin/coordinator-server.sh start
```

完成上述步骤后，你就成功部署了一个启用 CoordinatorServer HA 的分布式 Fluss 集群。

## 与 Fluss 交互

Fluss 集群启动后，你可以使用 **Fluss Client**（例如 Flink SQL Client）与 Fluss 进行交互。以下小节将演示如何使用 Flink SQL Client 与 Fluss 交互。

### Flink SQL Client

使用 Flink SQL Client 与 Fluss 交互。

#### 准备工作

你可以参考 [Flink 环境准备](https://fluss.apache.org/docs/engine-flink/getting-started/#preparation-when-using-flink-sql-client) 启动一个 Flink Standalone 集群。

**注意**：请确保已将 [Fluss Flink connector JAR](https://fluss.apache.org/docs/engine-flink/getting-started/#dependencies) 复制到 Flink 安装目录的 `lib` 目录下。

#### 添加 Catalog

在 Flink SQL Client 中执行以下语句，创建并命名一个 Catalog：

- 单个 CoordinatorServer：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
  'type' = 'fluss',
  'bootstrap.servers' = '192.168.10.100:9123'
);
```

- CoordinatorServer HA：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
  'type' = 'fluss',
  'bootstrap.servers' = '192.168.10.100:9123,192.168.10.104:9123'
);
```

#### 使用 Fluss 进行更多操作

创建 Catalog 后，你可以使用 Flink SQL Client 对 Fluss 执行更多操作，例如建表、插入数据、查询数据等。更多详情请参阅 [Flink 快速入门](https://fluss.apache.org/docs/engine-flink/getting-started/)。
