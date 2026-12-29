<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/polaris/ -->

# Polaris

## 简介

[Apache Polaris](https://polaris.apache.org/) 是一个面向 Apache Iceberg 的开源、全功能 Catalog。它实现了 Iceberg 的 [REST Catalog](https://iceberg.apache.org/concepts/catalog/#decoupling-using-the-rest-catalog) 接口，使 Iceberg 表能够被任何兼容 Iceberg 的引擎发现和查询，并内置了基于角色的访问控制（RBAC）和凭证分发（Credential Vending）功能。

本指南介绍如何配置 Fluss 以使用 Polaris 作为其 Iceberg Catalog。有关 Iceberg 集成的常规详细信息（表映射、数据类型、限制），请参阅 [Iceberg](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/)。

## 工作原理

当 Fluss 配置 Polaris 作为其 Iceberg REST Catalog 时：

1. Fluss 通过 Polaris 的 REST API 创建和管理 Iceberg 表元数据
2. [分层服务](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/#starting-the-tiering-service)将数据写入对象存储，并通过 Polaris 提交快照（Snapshot）
3. 任何兼容 Iceberg 的引擎（Flink、Spark、Trino、StarRocks 等）都可以通过 Polaris 发现并查询分层表

## 前置条件

### 运行中的 Polaris 实例

您需要一个正在运行的 Polaris 实例，包含一个 Catalog 以及一个能够访问它的主体（Principal，即一对 `client_id` / `client_secret`）。最快的上手方式是使用 [Polaris 快速入门](https://polaris.apache.org/)，它会启动 Polaris 并自动创建一个 `quickstart_catalog` 和一个 `quickstart_user` 主体，同时在容器日志中打印该主体的凭证。

如需手动创建 Catalog，请先使用根凭证获取访问令牌（Access Token）：

```bash
export TOKEN=$(curl -s http://<polaris-host>:8181/api/catalog/v1/oauth/tokens \
    -d 'grant_type=client_credentials' \
    -d 'client_id=<root-client-id>' \
    -d 'client_secret=<root-client-secret>' \
    -d 'scope=PRINCIPAL_ROLE:ALL' | jq -r '.access_token')
```

>
> **注意**：上述命令针对的是 Polaris 的默认 Realm。如果您的部署使用了自定义 Realm，请在上面的令牌请求和下面的 Catalog 请求中**同时**添加 `-H "Polaris-Realm: <your-realm>"` 请求头——否则它们将解析到默认 Realm，导致请求被静默地错误路由。

然后创建一个由对象存储支持的 Catalog：

```bash
curl -X POST http://<polaris-host>:8181/api/management/v1/catalogs \
    -H "Authorization: Bearer ${TOKEN}" \
    -H "Content-Type: application/json" \
    -d '{
      "catalog": {
        "name": "my_catalog",
        "type": "INTERNAL",
        "properties": { "default-base-location": "s3://my-bucket/iceberg" },
        "storageConfigInfo": {
          "storageType": "S3",
          "allowedLocations": ["s3://my-bucket/iceberg"],
          "roleArn": "<your-role-arn>"
        }
      }
    }'
```

>
> **注意**：请根据您的存储后端调整 `storageConfigInfo`。Polaris 支持 S3、Azure 和 GCS。您还需要一个具有授予该 Catalog `TABLE_WRITE_DATA` 权限角色的主体——有关 Catalog、主体和访问控制的配置，请参阅 [Polaris 文档](https://polaris.apache.org/)。

#### 凭证分发（Vended Credentials）与静态密钥对比

Polaris 根据您使用的对象存储类型，通过以下两种方式之一向 Fluss 提供存储凭证：

- **凭证分发（支持 STS 的 AWS S3）**——本指南全文采用此方式。Catalog 的 `storageConfigInfo` 必须包含 `roleArn`，且 Polaris 必须被允许对其执行 `AssumeRole`；随后 Polaris 会按请求分发临时、限定作用域的凭证（通过下方 Fluss 配置中的 `X-Iceberg-Access-Delegation: vended-credentials` 请求头启用）。如果未配置 `roleArn`，表操作将失败并报错 `Failed to get subscoped credentials: roleArn must not be null`。
- **静态密钥（MinIO、NooBaa 或其他不支持 STS 的 S3 兼容存储）**——此类存储没有可供扮演的角色。请在 Catalog 的存储配置中标记 `"stsUnavailable": true`，并向 Fluss 提供静态的 `s3.access-key-id`、`s3.secret-access-key` 和 `client.region`，以替代凭证分发请求头。（Polaris 也提供了 `SKIP_CREDENTIAL_SUBSCOPING_INDIRECTION` 特性开关，但仅限测试/开发环境使用——建议优先在存储配置中设置 `stsUnavailable`。）

## 配置 Fluss 使用 Polaris

### 集群配置

在 `server.yaml` 中添加以下配置：

```yaml
datalake.format: iceberg
datalake.iceberg.type: rest
datalake.iceberg.io-impl: org.apache.iceberg.aws.s3.S3FileIO
datalake.iceberg.uri: http://<polaris-host>:8181/api/catalog
datalake.iceberg.warehouse: <catalog-name>
datalake.iceberg.credential: <client-id>:<client-secret>
datalake.iceberg.scope: PRINCIPAL_ROLE:ALL
datalake.iceberg.oauth2-server-uri: http://<polaris-host>:8181/api/catalog/v1/oauth/tokens
datalake.iceberg.header.X-Iceberg-Access-Delegation: vended-credentials
```

Fluss 会移除 `datalake.iceberg.` 前缀，并将剩余属性传递给 Iceberg REST Catalog 客户端。`io-impl` 属性用于选择 Iceberg 的 `S3FileIO` 来访问仓库数据；请务必显式设置该属性，因为默认的 `ResolvingFileIO` 需要 Hadoop 类，而 Fluss 服务器的 Iceberg 插件并未内置这些类，否则会导致 Catalog 加载失败。`credential`（`client_id:client_secret`）、`scope` 和 `oauth2-server-uri` 属性用于配置针对 Polaris 的 OAuth2 客户端凭证认证。建议显式设置 `oauth2-server-uri`：虽然 Iceberg 客户端在未设置时会回退到 `<uri>/v1/oauth/tokens`，但该隐式回退已被弃用并会输出警告日志。您可以使用相同的前缀添加任何额外的 [Iceberg REST Catalog 属性](https://iceberg.apache.org/docs/1.10.1/configuration/#catalog-properties)。

>
> 启用凭证分发（`X-Iceberg-Access-Delegation: vended-credentials`）后，Polaris 会为每个表请求返回临时、限定作用域的存储凭证，因此 Fluss 不需要静态对象存储凭证。对于不支持 STS 的存储（例如 MinIO），请移除此请求头，在 Catalog 的存储配置中设置 `"stsUnavailable": true`，并改为向 Fluss 提供静态的 `s3.access-key-id`、`s3.secret-access-key` 和 `client.region`，详见上文的[凭证分发（Vended Credentials）与静态密钥对比](#凭证分发vended-credentials与静态密钥对比)。

### 启动分层服务

按照 [Iceberg 分层服务配置](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#start-tiering-service-to-iceberg) 准备所需的 JAR 包并启动分层服务。启动 Flink 分层作业时使用 REST Catalog 参数：

```bash
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers <coordinator-host>:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.type rest \
    --datalake.iceberg.io-impl org.apache.iceberg.aws.s3.S3FileIO \
    --datalake.iceberg.uri http://<polaris-host>:8181/api/catalog \
    --datalake.iceberg.warehouse <catalog-name> \
    --datalake.iceberg.credential <client-id>:<client-secret> \
    --datalake.iceberg.scope PRINCIPAL_ROLE:ALL \
    --datalake.iceberg.oauth2-server-uri http://<polaris-host>:8181/api/catalog/v1/oauth/tokens \
    --datalake.iceberg.header.X-Iceberg-Access-Delegation vended-credentials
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

分层服务运行后，Fluss 会自动在 Polaris 中创建对应的 Iceberg 表并开始对数据进行分层。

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
- [Apache Polaris 文档](https://polaris.apache.org/) - 部署与管理 Polaris、Catalog、主体及访问控制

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
