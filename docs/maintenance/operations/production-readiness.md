<!-- Source: https://fluss.apache.org/docs/maintenance/operations/production-readiness/ -->

# 生产就绪检查清单

本检查清单概述了在生产环境中运行 Fluss 的部署与配置建议。

## ZooKeeper

Fluss 使用 ZooKeeper 作为中心元数据存储，并用于集群协调与配置管理。在生产环境中，建议使用 ZooKeeper 3.8 或更高版本。请从 [ZooKeeper 官方下载页面](https://zookeeper.apache.org/releases/)获取受支持发行线的最新补丁版本。请按照所选版本的官方[部署](https://zookeeper.apache.org/doc/current/zookeeperAdmin.html#sc_deployment)和[配置](https://zookeeper.apache.org/doc/current/zookeeperAdmin.html#sc_configuration)文档进行部署，然后应用以下 Fluss 建议配置。

### 部署

- **集群规模与分布：** 单节点仅适用于开发和测试环境。在生产环境中，请使用 3、5 或 7 个投票节点，以分别容忍 1、2 或 3 个节点故障。将节点分布在不同的物理主机和故障域中，确保单点故障不会导致集群多数节点不可用。
- **资源配置：** 使用专用的 Linux 主机或虚拟机。建议以每节点 1 vCPU 和 4 GB 内存作为起步配置，并根据元数据规模和预期负载进行调整。
- **存储配置：** 使用与操作系统盘分离的持久化数据卷。将事务日志（transaction logs）放置在独立于快照（snapshots）的专用磁盘上，以免快照写入延迟事务日志的写入。

### 配置

以下是部署 Fluss 时的推荐配置。

#### ZooKeeper 配置（zoo.cfg）

以下示例展示了三节点 ZooKeeper 集群的推荐配置。请根据实际部署情况调整服务器列表。将 `<snapshot-volume>` 和 `<transaction-log-volume>` 替换为你的持久化卷挂载路径，并确保在启动 ZooKeeper 前已正确挂载这些卷。安装及各服务器的 `myid` 文件配置请参考[官方部署指南](https://zookeeper.apache.org/doc/current/zookeeperAdmin.html#sc_deployment)。

**conf/zoo.cfg**

```text
tickTime=2000
initLimit=20
syncLimit=10

# Replace the placeholders with your persistent volume mount paths.
dataDir=<snapshot-volume>/zookeeper/data
dataLogDir=<transaction-log-volume>/zookeeper/log
clientPort=2181

4lw.commands.whitelist=srvr,stat,ruok,mntr,conf,isro

autopurge.snapRetainCount=3
autopurge.purgeInterval=1

server.1=zk1.example.com:2888:3888
server.2=zk2.example.com:2888:3888
server.3=zk3.example.com:2888:3888
```

| 配置项 | 描述 |
| --- | --- |
| `tickTime` | 心跳和超时的基本时间单位（毫秒）；本例中 `2000 ms = 2 s`。 |
| `initLimit` | 允许 Follower 连接并与 Leader 完成初始同步的时间（以 tick 为单位）；本例中 `20 × tickTime = 40 s`。 |
| `syncLimit` | 允许 Follower 与 Leader 持续同步的时间（以 tick 为单位）；本例中 `10 × tickTime = 20 s`。超过此限制的 Follower 将被断开。 |
| `dataDir` | 存储快照文件；若未设置 `dataLogDir`，也存储事务日志。请使用已挂载快照卷上的目录。 |
| `dataLogDir` | 存储事务日志。请使用专用事务日志卷上的目录。 |
| `clientPort` | 接受客户端连接的端口。 |
| `4lw.commands.whitelist` | 启用的四字命令白名单。设置为 `*` 会启用所有命令（包括 `wchc` 和 `wchp`），在存在大量 Watch 时可能开销较高。 |
| `autopurge.snapRetainCount` | 保留用于恢复的快照及相应日志的数量；最小为 3。请根据保留需求调整。 |
| `autopurge.purgeInterval` | 自动清理任务的执行间隔（小时）；`1` 表示每小时执行一次清理。请根据清理需求调整。清理操作会删除旧的磁盘快照和事务日志，但不会裁剪 znode 内部的数据。 |
| `server.N` | 按服务器 ID 标识的集群成员，依次配置仲裁端口（quorum port）和 Leader 选举端口（本例中为 `2888` 和 `3888`）。所有服务器上应使用相同的成员列表。 |

#### JVM 配置（java.env）

官方的 `zkServer.sh` 脚本会加载 `conf/java.env`，请按如下方式在其中添加 JVM 参数。其他部署方式需通过各自的服务器 JVM 参数配置来传入该选项。

**conf/java.env**

```bash
SERVER_JVMFLAGS="$SERVER_JVMFLAGS -Djute.maxbuffer=104857600"
```

| 配置项 | 描述 |
| --- | --- |
| `jute.maxbuffer` | 单个 znode 的最大数据大小（字节）；本例中 `104857600 bytes = 100 MiB`。 |

> [!IMPORTANT]
>
> Fluss 元数据可能会超过 ZooKeeper 默认的约 1 MiB 单 znode 大小限制，因此需要调大 znode 大小限制。Fluss 已通过 [zookeeper.client.max-buffer-size](https://fluss.apache.org/docs/maintenance/configuration/#zookeeper) 将客户端默认限制提高至 100 MiB。因此，ZooKeeper 服务端也应配置 `jute.maxbuffer=104857600`（100 MiB）以匹配客户端限制。
