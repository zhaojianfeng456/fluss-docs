<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/lakekeeper/ -->

# Lakekeeper

## 简介

[Lakekeeper](https://lakekeeper.io/) 是一个采用 Apache 许可证、使用 Rust 编写的 Iceberg REST Catalog。它提供符合标准的 [Iceberg REST Catalog](https://iceberg.apache.org/concepts/catalog/#decoupling-using-the-rest-catalog) 接口，使分层存储的 Iceberg 表能够被任何兼容 Iceberg 的引擎发现和查询。

本指南介绍如何配置 Fluss 以使用 Lakekeeper 作为其 Iceberg Catalog。有关 Iceberg 集成的常规详细信息（表映射、数据类型、限制），请参阅 [Iceberg](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/)。

## 使用 Docker Compose 快速开始

在 [Lakekeeper 示例](https://github.com/lakekeeper/lakekeeper/tree/main/examples/fluss) 目录中提供了一个完整的 Docker Compose 示例，包含 Fluss、分层服务和 Lakekeeper。该示例演示了建表、数据摄取、分层存储以及通过 REST Catalog 使用 DuckDB 进行查询。

## 工作原理

当 Fluss 配置 Lakekeeper 作为其 Iceberg REST Catalog 时：

1. Fluss 通过 Lakekeeper 的 REST API 创建和管理 Iceberg 表元数据
2. [分层服务](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/#starting-the-tiering-service)将数据写入对象存储，并通过 Lakekeeper 提交快照（Snapshot）
3. 任何兼容 Iceberg 的引擎（Flink、Spark、Trino、StarRocks 等）都可以通过 Lakekeeper 发现并查询分层表

## 前置条件

### 运行中的 Lakekeeper 实例

您需要一个正在运行的 Lakekeeper 实例，并已配置好仓库（Warehouse）。部署说明请参阅 [Lakekeeper 入门指南](https://docs.lakekeeper.io/docs/nightly/getting-started/)。

部署 Lakekeeper 后，创建一个指向对象存储（例如 S3）的仓库：

```bash
# Bootstrap Lakekeeper (first-time setup)
curl -X POST http://<lakekeeper-host>:8181/management/v1/bootstrap \
    -H "Content-Type: application/json" \
    -d '{"accept-terms-of-use": true}'

# Create a warehouse
curl -X POST http://<lakekeeper-host>:8181/management/v1/warehouse \
    -H "Content-Type: application/json" \
    -d '{
      "warehouse-name": "my-warehouse",
      "project-id": "00000000-0000-0000-0000-000000000000",
      "storage-profile": {
        "type": "s3",
        "bucket": "<your-bucket>",
        "key-prefix": "iceberg",
        "endpoint": "http://<s3-endpoint>:9000",
        "region": "us-east-1",
        "path-style-access": true
      },
      "storage-credential": {
        "type": "s3",
        "credential-type": "access-key",
        "aws-access-key-id": "<access-key>",
        "aws-secret-access-key": "<secret-key>"
      }
    }'
```

>
> **注意**：请根据您的存储后端调整 `storage-profile` 和 `storage-credential`。Lakekeeper 支持 S3、GCS、Azure 和本地存储。详情请参阅 [Lakekeeper 存储配置](https://docs.lakekeeper.io/docs/nightly/storage/)。

## 配置 Fluss 使用 Lakekeeper

### 集群配置

在 `server.yaml` 中添加以下配置：

```yaml
datalake.format: iceberg
datalake.iceberg.type: rest
datalake.iceberg.uri: http://<lakekeeper-host>:8181/catalog
datalake.iceberg.warehouse: <warehouse-name>
```

Fluss 会移除 `datalake.iceberg.` 前缀，并将剩余属性传递给 Iceberg REST Catalog 客户端。您可以使用相同的前缀添加任何额外的 [Iceberg REST Catalog 属性](https://iceberg.apache.org/docs/1.10.1/configuration/#catalog-properties)。例如：

```yaml
# Optional: pass additional REST catalog properties
datalake.iceberg.header.Authorization: Bearer <token>
```

#### Hadoop 依赖

部分 FileIO 实现需要 Hadoop 类。请将预打包的 Hadoop JAR 放置到 `FLUSS_HOME/plugins/iceberg/` 目录中：

```bash
wget -P ${FLUSS_HOME}/plugins/iceberg/ \
    https://repo1.maven.org/maven2/io/trino/hadoop/hadoop-apache/3.3.5-2/hadoop-apache-3.3.5-2.jar
```

其他配置方式请参阅 [Iceberg - Hadoop 依赖](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#1-hadoop-dependencies-configuration)。

### 启动分层服务

按照 [Iceberg 分层服务配置](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#start-tiering-service-to-iceberg) 准备所需的 JAR 包并启动分层服务。启动 Flink 分层作业时使用 REST Catalog 参数：

```bash
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers <coordinator-host>:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.type rest \
    --datalake.iceberg.uri http://<lakekeeper-host>:8181/catalog \
    --datalake.iceberg.warehouse <warehouse-name>
```

## 使用示例

### 创建启用数据湖的表

**Flink SQL**

```sql
USE CATALOG fluss_catalog;

CREATE TABLE orders (
    `order_id` BIGINT,
    `customer_id` INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    `order_date` DATE,
    `status` STRING,
    PRIMARY KEY (`order_id`) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s'
);
```

分层服务运行后，Fluss 会自动在 Lakekeeper 中创建对应的 Iceberg 表并开始对数据进行分层。

### 查询数据

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'batch';

-- 联合读取 (Union Read)：结合 Fluss 中的最新数据与 Iceberg 中的历史数据
SELECT COUNT(*) FROM orders;
```

有关联合读取 (Union Read)、流式读取以及使用其他引擎读取数据的详细信息，请参阅 [Iceberg - 读取表](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#read-tables)。

## 延伸阅读

- [Iceberg 集成](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/) - 表映射、数据类型、支持的 Catalog 类型及限制
- [湖仓存储](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/) - 通用分层存储配置
- [Lakekeeper 文档](https://docs.lakekeeper.io) - 部署与管理 Lakekeeper
- [Lakekeeper Fluss 引擎文档](https://docs.lakekeeper.io/docs/nightly/engines/#apache-fluss) - Lakekeeper 侧配置参考

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速开始](https://fluss.apache.org/docs/quickstart/flink/)
- [路线图](https://fluss.apache.org/roadmap/)
- [下载](https://fluss.apache.org/downloads/)
- [博客](https://fluss.apache.org/blog/)

社区

- [用户案例](https://fluss.apache.org/user-stories/)
- [GitHub](https://github.com/apache/fluss)
- [Slack](https://join.slack.com/t/apache-fluss/shared_invite/zt-473vgmvjr-cmIma~_iAA4cN02o5u2pDQ)
- [欢迎加入](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)

资源

- [技术演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [问题反馈](https://github.com/apache/fluss/issues)
- [版本发布](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称以及羽毛标志均为 Apache 软件基金会在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他标志可能是其各自所有者的商标或注册商标。
