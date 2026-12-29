<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-catalogs/glue/ -->

# AWS Glue

## 简介

[AWS Glue](https://aws.amazon.com/glue/) 是一项无服务器数据集成服务，其中包含一个名为 AWS Glue Data Catalog 的集中式元数据存储库。Glue Data Catalog 兼容 Apache Iceberg，是在 AWS 上管理 Iceberg 表元数据的便捷选择。

本指南介绍如何配置 Fluss 以使用 AWS Glue 作为其 Iceberg Catalog。有关 Iceberg 集成的常规详细信息（表映射、数据类型、限制），请参阅 [Iceberg](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/)。

## 工作原理

当 Fluss 配置 AWS Glue 作为其 Iceberg Catalog 时：

1. **数据摄取**：应用程序通过 Fluss 客户端（Java/Python）或 Flink SQL 向 Fluss 表写入数据。Fluss 将这些数据存储在其表（日志表或主键表）中。
2. **分层至 Iceberg**：一个独立的 Flink 作业（分层服务）会定期从 Fluss 读取累积的数据，将其转换为 Parquet 格式，将文件写入 S3，并向 Glue Data Catalog 提交一个 Iceberg 快照（Snapshot）。
3. **通过 Athena/Spark/Trino 查询**：任何兼容 Iceberg 的引擎都可以通过 AWS Glue 发现并查询分层表——无需任何额外配置。

>
> **注意**：此处使用 Flink 运行分层服务（Fluss → Iceberg/S3/Glue），并可选择性地通过 SQL 进行数据摄取。应用程序也可以直接使用客户端库（Java、Python）向 Fluss 写入数据。分层服务是将 Fluss 表桥接到 Glue Data Catalog 的关键组件。

## 前置条件

### Java 版本

Fluss 需要 **Java 11 或更高版本**，推荐使用 Java 17（请参阅[部署 Fluss](https://fluss.apache.org/docs/install-deploy/deploying-local-cluster/)）。

>
> **注意**：0.9.1 版本的发布二进制包无法在 Java 11 上运行——TabletServer 会因 `NoSuchMethodError: MappedByteBuffer.duplicate()` 而启动失败，因为该版本是在较新的 JDK 上编译的。使用 0.9.1 二进制包时请使用 Java 17+，或在 JDK 11 上从源码构建 Fluss。

### AWS IAM 权限

运行 Fluss 服务器和 Flink 分层服务的进程必须同时具备 Glue 和 S3 的 IAM 权限。以下是一个最小 IAM 策略示例：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "glue:CreateDatabase",
        "glue:GetDatabase",
        "glue:GetDatabases",
        "glue:DeleteDatabase",
        "glue:CreateTable",
        "glue:GetTable",
        "glue:GetTables",
        "glue:UpdateTable",
        "glue:DeleteTable"
      ],
      "Resource": [
        "arn:aws:glue:<region>:<account-id>:catalog",
        "arn:aws:glue:<region>:<account-id>:database/*",
        "arn:aws:glue:<region>:<account-id>:table/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::<your-bucket>",
        "arn:aws:s3:::<your-bucket>/*"
      ]
    }
  ]
}
```

>
> **注意**：如果您的账户启用了 **AWS Lake Formation**，该 IAM 角色还必须在目标数据库上具备 Lake Formation 权限（Create Table、Describe、Alter、Insert、Select、Delete、Drop）。在启用 Lake Formation 治理的情况下，仅拥有标准的 IAM `glue:*` 权限是不够的。

>
> **提示**：上述策略为简化起见使用了宽泛的通配符。在生产环境中，建议将 Glue 资源范围限定到特定数据库：`arn:aws:glue:<region>:<account-id>:database/<your-database>` 和 `arn:aws:glue:<region>:<account-id>:table/<your-database>/*`。

### 准备所需的 JAR 包

Fluss 内置了 `iceberg-core`，但**未**内置 Glue Catalog 实现或 AWS SDK。您必须提供额外的 JAR 包。

#### 用于 Fluss 服务器（CoordinatorServer 和 TabletServer）

将以下 JAR 包放置到 `${FLUSS_HOME}/plugins/iceberg/` 目录中：

- **Iceberg AWS Bundle**：[iceberg-aws-bundle-1.10.1.jar](https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws-bundle/1.10.1/iceberg-aws-bundle-1.10.1.jar)
- **Iceberg AWS**：[iceberg-aws-1.10.1.jar](https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws/1.10.1/iceberg-aws-1.10.1.jar)
- **Failsafe**：[failsafe-3.3.2.jar](https://repo1.maven.org/maven2/dev/failsafe/failsafe/3.3.2/failsafe-3.3.2.jar) —— `iceberg-aws` 用于 Glue API 重试逻辑所必需的依赖

上述两个 Iceberg JAR 包缺一不可。`iceberg-aws-bundle` 提供 AWS SDK v2 依赖，而 `iceberg-aws` 提供 Iceberg 通过反射加载的 `GlueCatalog` 类。仅靠 bundle 包，插件类加载器无法找到 `GlueCatalog`。`failsafe` 库是 `iceberg-aws` 的传递依赖，但并未被打入 bundle 中。

>
> **注意**：您需要**全部三个** JAR 包。仅使用 bundle 包会导致 `ClassNotFoundException: org.apache.iceberg.aws.glue.GlueCatalog`。缺少 `failsafe` 会导致 `NoClassDefFoundError: dev/failsafe/FailsafeException`。

此外，您还需要 Fluss S3 文件系统插件以访问远程存储。请将 [fluss-fs-s3-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-s3/1.0.0/fluss-fs-s3-1.0.0.jar) 放置到 `${FLUSS_HOME}/plugins/s3/` 目录中。详情请参阅 [S3 依赖](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/s3/#dependencies)。

>
> **提示**：Fluss 二进制发行版已在 `plugins/iceberg/` 目录中包含了 `fluss-lake-iceberg-1.0.0.jar`。您无需单独下载它——只需添加上述三个 JAR 包（`iceberg-aws-bundle`、`iceberg-aws`、`failsafe`）即可。

#### 用于 Flink 分层服务

将以下 JAR 包放置到 `${FLINK_HOME}/lib` 目录中：

1. **Iceberg AWS Bundle**：`iceberg-aws-bundle-1.10.1.jar`（同上）
2. **Iceberg AWS**：`iceberg-aws-1.10.1.jar`（同上——提供 `GlueCatalog` 类）
3. **Failsafe**：`failsafe-3.3.2.jar`（同上——Glue 重试逻辑）
4. **Fluss Flink 连接器**：[fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)（请选择与您的 Flink 运行时匹配的版本）
5. **Fluss Lake Iceberg**：[fluss-lake-iceberg-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-iceberg/1.0.0/fluss-lake-iceberg-1.0.0.jar)
6. **Fluss Flink Tiering**：[fluss-flink-tiering-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-tiering/1.0.0/fluss-flink-tiering-1.0.0.jar) —— 分层作业本身的 JAR 包
7. **Fluss S3 文件系统**：[fluss-fs-s3-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-s3/1.0.0/fluss-fs-s3-1.0.0.jar)（如果使用 S3 作为 Fluss 远程存储）
8. **Hadoop 客户端**：[hadoop-client-api-3.3.6.jar](https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-api/3.3.6/hadoop-client-api-3.3.6.jar) 和 [hadoop-client-runtime-3.3.6.jar](https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-runtime/3.3.6/hadoop-client-runtime-3.3.6.jar) —— Iceberg Parquet 写入器所需依赖

>
> **注意**：尽管 Glue Catalog 本身不需要 Hadoop，但**分层服务**需要 Hadoop 类（`org.apache.hadoop.conf.Configuration`）以通过 Iceberg 写入 Parquet 文件。请使用 `hadoop-client-api` 和 `hadoop-client-runtime` JAR 包（不要使用完整的 Hadoop 发行版或 `flink-shaded-hadoop-2-uber`），以避免与 Flink 内置的 Avro 版本发生类路径冲突。使用 uber JAR 会导致 `NoSuchMethodError: LogicalTypes.timestampNanos()`。

>
> **警告**：请**不要**通过追加键值对的方式向 Flink 配置文件（`config.yaml` 或 `flink-conf.yaml`）中添加 S3 凭证——这可能会破坏 Flink 的内存配置解析器。在 Fluss 的 `server.yaml` 中配置的凭证提供程序链会自动为分层服务处理 S3 访问。

## 配置 Fluss 使用 AWS Glue

### 集群配置

在 `server.yaml` 中添加以下配置：

```yaml
datalake.format: iceberg
datalake.iceberg.type: glue
datalake.iceberg.warehouse: s3://<your-bucket>/<warehouse-path>
```

Fluss 会移除 `datalake.iceberg.` 前缀，并将剩余属性直接传递给 Iceberg 的 Glue Catalog。初始化 Catalog 时，上述属性会变为 `type=glue` 和 `warehouse=s3://...`。

您可以使用相同的前缀传递任何 [Iceberg AWS Catalog 属性](https://iceberg.apache.org/docs/1.10.1/aws/#glue-catalog)。常见的附加属性包括：

```yaml
# Specify the AWS region (required if not using default region from credentials chain)
datalake.iceberg.client.region: us-east-1

# Use S3FileIO explicitly (Glue catalog defaults to this when warehouse is s3://)
datalake.iceberg.io-impl: org.apache.iceberg.aws.s3.S3FileIO

# Optional: use a Glue Data Catalog in another AWS account (defaults to the caller's account)
datalake.iceberg.glue.id: <aws-account-id>
```

#### 身份认证

**Glue Catalog**：Iceberg AWS SDK 会自动使用[默认凭证提供程序链](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html)。如果运行在已附加 IAM 角色的 AWS 环境（EKS、ECS、EC2）上，则无需为 Glue Catalog 连接配置任何凭证。

**S3 文件系统插件**：Fluss S3 文件系统插件（用于 `remote.data.dir`）需要显式配置凭证提供程序。请在 `server.yaml` 中添加以下内容：

```yaml
# Tell Hadoop S3A which credential providers to use (in order of preference)
fs.s3a.aws.credentials.provider: <provider-class-list>
```

请根据您的环境选择对应的提供程序链：

| 环境 | 提供程序链 |
| --- | --- |
| **ECS Fargate** | `software.amazon.awssdk.auth.credentials.ContainerCredentialsProvider,software.amazon.awssdk.auth.credentials.EnvironmentVariableCredentialsProvider,software.amazon.awssdk.auth.credentials.InstanceProfileCredentialsProvider` |
| **EKS (IRSA)** | `software.amazon.awssdk.auth.credentials.WebIdentityTokenFileCredentialsProvider,software.amazon.awssdk.auth.credentials.EnvironmentVariableCredentialsProvider,software.amazon.awssdk.auth.credentials.InstanceProfileCredentialsProvider` |
| **EC2 (instance profile)** | `software.amazon.awssdk.auth.credentials.InstanceProfileCredentialsProvider` |

ECS Fargate 示例：

```yaml
fs.s3a.aws.credentials.provider: software.amazon.awssdk.auth.credentials.ContainerCredentialsProvider,software.amazon.awssdk.auth.credentials.EnvironmentVariableCredentialsProvider,software.amazon.awssdk.auth.credentials.InstanceProfileCredentialsProvider
```

凭证提供程序链会自动处理凭证刷新——无需静态密钥或手动轮换令牌。

>
> **注意**：对于非标准 AWS 区域（GovCloud、中国区），您还必须显式设置 S3 端点。Hadoop S3A 默认使用 `s3.amazonaws.com`，这在这些分区中无法使用：

```yaml
fs.s3a.endpoint: s3.us-gov-west-1.amazonaws.com   # GovCloud
fs.s3a.endpoint: s3.cn-north-1.amazonaws.com.cn   # China
```

>
> **注意**：您可能会看到一条非致命警告：`"Session credentials from the configured AWS credentials provider are not supported for Fluss S3 client-token generation."` 这是正常现象——委托令牌子系统无法从会话凭证生成令牌，但实际的 S3 文件操作会通过提供程序链正常工作。

**静态凭证（仅限测试）**：

对于没有可用 IAM 角色的本地开发或测试环境：

```yaml
s3.access.key: <your-access-key>
s3.secret.key: <your-secret-key>
s3.endpoint: s3.<your-region>.amazonaws.com
```

### 启动分层服务

按照 [Iceberg 分层服务配置](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/) 准备所需的 JAR 包。使用 Glue 参数启动 Flink 分层作业：

```bash
${FLINK_HOME}/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers <coordinator-host>:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.type glue \
    --datalake.iceberg.warehouse s3://<your-bucket>/<warehouse-path> \
    --datalake.iceberg.client.region <your-aws-region> \
    --datalake.iceberg.io-impl org.apache.iceberg.aws.s3.S3FileIO
```

## 快速开始（完整部署）

本节展示从一台空白 Linux 机器开始直到数据可在 Athena 中查询的完整搭建过程。请根据您的环境调整路径和版本。

```bash
# — 1. Install prerequisites —
# Java 17+ required (Amazon Corretto, OpenJDK, etc.)
java -version  # Must show 17+

# — 2. Install ZooKeeper —
wget -q https://archive.apache.org/dist/zookeeper/zookeeper-3.8.4/apache-zookeeper-3.8.4-bin.tar.gz
tar -xzf apache-zookeeper-3.8.4-bin.tar.gz -C /opt/zookeeper --strip-components=1
cat > /opt/zookeeper/conf/zoo.cfg <<EOF
tickTime=2000
dataDir=/var/lib/zookeeper
clientPort=2181
EOF

# — 3. Install Fluss —
wget -q https://dlcdn.apache.org/incubator/fluss/fluss-0.9.1-incubating/fluss-0.9.1-incubating-bin.tgz
tar -xzf fluss-0.9.1-incubating-bin.tgz -C /opt/fluss --strip-components=1

# — 4. Add Glue JARs to Fluss plugins/iceberg/ —
wget -O /opt/fluss/plugins/iceberg/iceberg-aws-bundle-1.10.1.jar \
  https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws-bundle/1.10.1/iceberg-aws-bundle-1.10.1.jar
wget -O /opt/fluss/plugins/iceberg/iceberg-aws-1.10.1.jar \
  https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws/1.10.1/iceberg-aws-1.10.1.jar
wget -O /opt/fluss/plugins/iceberg/failsafe-3.3.2.jar \
  https://repo1.maven.org/maven2/dev/failsafe/failsafe/3.3.2/failsafe-3.3.2.jar

# — 5. Write server.yaml —
cat > /opt/fluss/conf/server.yaml <<EOF
zookeeper.address: localhost:2181
coordinator.host: localhost
coordinator.port: 9123
tablet-server.host: localhost
tablet-server.id: 0
tablet-server.port: 9124
data.dir: /var/lib/fluss/data
remote.data.dir: s3://YOUR-BUCKET/fluss-data

datalake.format: iceberg
datalake.iceberg.type: glue
datalake.iceberg.warehouse: s3://YOUR-BUCKET/iceberg-warehouse
datalake.iceberg.client.region: YOUR-REGION
datalake.iceberg.io-impl: org.apache.iceberg.aws.s3.S3FileIO

# S3 credentials — use the provider chain for your environment
# ECS Fargate:
fs.s3a.aws.credentials.provider: software.amazon.awssdk.auth.credentials.ContainerCredentialsProvider,software.amazon.awssdk.auth.credentials.EnvironmentVariableCredentialsProvider,software.amazon.awssdk.auth.credentials.InstanceProfileCredentialsProvider
# EKS (IRSA): use WebIdentityTokenFileCredentialsProvider instead of ContainerCredentialsProvider
# EC2: use InstanceProfileCredentialsProvider alone

# Required for non-standard regions (GovCloud, China):
# fs.s3a.endpoint: s3.YOUR-REGION.amazonaws.com
EOF

# — 6. Start services —
/opt/zookeeper/bin/zkServer.sh start
sleep 3
/opt/fluss/bin/coordinator-server.sh start
sleep 5
/opt/fluss/bin/tablet-server.sh start
sleep 5

# — 7. Install Flink + tiering JARs —
wget -q https://archive.apache.org/dist/flink/flink-1.20.1/flink-1.20.1-bin-scala_2.12.tgz
tar -xzf flink-1.20.1-bin-scala_2.12.tgz -C /opt/flink --strip-components=1

# Copy/download all required JARs to Flink lib
cp /opt/fluss/plugins/iceberg/iceberg-aws-bundle-1.10.1.jar /opt/flink/lib/
cp /opt/fluss/plugins/iceberg/iceberg-aws-1.10.1.jar /opt/flink/lib/
cp /opt/fluss/plugins/iceberg/failsafe-3.3.2.jar /opt/flink/lib/
wget -O /opt/flink/lib/fluss-flink-1.20-0.9.1-incubating.jar \
  https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/0.9.1-incubating/fluss-flink-1.20-0.9.1-incubating.jar
wget -O /opt/flink/lib/fluss-lake-iceberg-0.9.1-incubating.jar \
  https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-iceberg/0.9.1-incubating/fluss-lake-iceberg-0.9.1-incubating.jar
wget -O /opt/flink/lib/fluss-flink-tiering-0.9.1-incubating.jar \
  https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-tiering/0.9.1-incubating/fluss-flink-tiering-0.9.1-incubating.jar
wget -O /opt/flink/lib/hadoop-client-api-3.3.6.jar \
  https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-api/3.3.6/hadoop-client-api-3.3.6.jar
wget -O /opt/flink/lib/hadoop-client-runtime-3.3.6.jar \
  https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-client-runtime/3.3.6/hadoop-client-runtime-3.3.6.jar

# Start Flink
/opt/flink/bin/start-cluster.sh
sleep 5

# — 8. Create table + insert data (single Flink SQL session) —
cat > /tmp/setup.sql <<EOF
CREATE CATALOG fluss_catalog WITH ('type' = 'fluss', 'bootstrap.servers' = 'localhost:9123');
USE CATALOG fluss_catalog;
CREATE DATABASE IF NOT EXISTS my_database;
USE my_database;
CREATE TABLE test_table (id BIGINT, name STRING, PRIMARY KEY (id) NOT ENFORCED)
  WITH ('table.datalake.enabled' = 'true', 'table.datalake.freshness' = '30s');
INSERT INTO test_table VALUES (1, 'hello'), (2, 'world');
EOF
/opt/flink/bin/sql-client.sh -f /tmp/setup.sql

# — 9. Start tiering service —
/opt/flink/bin/flink run -d /opt/flink/lib/fluss-flink-tiering-0.9.1-incubating.jar \
  --fluss.bootstrap.servers localhost:9123 \
  --datalake.format iceberg \
  --datalake.iceberg.type glue \
  --datalake.iceberg.warehouse s3://YOUR-BUCKET/iceberg-warehouse \
  --datalake.iceberg.client.region YOUR-REGION \
  --datalake.iceberg.io-impl org.apache.iceberg.aws.s3.S3FileIO

# — 10. Query in Athena —
# Wait ~30s for tiering to flush, then:
#   SELECT * FROM my_database.test_table;
```

## 使用示例

### 创建启用数据湖的表

通过 Flink SQL 连接到 Fluss，并创建一张启用数据湖分层的表：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = '<coordinator-host>:9123'
);

USE CATALOG fluss_catalog;
CREATE DATABASE IF NOT EXISTS my_database;
USE my_database;

CREATE TABLE customer_orders (
    `order_id` BIGINT,
    `customer_name` STRING,
    `total_amount` DECIMAL(15, 2),
    `order_date` STRING,
    PRIMARY KEY (`order_id`) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s'
);
```

Fluss 会在 ZooKeeper 中注册该数据库，并在 Glue Data Catalog 中创建对应的 Iceberg 表（使用相同的数据库名称）。一旦数据写入且分层服务完成提交，Parquet 文件就会出现在 S3 仓库路径中。

>
> **注意**：必须先在 Fluss Catalog 中创建数据库——Fluss 在 ZooKeeper 中维护自己的数据库注册表。分层期间，Fluss 中的数据库名称与 Glue 数据库名称一一映射。

### 使用 Athena 查询数据

AWS Athena 默认使用 Glue Data Catalog，因此分层后的表可立即查询：

**Athena SQL**

```sql
SELECT * FROM my_database.customer_orders LIMIT 10;
```

### 使用 Flink 查询数据（联合读取）

**Flink SQL**

```sql
SET 'execution.runtime-mode' = 'streaming';

-- 联合读取 (Union Read)：从 Glue 中的 Iceberg 快照开始读取，然后继续消费 Fluss Changelog
SELECT * FROM customer_orders;
```

>
> **注意**：对于**主键表**，联合读取 (Union Read) 仅支持**流式（streaming）**模式——Iceberg 数据湖格式暂不支持**批处理（batch）**模式，在批模式下会抛出 `UnsupportedOperationException`。在批模式下，您只能查询**已分层的数据**（不包含尚未分层的最新变更），可以通过 Athena/Spark 查询 Glue 中的 Iceberg 表，或在 Flink 中通过 `SELECT ... FROM customer_orders$lake` 查询。日志表（仅追加，无主键）在流批两种模式下均支持联合读取 (Union Read)。

有关联合读取 (Union Read) 和流式读取的详细信息，请参阅[联合读取 (Union Read)](https://fluss.apache.org/docs/streaming-lakehouse/union-read/)和 [Iceberg - 读取表](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/#read-tables)。

## 故障排查

| 现象 | 可能原因 | 解决方法 |
| --- | --- | --- |
| `ClassNotFoundException: org.apache.iceberg.aws.glue.GlueCatalog` | 缺少 `iceberg-aws` JAR 包 | 在 `plugins/iceberg/` 中将 `iceberg-aws-1.10.1.jar` 与 bundle 包一起放置 |
| `NoClassDefFoundError: dev/failsafe/FailsafeException` | 缺少 `failsafe` JAR 包 | 将 `failsafe-3.3.2.jar` 添加到 `plugins/iceberg/` 和 `${FLINK_HOME}/lib` |
| `NoClassDefFoundError: software/amazon/awssdk/...` | 缺少 AWS SDK | 确保 `iceberg-aws-bundle-1.10.1.jar` 位于 `plugins/iceberg/` 和 `${FLINK_HOME}/lib` 中 |
| `NoClassDefFoundError: org/apache/hadoop/conf/Configuration` | 分层服务缺少 Hadoop JAR 包 | 将 `hadoop-client-api-3.3.6.jar` 和 `hadoop-client-runtime-3.3.6.jar` 添加到 `${FLINK_HOME}/lib` |
| `NoSuchMethodError: LogicalTypes.timestampNanos()` | Avro 版本冲突 | 请勿使用 `flink-shaded-hadoop-2-uber` —— 请改用 `hadoop-client-api` + `hadoop-client-runtime` |
| `NoSuchMethodError: MappedByteBuffer.duplicate()` | 0.9.1 发布二进制包运行在 Java 11 上 | 使用发布二进制包时请采用 Java 17+，或在 JDK 11 上从源码构建 Fluss |
| `NoAwsCredentialsException` / `No AWS Credentials` | S3 插件缺少凭证提供程序配置 | 在 `server.yaml` 中为您的环境配置合适的 `fs.s3a.aws.credentials.provider`（参见上文身份认证章节）。 |
| `SecurityTokenException: Region is not set` | S3 令牌管理器缺少区域配置 | 添加 `datalake.iceberg.client.region` 并设置 `AWS_REGION` 环境变量 |
| Glue API 返回 `AccessDeniedException` | IAM 或 Lake Formation 权限不足 | 检查 IAM 策略是否包含 `glue:CreateTable`。如果启用了 Lake Formation，请为该角色授予表级权限。 |
| 写入 S3 时返回 `403 Forbidden` / `400 Bad Request` | 非标准区域的 S3 端点配置错误 | 在 `server.yaml` 中设置 `fs.s3a.endpoint: s3.<region>.amazonaws.com`。GovCloud（`s3.us-gov-west-1.amazonaws.com`）和中国区必须配置此项。 |
| 执行 CREATE TABLE 时报 `Table already exists` | Glue 中残留了之前运行留下的过期 Iceberg 元数据 | 先在 Fluss 中执行 DROP TABLE，或使用新的表名。即使 Fluss 状态（ZooKeeper）已重置，Glue 仍会保留元数据。 |
| `IllegalConfigurationException: JobManager memory configuration failed` | Flink 配置文件损坏 | 请勿向 Flink 的 `config.yaml` 追加任意键值对。请使用环境变量（`AWS_REGION`）进行 Flink 配置。 |

## 延伸阅读

- [Iceberg 集成](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/) —— 表映射、数据类型、支持的 Catalog 类型及限制
- [Lakestream 概览](https://fluss.apache.org/docs/streaming-lakehouse/overview/) —— 通用分层存储概念
- [S3 文件系统](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/s3/) —— 配置 S3 作为 Fluss 远程存储
- [Iceberg AWS 文档](https://iceberg.apache.org/docs/1.10.1/aws/) —— Glue 和 S3 属性完整参考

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
