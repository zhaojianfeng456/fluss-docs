<!-- Source: https://fluss.apache.org/docs/install-deploy/overview/ -->

# 概览

下面我们将概述 Fluss 集群的核心组件，详细介绍它们的功能与实现方式。此外，我们还将介绍 Fluss 提供的多种部署方式。

## 概览与参考架构

下图展示了 Fluss 集群的各个构建模块：

![Deployment Overview](https://fluss.apache.org/assets/images/deployment_overview_light-177036174e9f9a97d63101a9c76dbf0d.png)![Deployment Overview](https://fluss.apache.org/assets/images/deployment_overview-6be180068dd0f094e1cae6fde247ec89.png)

部署 Fluss 时，每个构建模块通常都有多个可选方案。我们在图下的表格中列出了这些选项。

| 组件 | 用途 | 实现方式 |
| --- | --- | --- |
| Fluss Client | Fluss Client 是用户与 Fluss 集群交互的入口，负责管理 Fluss 集群，例如：• 管理操作：如创建或删除数据库/表等 • 表操作：如写入、读取、删除数据 | • [Flink Connector](https://fluss.apache.org/docs/engine-flink/getting-started/) |
| CoordinatorServer | CoordinatorServer 是 Fluss 中心协调组件的名称，负责：• 管理 TabletServer • 管理元数据 • 协调整个集群，例如数据重平衡、在 TabletServer 宕机时恢复数据 | • [本地集群](https://fluss.apache.org/docs/install-deploy/deploying-local-cluster/) • [分布式集群](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/) • [Docker run / Docker Compose](https://fluss.apache.org/docs/install-deploy/deploying-with-docker/) |
| TabletServer | TabletServer 是实际管理和存储数据的节点。 |  |
| Gateway（可选，预览版） | Fluss Gateway 是位于一个或多个 Fluss 集群前端的无状态 REST 服务，用于通过纯 HTTP 进行元数据管理、DDL 操作以及感知 Schema 的批量写入。 | • [部署 Fluss Gateway](https://fluss.apache.org/docs/install-deploy/deploying-gateway/) |
| **外部组件** |  |  |
| ZooKeeper | > [!WARNING] > > 为简化部署，ZooKeeper 将在不久的将来被移除。更多详情请查看 [Roadmap](https://fluss.apache.org/roadmap/)。Fluss 利用 ZooKeeper 在所有运行中的 CoordinatorServer 实例之间进行分布式协调以及元数据管理。 | • [ZooKeeper](https://zookeeper.apache.org/) |
| 远程存储（可选） | Fluss 使用文件系统作为远程存储，用于存放主键表的 Snapshot 以及日志表的分层日志段（tiered log segments）。 | [HDFS](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/hdfs/)[阿里云 OSS](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/oss/)[Amazon S3](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/s3/) |
| Lakehouse 存储（可选） | Fluss 的 DataLake 分层服务会持续将 Fluss 的 Arrow 文件压缩为开放湖格式的 Parquet/ORC 文件。Lakehouse 存储中的数据既可以由 Fluss 客户端以联合读取 (Union Read) 的方式读取，也可以由 Flink、Spark、StarRocks、Trino 等查询引擎直接访问。 | [Paimon](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/)[Iceberg](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/)[Hudi](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/hudi/)[Lance](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/lance/) |
| 指标存储（可选） | CoordinatorServer/TabletServer 会上报内部指标，Fluss 客户端（例如 Flink 作业中的 Connector）也可以额外上报客户端特定的指标。 | [JMX](https://fluss.apache.org/docs/maintenance/observability/metric-reporters/#jmx)[Prometheus](https://fluss.apache.org/docs/maintenance/observability/metric-reporters/#prometheus)[PrometheusPushGateway](https://fluss.apache.org/docs/maintenance/observability/metric-reporters/#prometheuspushgateway)[InfluxDB](https://fluss.apache.org/docs/maintenance/observability/metric-reporters/#influxdb) |

## 如何部署 Fluss

Fluss 支持三种不同的部署方式：

- [本地集群](https://fluss.apache.org/docs/install-deploy/deploying-local-cluster/)
- [分布式集群](https://fluss.apache.org/docs/install-deploy/deploying-distributed-cluster/)
- [Docker run / Docker Compose](https://fluss.apache.org/docs/install-deploy/deploying-with-docker/)

你还可以选择在集群前端部署无状态的 [Fluss Gateway](https://fluss.apache.org/docs/install-deploy/deploying-gateway/)，以通过 REST 提供元数据、DDL 和批量写入服务。

**注意**：

- 本地集群仅用于测试目的。
