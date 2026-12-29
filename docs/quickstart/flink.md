<!-- Source: https://fluss.apache.org/docs/quickstart/flink/ -->

# 使用 Flink 进行实时分析

本指南将带你快速上手使用 Apache Flink 进行实时分析，并体验 Fluss 的多项核心能力。本示例改编自 [TPC-H](https://www.tpc.org/tpch/) **Q5**。

有关与 Flink 协同使用的更多信息，请参阅 [Apache Flink 引擎](https://fluss.apache.org/docs/engine-flink/getting-started/) 章节。

## 环境准备

### 前置条件

在开始之前，请确保你的机器上已安装 [Docker](https://docs.docker.com/engine/install/) 以及 [Docker Compose 插件](https://docs.docker.com/compose/install/linux/)。本指南中的所有命令均已在 Docker 27.4.0 和 Docker Compose v2.30.3 环境下测试通过。

> [!NOTE]
>
> 我们建议使用较新版本的 Docker 和 [Compose v2](https://docs.docker.com/compose/releases/migrate/)（Compose v1 经少量调整后也可能可用）。

### 启动所需组件

我们将使用 `docker compose` 启动本教程所需的各个组件。

1. 为本指南创建一个工作目录。

```shell
mkdir fluss-quickstart-flink
cd fluss-quickstart-flink
```

2. 创建一个 `docker-compose.yml` 文件，内容如下：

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
  #begin Fluss cluster
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      - zookeeper
      - rustfs-init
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
  zookeeper:
    restart: always
    image: zookeeper:3.9.2
  #end
  #begin Flink cluster
  jobmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    ports:
      - "8083:8081"
    command: jobmanager
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
  taskmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    command: taskmanager
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        taskmanager.numberOfTaskSlots: 10
        taskmanager.memory.process.size: 2048m
        taskmanager.memory.framework.off-heap.size: 256m
  sql-client:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    command: /opt/sql-client/sql-client
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        rest.address: jobmanager
  #end

volumes:
  rustfs-data:
```

该 Docker Compose 环境包含以下容器：

- **RustFS**：兼容 S3 的对象存储，用作分层存储。你可以访问 [http://localhost:9001](http://localhost:9001) 并使用账号密码 `rustfsadmin/rustfsadmin` 登录 RustFS 控制台。初始化容器（`rustfs-init`）会在启动时自动创建 `fluss` 存储桶。
- **Fluss 集群**：包含一个 Fluss `CoordinatorServer`、一个 Fluss `TabletServer` 和一个 `ZooKeeper` 服务。
  - 访问凭证通过 `s3.access-key` 和 `s3.secret-key` 直接配置。`s3.assumed.role.arn` 和 `s3.assumed.role.sts.endpoint` 用于配置 [AssumeRole STS](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/s3/#assumerole-sts-configuration)，这是 RustFS 支持委托令牌（delegation token）所必需的。生产环境应使用与云环境对应的 CredentialsProvider 链。
- **Flink 集群**：包含一个 Flink `JobManager`、一个 Flink `TaskManager` 以及一个用于执行查询的 Flink SQL 客户端容器。[`apache/fluss-quickstart-flink`](https://hub.docker.com/r/apache/fluss-quickstart-flink) 镜像已内置 Fluss Flink 连接器、用于生成演示数据的 [flink-faker](https://github.com/knaufk/flink-faker) 以及 S3 文件系统支持，因此本指南无需额外下载 JAR 包。

> [!TIP]
>
> 本快速入门示例使用 [RustFS](https://github.com/rustfs/rustfs) 替代 S3；在生产环境中，建议将其配置为云对象存储文件系统。有关如何配置云文件系统，请参阅 [文件系统概览](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)。

3. 运行以下命令启动所有容器：

```shell
docker compose up -d
```

该命令会以后台分离模式自动启动 Docker Compose 配置中定义的所有容器。

统计正在运行的常驻容器数量（排除一次性任务 `rustfs-init` 和交互式服务 `sql-client`）：

```shell
docker compose ps --status running --quiet \
  rustfs coordinator-server tablet-server zookeeper jobmanager taskmanager | wc -l
```

预期输出为 `6`。`rustfs-init` 服务应正常退出，而 `sql-client` 服务由于未附加交互式终端也可能会退出。如果输出结果小于 `6`，说明有常驻容器启动失败，请运行 `docker compose ps -a` 进行排查。

4. 验证环境状态。你可以访问 [http://localhost:8083/](http://localhost:8083/) 查看 Flink 是否正常运行。用于 Fluss 分层存储的 S3 存储桶已由 `rustfs-init` 服务自动创建，你可以访问 RustFS 控制台 [http://localhost:9001](http://localhost:9001)（凭证 `rustfsadmin/rustfsadmin`）查看 `fluss` 存储桶。

> [!NOTE]
>
> - 如果你还希望搭配可观测性组件栈使用，可先参考 [可观测性快速入门](https://fluss.apache.org/docs/next/maintenance/observability/quickstart/) 中的任意一篇指南，然后再继续本教程。
> - 后续所有涉及 `docker compose` 的命令均应在包含 `docker-compose.yml` 文件的工作目录中执行。

恭喜，环境已全部准备就绪！

## 进入 SQL-Client

首先，使用以下命令进入 Flink SQL CLI 容器：

```shell
docker compose run sql-client
```

为简化操作，环境中已预先使用 `faker` 连接器创建了三张临时源表用于生成模拟数据。

### 查看预创建的源表

你可以使用 `SHOW CREATE TABLE` 查看预生成的源表定义：

**Flink SQL**

```sql
SHOW CREATE TABLE `default_catalog`.`default_database`.source_order;
SHOW CREATE TABLE `default_catalog`.`default_database`.source_customer;
SHOW CREATE TABLE `default_catalog`.`default_database`.source_nation;
```

## 创建 Fluss 表

### 创建 Fluss Catalog

执行以下 SQL 创建 Fluss Catalog：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123'
);
```

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

> [!NOTE]
>
> 默认情况下，Catalog 配置不会在 Flink SQL 客户端会话之间持久化。如需了解如何持久化保存 Catalog 配置，请参阅 [Flink Catalog Store](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/catalogs/#catalog-store)。

### 创建表

运行以下 SQL 创建本指南所需的 Fluss 表：

**Flink SQL**

```sql
CREATE TABLE fluss_order (
    `order_key` BIGINT,
    `cust_key` INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    `order_date` DATE,
    `order_priority` STRING,
    `clerk` STRING,
    `ptime` AS PROCTIME(),
    PRIMARY KEY (`order_key`) NOT ENFORCED
);
```

**Flink SQL**

```sql
CREATE TABLE fluss_customer (
    `cust_key` INT NOT NULL,
    `name` STRING,
    `phone` STRING,
    `nation_key` INT NOT NULL,
    `acctbal` DECIMAL(15, 2),
    `mktsegment` STRING,
    PRIMARY KEY (`cust_key`) NOT ENFORCED
);
```

**Flink SQL**

```sql
CREATE TABLE fluss_nation (
  `nation_key` INT NOT NULL,
  `name`       STRING,
   PRIMARY KEY (`nation_key`) NOT ENFORCED
);
```

**Flink SQL**

```sql
CREATE TABLE enriched_orders (
    `order_key` BIGINT,
    `cust_key` INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    `order_date` DATE,
    `order_priority` STRING,
    `clerk` STRING,
    `cust_name` STRING,
    `cust_phone` STRING,
    `cust_acctbal` DECIMAL(15, 2),
    `cust_mktsegment` STRING,
    `nation_name` STRING,
    PRIMARY KEY (`order_key`) NOT ENFORCED
);
```

## 流式写入 Fluss

首先，运行以下 SQL 将源表数据同步到 Fluss 表中：

**Flink SQL**

```sql
EXECUTE STATEMENT SET
BEGIN
    INSERT INTO fluss_nation SELECT * FROM `default_catalog`.`default_database`.source_nation;
    INSERT INTO fluss_customer SELECT * FROM `default_catalog`.`default_database`.source_customer;
    INSERT INTO fluss_order SELECT * FROM `default_catalog`.`default_database`.source_order;
END;
```

Fluss 主键表支持高 QPS 的主键点查，因此执行 [Lookup Join](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/joins/#lookup-join) 非常高效。你可以利用它关联 `fluss_customer` 和 `fluss_nation` 两张主键表，对 `fluss_order` 表进行实时宽表拼接：

**Flink SQL**

```sql
INSERT INTO enriched_orders
SELECT o.order_key,
       o.cust_key,
       o.total_price,
       o.order_date,
       o.order_priority,
       o.clerk,
       c.name,
       c.phone,
       c.acctbal,
       c.mktsegment,
       n.name
FROM fluss_order o 
LEFT JOIN fluss_customer FOR SYSTEM_TIME AS OF `o`.`ptime` AS `c` 
    ON o.cust_key = c.cust_key
LEFT JOIN fluss_nation FOR SYSTEM_TIME AS OF `o`.`ptime` AS `n` 
    ON c.nation_key = n.nation_key;
```

## 在 Fluss 表上执行即席查询

现在你可以直接在 Fluss 表上执行实时分析。例如，执行以下 SQL 查询即可即时获取实时结果：

**Flink SQL**

```sql
-- 使用 tableau 结果展示模式
SET 'sql-client.execution.result-mode' = 'tableau';
```

**Flink SQL**

```sql
-- 切换至批处理模式
SET 'execution.runtime-mode' = 'batch';
```

**Flink SQL**

```sql
-- 同步执行 DML 作业
SET 'table.dml-sync' = 'true';
```

**Flink SQL**

```sql
-- 使用 limit 查询 enriched_orders 表
SELECT * FROM enriched_orders LIMIT 2;
```

**示例输出**

```text
+-----------+----------+-------------+------------+----------------+--------+------------+----------------+--------------+-----------------+-------------+
| order_key | cust_key | total_price | order_date | order_priority |  clerk |  cust_name |     cust_phone | cust_acctbal | cust_mktsegment | nation_name |
+-----------+----------+-------------+------------+----------------+--------+------------+----------------+--------------+-----------------+-------------+
|  23199744 |        9 |      266.44 | 2024-08-29 |           high | Clerk1 |   Joe King |   908.207.8513 |       124.28 |       FURNITURE |      JORDAN |
|  10715776 |        2 |      924.43 | 2024-11-04 |         medium | Clerk3 | Rita Booke | (925) 775-0717 |       172.39 |       FURNITURE |      UNITED |
+-----------+----------+-------------+------------+----------------+--------+------------+----------------+--------------+-----------------+-------------+
```

如需快速获取表的总行数，可以使用 `COUNT(*)`：

**Flink SQL**

```sql
-- 统计表中的总行数
SELECT COUNT(*) FROM enriched_orders;
```

**示例输出**

```text
+--------+
| EXPR$0 |
+--------+
|   200  |
+--------+
```

你可以多次执行该 `COUNT(*)` 查询。由于 Fluss 正在实时持续摄入数据，每次查询都会反映最新的行数且可能逐步增长，但最大值应为 `10000`（因为 `source_order` 源表的总行数为 `10000`）。该查询响应非常迅速，因为 Fluss 维护了表级统计信息，无需全表扫描即可高效完成聚合。

如果你想查看某个特定客户的详细信息，可以直接按 `cust_key` 执行主键点查：

**Flink SQL**

```sql
-- 按主键点查
SELECT * FROM fluss_customer WHERE `cust_key` = 1;
```

**示例输出**

```text
+----------+---------------+--------------+------------+---------+------------+
| cust_key |          name |        phone | nation_key | acctbal | mktsegment |
+----------+---------------+--------------+------------+---------+------------+
|        1 | Al K. Seltzer | 817-617-7960 |          1 |  533.41 | AUTOMOBILE |
+----------+---------------+--------------+------------+---------+------------+
```

**说明：** 整体查询返回速度非常快，因为 Fluss 对定义了主键的表提供了高效的主键点查能力。

## 更新 / 删除 Fluss 表中的行

你可以使用 `UPDATE` 和 `DELETE` 语句更新或删除 Fluss 表中的数据行。

### 更新

**Flink SQL**

```sql
-- 按主键更新
UPDATE fluss_customer SET `name` = 'fluss_updated' WHERE `cust_key` = 1;
```

随后可以对这一行执行点查验证：

**Flink SQL**

```sql
SELECT * FROM fluss_customer WHERE `cust_key` = 1;
```

**示例输出**

```shell
+----------+---------------+--------------+------------+---------+------------+
| cust_key |          name |        phone | nation_key | acctbal | mktsegment |
+----------+---------------+--------------+------------+---------+------------+
|        1 | fluss_updated | 817-617-7960 |          1 |  533.41 | AUTOMOBILE |
+----------+---------------+--------------+------------+---------+------------+
```

可以看到，`name` 列已更新为 `fluss_updated`。

### 删除

**Flink SQL**

```sql
DELETE FROM fluss_customer WHERE `cust_key` = 1;
```

再次执行以下 SQL 查询将返回空结果：

**Flink SQL**

```sql
SELECT * FROM fluss_customer WHERE `cust_key` = 1;
```

### 退出 SQL Client

以下命令用于退出 Flink SQL Client：

**Flink SQL**

```sql
quit;
```

### 远程存储

你可以访问 [http://localhost:9001/](http://localhost:9001/) 并使用 `rustfsadmin` / `rustfsadmin` 登录，查看保存在远程存储中的文件。

## 清理环境

完成本教程后，先运行 `exit` 退出 Flink SQL CLI 容器，然后执行以下命令停止并清理所有容器：

```shell
docker compose down -v
```

## 了解更多

现在你已经成功跑通了 Fluss 与 Flink 的实时分析流程，可以进一步查阅 [Apache Flink 引擎](https://fluss.apache.org/docs/engine-flink/getting-started/) 文档了解更多 Flink 集成特性，或阅读 [可观测性快速入门指南](https://fluss.apache.org/docs/maintenance/observability/quickstart/) 了解如何为 Fluss 和 Flink 搭建可观测性体系。
