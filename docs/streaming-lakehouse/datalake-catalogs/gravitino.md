<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/gravitino/ -->

# Apache Gravitino

## 简介

[Apache Gravitino](https://gravitino.apache.org/) 是一个高性能的元数据管理系统，为数据湖和湖仓架构提供统一的元数据层。它提供支持凭证分发（Credential Vending）的 [Iceberg REST Catalog](https://iceberg.apache.org/rest-catalog-spec) 接口，使分层存储的 Iceberg 表能够被任何兼容 Iceberg 的引擎发现和查询。

本指南介绍如何配置 Fluss 以使用 Apache Gravitino 作为其 Iceberg REST Catalog。有关 Iceberg 集成的常规详细信息（表映射、数据类型、限制），请参阅 [Iceberg 集成](https://fluss.apache.org/docs/next/streaming-lakehouse/datalake-formats/iceberg/)。

## 工作原理

当 Fluss 配置 Gravitino 作为其 Iceberg REST Catalog 时：

1. Fluss 通过 Gravitino 的 REST API 创建和管理 Iceberg 表元数据
2. [分层服务](https://fluss.apache.org/docs/next/install-deploy/deploying-streaming-lakehouse/#starting-the-tiering-service)将数据写入对象存储，并通过 Gravitino 提交快照（Snapshot）
3. Gravitino 通过凭证分发动态提供 S3 凭证（无需静态凭证）
4. 任何兼容 Iceberg 的引擎（Flink、Spark、Trino、StarRocks 等）都可以通过 Gravitino 发现并查询分层表
5. Catalog 通过 Gravitino API（`:8090`）创建一次即可。随后 Fluss 仅使用 Iceberg REST 服务（`:9001`），该服务会在 `gravitino.conf` 中定义的 Metalake 内查找该 Catalog。

## 前置条件

### 运行中的 Gravitino 实例

您需要一个正在运行的 Gravitino 实例（1.3.0+ 版本）。部署说明请参阅 [Gravitino 入门指南](https://gravitino.apache.org/docs/1.3.0/getting-started/index)。

### 用于 S3 支持的 AWS Bundle

Gravitino 需要 AWS Bundle 以支持 S3：

**Docker 部署：** `apache/gravitino:latest` 镜像已包含所需的 Bundle。

**原生部署：** 下载 AWS Bundle 并将其放置到 `iceberg-rest-server/libs/` 目录中：

```bash
wget -P ${GRAVITINO_HOME}/iceberg-rest-server/libs/ \
    https://repo1.maven.org/maven2/org/apache/gravitino/iceberg-aws-bundle/1.3.0/iceberg-aws-bundle-1.3.0.jar
```

### 创建启用凭证分发的 Gravitino Catalog

部署 Gravitino 后，创建一个 Metalake 以及启用了凭证分发的 Catalog：

```bash
# Create metalake
curl -X POST http://<gravitino-host>:8090/api/metalakes \
    -H "Content-Type: application/json" \
    -d '{"name": "{metalake name}", "comment": "Fluss metadata lake"}'

# Create Iceberg catalog with credential vending
curl -X POST http://<gravitino-host>:8090/api/metalakes/{metalake name}/catalogs \
    -H "Content-Type: application/json" \
    -d '{
      "name": "fluss_iceberg_catalog",
      "type": "RELATIONAL",
      "provider": "lakehouse-iceberg",
      "comment": "Iceberg REST catalog for Fluss",
      "properties": {
        "uri": "jdbc:postgresql://<postgres-host>:5432/gravitino",
        "warehouse": "s3://<bucket>/iceberg-data/",
        "catalog-backend": "jdbc",
        "jdbc-driver": "org.postgresql.Driver",
        "jdbc-user": "postgres",
        "jdbc-password": "password",
        "s3-endpoint": "http://<s3-endpoint>:9000",
        "s3-access-key-id": "<access-key>",
        "s3-secret-access-key": "<secret-key>",
        "credential-providers": "s3-secret-key"
      }
    }'
```

>
> **注意**：Gravitino 会将 S3 凭证返回给 Fluss，因此无需在 Fluss 中配置这些凭证

## 配置 Fluss 使用 Gravitino

### 集群配置

在 `server.yaml` 中添加以下配置：

```yaml
datalake.format: iceberg
datalake.iceberg.type: rest
datalake.iceberg.uri: http://<gravitino-host>:9001/iceberg/
datalake.iceberg.warehouse: fluss_iceberg_catalog
datalake.iceberg.header.X-Iceberg-Access-Delegation: vended-credentials
```

Fluss 会移除 `datalake.iceberg.` 前缀，并将剩余属性传递给 Iceberg REST Catalog 客户端。您可以使用相同的前缀添加任何额外的 [Iceberg REST Catalog 属性](https://iceberg.apache.org/docs/1.10.1/configuration/#catalog-properties)。例如：

```yaml
# Optional: pass additional REST catalog properties
datalake.iceberg.header.Authorization: Bearer <token>
```

**关键属性：**

- `datalake.iceberg.uri`：Gravitino 的 Iceberg REST API 端点（端口 9001）
- `datalake.iceberg.warehouse`：在 Gravitino 中创建的 Catalog 名称（不是 `metalake.catalog`，仅需 `catalog`）
- `datalake.iceberg.header.X-Iceberg-Access-Delegation: vended-credentials`：启用凭证分发

>
> **安全性**：Gravitino Iceberg REST 端点（端口 9001）默认不强制执行身份认证——任何能够访问该端点的客户端都可以读取元数据。请注意，凭证分发与端点认证是两回事：它控制的是 Fluss 接收到的 *S3 凭证内容*，而不是*谁*可以调用该端点。
> 在生产部署中，您可以配置 Gravitino 的服务端认证。如果启用了认证，请通过以下方式传递令牌：

```yaml
datalake.iceberg.header.Authorization: Bearer <token>
```

> 有关可用的认证选项，请参阅 [Gravitino Iceberg REST 服务文档](https://gravitino.apache.org/docs/latest/iceberg-rest-service/)。

启用凭证分发后，您**无需**在 Fluss 配置中指定 `s3-access-key-id` 或 `s3-secret-access-key`。不过，您仍然需要配置 S3 端点：

```yaml
# S3 endpoint configuration (required)
datalake.iceberg.s3.endpoint: http://<s3-endpoint>:9000
datalake.iceberg.s3.path-style-access: true
datalake.iceberg.s3.region: us-east-1
```

#### Hadoop 依赖

部分 FileIO 实现需要 Hadoop 类。请将预打包的 Hadoop JAR 放置到 `FLUSS_HOME/plugins/iceberg/` 目录中：

```bash
wget -P ${FLUSS_HOME}/plugins/iceberg/ \
    https://repo1.maven.org/maven2/io/trino/hadoop/hadoop-apache/3.3.5-2/hadoop-apache-3.3.5-2.jar
```

其他配置方式请参阅 [Iceberg - Hadoop 依赖](https://fluss.apache.org/docs/next/streaming-lakehouse/datalake-formats/iceberg/#1-hadoop-dependencies-configuration)。

### 启动分层服务

按照 [Iceberg 分层服务配置](https://fluss.apache.org/docs/next/streaming-lakehouse/datalake-formats/iceberg/#start-tiering-service-to-iceberg) 准备所需的 JAR 包并启动分层服务。启动 Flink 分层作业时使用带凭证分发的 REST Catalog 参数：

```bash
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-*.jar \
    --fluss.bootstrap.servers <coordinator-host>:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.type rest \
    --datalake.iceberg.uri http://<gravitino-host>:9001/iceberg/ \
    --datalake.iceberg.warehouse fluss_iceberg_catalog \
    --datalake.iceberg.header.X-Iceberg-Access-Delegation vended-credentials \
    --datalake.iceberg.s3.endpoint http://<s3-endpoint>:9000 \
    --datalake.iceberg.s3.path-style-access true
```

>
> **注意**：凭证分发用于保障 Fluss 到 Iceberg 的通信安全，但不会影响 Flink 到 S3 的读取操作。Flink 直接访问 S3 仍需要 AWS SDK 凭证。

## Metalake 配置

Metalake **不需要**在 Fluss 配置中指定，而是在 Gravitino 服务端的 `gravitino.conf` 中进行配置：

```properties
gravitino.iceberg-rest.catalog-config-provider = dynamic-config-provider
gravitino.iceberg-rest.gravitino-uri = http://localhost:8090
gravitino.iceberg-rest.gravitino-metalake = {metalake name}
```

当 Fluss 按名称请求某个 Catalog（例如 `fluss_iceberg_catalog`）时，Gravitino 的 REST 服务会自动在已配置的 Metalake（`{metalake name}`）中查找它。这使得元数据可以集中管理，而无需客户端感知 Metalake 的存在。

## 使用示例

### 创建启用数据湖的表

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

分层服务运行后，Fluss 会自动在 Gravitino 中创建对应的 Iceberg 表并开始对数据进行分层。

### 查询数据

```sql
SET 'execution.runtime-mode' = 'batch';

-- 联合读取 (Union Read)：结合 Fluss 中的最新数据与 Iceberg 中的历史数据
SELECT COUNT(*) FROM orders;
```

如果遇到 `"Unable to load credentials from any of the providers in the chain"` 错误，则需要为 Flink 配置 S3 访问。

### 为 Flink 配置 S3 访问

通过 Flink SQL 查询分层数据时，Flink 需要凭证和配置才能直接从 S3 读取 Parquet 文件。

>
> **注意**：凭证分发用于保障 Fluss 到 Iceberg 的通信安全，但不会影响 Flink 到 S3 的读取操作。Flink 需要单独配置 S3 以直接访问数据文件。

请参考 [Flink S3 文件系统文档](https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/filesystems/s3/) 为 Flink 配置 S3 访问。您需要的关键配置项如下：

**对于 S3 兼容存储（如 MinIO、RustFS）：**

```yaml
# In flink-conf.yaml or FLINK_PROPERTIES
s3.endpoint: http://<s3-endpoint>:9000
s3.access-key: <access-key>
s3.secret-key: <secret-key>
s3.path-style-access: true
```

**此外，您可能还需要：**

```yaml
# For Flink's FileSystem implementation
fs.s3a.endpoint: http://<s3-endpoint>:9000
fs.s3a.access.key: <access-key>
fs.s3a.secret.key: <secret-key>
fs.s3a.path.style.access: true
```

有关不同凭证配置方式（IAM 角色、访问密钥、委托令牌）的详细信息，请参阅 Flink 文档中的[配置访问凭证](https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/filesystems/s3/#configure-access-credentials)和[配置非 S3 端点](https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/filesystems/s3/#configure-non-s3-endpoint)章节。

有关联合读取 (Union Read)、流式读取以及使用其他引擎读取数据的详细信息，请参阅 [Iceberg - 读取表](https://fluss.apache.org/docs/next/streaming-lakehouse/datalake-formats/iceberg/#read-tables)。

## 延伸阅读

- [Iceberg 集成](https://fluss.apache.org/docs/next/streaming-lakehouse/datalake-formats/iceberg/) - 表映射、数据类型、支持的 Catalog 类型及限制
- [湖仓存储](https://fluss.apache.org/docs/next/maintenance/tiered-storage/lakehouse-storage/) - 通用分层存储配置
- [Gravitino 文档](https://gravitino.apache.org/docs/latest/) - 部署与管理 Gravitino
- [Gravitino Iceberg REST 服务](https://gravitino.apache.org/docs/latest/iceberg-rest-service/) - REST Catalog 配置参考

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
