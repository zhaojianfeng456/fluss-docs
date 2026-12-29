<!-- Source: https://fluss.apache.org/docs/install-deploy/deploying-local-cluster/ -->

# 部署本地集群

> [!WARNING]
>
> **此配置仅将 Fluss 部署在单台机器上。**
> 默认情况下，本地集群端点**仅支持本地访问**（例如通过 `localhost`）。如需允许外部访问本地集群，请在 `server.yaml` 的 `bind.listeners` 字段中配置该机器可被外部访问的主机名或 IP 地址。设置该项后，包括 TabletServer 在内的所有服务都会绑定到该地址，使其端口可供远程客户端访问。
> 如果你需要完全控制网络暴露范围，或者计划在多台机器上部署 Fluss，请参阅 [部署分布式集群](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/) 指南。该指南说明了如何为每个 `CoordinatorServer` 和 `TabletServer` 显式配置可外部访问的主机名和端口。

本页介绍如何为 Fluss 部署*本地集群*（位于单台机器上，但运行在各自独立的进程中）。

## 环境要求

Fluss 可运行在所有*类 UNIX 环境*上，例如 **Linux**、**Mac OS X**。在开始搭建系统之前，请确保你的测试机器已安装以下软件：

- **Java 11** 或更高版本（不支持 Java 8；**强烈推荐使用 Java 17 或更高版本**以获得更好的性能）

如果你的环境不满足这些软件要求，请先进行安装或升级。

### `JAVA_HOME` 配置

Fluss 要求测试机器上已设置 `JAVA_HOME` 环境变量，并指向你的 Java 安装目录。

## 安装 Fluss

前往 [下载页面](https://fluss.apache.org/downloads/) 下载最新的 Fluss 发行版。请确保选择**与你的 Java 版本匹配**的 Fluss 安装包。下载最新发行版后，将其解压：

```shell
tar -xzf fluss-1.0.0-bin.tgz
cd fluss-1.0.0/
```

## 启动 Fluss 本地集群

运行以下命令启动 Fluss 本地集群：

```shell
./bin/local-cluster.sh start
```

执行完成后，Fluss 本地集群即已启动。

## 与 Fluss 交互

Fluss 本地集群启动后，你可以使用 **Fluss Client**（目前仅支持 Flink SQL Client）与 Fluss 进行交互。以下小节将演示如何使用 Flink SQL Client 与 Fluss 交互。

### Flink SQL Client

使用 Flink SQL Client 与 Fluss 交互。

#### 准备工作

你可以参考 [Flink 环境准备](https://fluss.apache.org/docs/engine-flink/getting-started/#preparation-when-using-flink-sql-client) 启动一个 Flink Standalone 集群。

**注意**：请确保已将 [Fluss Flink connector JAR](https://fluss.apache.org/docs/engine-flink/getting-started/#dependencies) 复制到 Flink 安装目录的 `lib` 目录下。

#### 添加 Catalog

在 Flink SQL Client 中执行以下语句，创建并命名一个 Catalog：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
  'type' = 'fluss',
  'bootstrap.servers' = 'localhost:9123'
);
```

#### 使用 Fluss 进行更多操作

创建 Catalog 后，你可以使用 Flink SQL Client 对 Fluss 执行更多操作，例如建表、插入数据、查询数据等。更多详情请参阅 [Flink 快速入门](https://fluss.apache.org/docs/engine-flink/getting-started/)。
