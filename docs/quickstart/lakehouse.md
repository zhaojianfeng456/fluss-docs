<!-- Source: https://fluss.apache.org/docs/quickstart/lakehouse/ -->

# 基于 Lakestream 构建应用

本指南将带你使用 Fluss 搭配 Paimon 或 Iceberg 搭建 Lakestream 底座。你将体验托管分层（managed tiering）与联合读取（Union Read），将新鲜流式数据与已提交的湖仓数据作为同一张逻辑表的不同层级进行统一访问。关于 Streamhouse 和 Lakestream 的定义，请参阅 [Streamhouse 与 Lakestream](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/)。

## 环境准备

### 前置条件

在开始之前，请确保你的机器上已安装 [Docker](https://docs.docker.com/engine/install/) 以及 [Docker Compose 插件](https://docs.docker.com/compose/install/linux/)。本指南中的所有命令均已在 Docker 27.4.0 和 Docker Compose v2.30.3 环境下测试通过。

> [!NOTE]
>
> 我们建议使用较新版本的 Docker 和 [Compose v2](https://docs.docker.com/compose/releases/migrate/)（Compose v1 经少量调整后也可能可用）。

### 启动所需组件

**Tab: Paimon**

我们将使用 `docker compose` 启动本教程所需的各个组件。

1. 为本指南创建一个工作目录。

```shell
mkdir fluss-quickstart-paimon
cd fluss-quickstart-paimon
```

2. 创建一个 `lib` 目录，并下载 Fluss 服务端所需的 Paimon S3 插件 JAR 包：

```shell
mkdir lib
curl -fL -o "lib/paimon-s3-2.0.0.jar" "https://repo.maven.apache.org/maven2/org/apache/paimon/paimon-s3/2.0.0/paimon-s3-2.0.0.jar"
```

> [!NOTE]
>
> `apache/fluss-quickstart-flink` 镜像已内置本指南所需的 Flink 端依赖，仅需额外下载 Fluss 服务端的 `paimon-s3` 插件并挂载到 Fluss 容器中。

3. 创建一个 `docker-compose.yml` 文件，内容如下：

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
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      zookeeper:
        condition: service_started
      rustfs-init:
        condition: service_completed_successfully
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
        datalake.enabled: true
        datalake.format: paimon
        datalake.paimon.metastore: filesystem
        datalake.paimon.warehouse: s3://fluss/paimon
        datalake.paimon.s3.endpoint: http://rustfs:9000
        datalake.paimon.s3.access-key: rustfsadmin
        datalake.paimon.s3.secret-key: rustfsadmin
        datalake.paimon.s3.path.style.access: true
    volumes:
      - ./lib/paimon-s3-2.0.0.jar:/opt/fluss/plugins/paimon/paimon-s3-2.0.0.jar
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
        datalake.enabled: true
        datalake.format: paimon
        datalake.paimon.metastore: filesystem
        datalake.paimon.warehouse: s3://fluss/paimon
        datalake.paimon.s3.endpoint: http://rustfs:9000
        datalake.paimon.s3.access-key: rustfsadmin
        datalake.paimon.s3.secret-key: rustfsadmin
        datalake.paimon.s3.path.style.access: true
    volumes:
      - ./lib/paimon-s3-2.0.0.jar:/opt/fluss/plugins/paimon/paimon-s3-2.0.0.jar
  zookeeper:
    restart: always
    image: zookeeper:3.9.2
  jobmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    ports:
      - "8083:8081"
    entrypoint: ["/opt/flink/init_paimon.sh"]
    command: ["jobmanager"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
  taskmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    entrypoint: ["/opt/flink/init_paimon.sh"]
    command: ["taskmanager"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        taskmanager.numberOfTaskSlots: 10
        taskmanager.memory.process.size: 2048m
        taskmanager.memory.task.off-heap.size: 128m
  sql-client:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    entrypoint: ["/opt/flink/init_paimon.sh"]
    command: ["/opt/sql-client/sql-client"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        rest.address: jobmanager

volumes:
  rustfs-data:
```

该 Docker Compose 环境包含以下容器：

- **Fluss 集群**：一个 Fluss `CoordinatorServer`、一个 Fluss `TabletServer` 和一个 `ZooKeeper` 服务。
- **Flink 集群**：一个 Flink `JobManager`、一个 Flink `TaskManager` 以及一个用于执行查询的 Flink SQL 客户端容器。快速入门镜像已在 `FLINK_HOME/lib` 中内置基础 Fluss 依赖，`init_paimon.sh` 会在打印激活横幅后将 Paimon 专用 JAR 包复制到相应目录。
- **RustFS**：兼容 S3 的存储系统，同时用作 Fluss 远程存储和 Paimon 的文件系统仓库（warehouse）。

> [!TIP]
>
> 本快速入门示例使用 [RustFS](https://github.com/rustfs/rustfs) 替代 S3；在生产环境中，建议将其配置为云对象存储文件系统。有关如何配置云文件系统，请参阅 [文件系统概览](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)。

4. 运行以下命令启动所有容器：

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

你也可以访问 [http://localhost:8083/](http://localhost:8083/) 查看 Flink 是否正常运行。

> [!NOTE]
>
> - 如果你还希望搭配可观测性组件栈使用，可先参考 [可观测性快速入门](https://fluss.apache.org/docs/maintenance/observability/quickstart/) 中的任意一篇指南，然后再继续本教程。
> - 后续所有涉及 `docker compose` 的命令均应在包含 `docker-compose.yml` 文件的工作目录中执行。

恭喜，环境已全部准备就绪！

**Tab: Iceberg**

我们将使用 `docker compose` 启动本教程所需的各个组件。

1. 为本指南创建一个工作目录。

```shell
mkdir fluss-quickstart-iceberg
cd fluss-quickstart-iceberg
```

2. 创建一个 `lib` 目录，并下载 Fluss 服务端所需的 Iceberg 相关 JAR 包：

```shell
mkdir lib
curl -fL -o lib/iceberg-aws-1.10.1.jar https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws/1.10.1/iceberg-aws-1.10.1.jar
curl -fL -o lib/iceberg-aws-bundle-1.10.1.jar https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws-bundle/1.10.1/iceberg-aws-bundle-1.10.1.jar
curl -fL -o lib/postgresql-42.7.4.jar https://repo1.maven.org/maven2/org/postgresql/postgresql/42.7.4/postgresql-42.7.4.jar
```

> [!NOTE]
>
> `apache/fluss-quickstart-flink` 镜像已内置本指南所需的 Flink 端依赖，仅需额外下载 Fluss 服务端的 Iceberg 和 JDBC JAR 包并挂载到 Fluss 容器中。

3. 创建一个 `docker-compose.yml` 文件，内容如下：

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
  postgres:
    image: postgres:17
    environment:
      - POSTGRES_USER=iceberg
      - POSTGRES_PASSWORD=iceberg
      - POSTGRES_DB=iceberg
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U iceberg"]
      interval: 3s
      timeout: 3s
      retries: 5
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      postgres:
        condition: service_healthy
      zookeeper:
        condition: service_started
      rustfs-init:
        condition: service_completed_successfully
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
        datalake.enabled: true
        datalake.format: iceberg
        datalake.iceberg.catalog-impl: org.apache.iceberg.jdbc.JdbcCatalog
        datalake.iceberg.name: fluss_catalog
        datalake.iceberg.uri: jdbc:postgresql://postgres:5432/iceberg
        datalake.iceberg.jdbc.user: iceberg
        datalake.iceberg.jdbc.password: iceberg
        datalake.iceberg.warehouse: s3://fluss/iceberg
        datalake.iceberg.io-impl: org.apache.iceberg.aws.s3.S3FileIO
        datalake.iceberg.s3.endpoint: http://rustfs:9000
        datalake.iceberg.s3.access-key-id: rustfsadmin
        datalake.iceberg.s3.secret-access-key: rustfsadmin
        datalake.iceberg.s3.path-style-access: true
        datalake.iceberg.client.region: us-east-1
    volumes:
      - ./lib/iceberg-aws-1.10.1.jar:/opt/fluss/plugins/iceberg/iceberg-aws-1.10.1.jar
      - ./lib/iceberg-aws-bundle-1.10.1.jar:/opt/fluss/plugins/iceberg/iceberg-aws-bundle-1.10.1.jar
      - ./lib/postgresql-42.7.4.jar:/opt/fluss/plugins/iceberg/postgresql-42.7.4.jar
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
        datalake.enabled: true
        datalake.format: iceberg
        datalake.iceberg.catalog-impl: org.apache.iceberg.jdbc.JdbcCatalog
        datalake.iceberg.name: fluss_catalog
        datalake.iceberg.uri: jdbc:postgresql://postgres:5432/iceberg
        datalake.iceberg.jdbc.user: iceberg
        datalake.iceberg.jdbc.password: iceberg
        datalake.iceberg.warehouse: s3://fluss/iceberg
        datalake.iceberg.io-impl: org.apache.iceberg.aws.s3.S3FileIO
        datalake.iceberg.s3.endpoint: http://rustfs:9000
        datalake.iceberg.s3.access-key-id: rustfsadmin
        datalake.iceberg.s3.secret-access-key: rustfsadmin
        datalake.iceberg.s3.path-style-access: true
        datalake.iceberg.client.region: us-east-1
  zookeeper:
    restart: always
    image: zookeeper:3.9.2
  jobmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    ports:
      - "8083:8081"
    entrypoint: ["/opt/flink/init_iceberg.sh"]
    command: ["jobmanager"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
  taskmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    entrypoint: ["/opt/flink/init_iceberg.sh"]
    command: ["taskmanager"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        taskmanager.numberOfTaskSlots: 10
        taskmanager.memory.process.size: 2048m
        taskmanager.memory.task.off-heap.size: 128m
  sql-client:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    entrypoint: ["/opt/flink/init_iceberg.sh"]
    command: ["/opt/sql-client/sql-client"]
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        rest.address: jobmanager

volumes:
  rustfs-data:
```

该 Docker Compose 环境包含以下容器：

- **Fluss 集群**：一个 Fluss `CoordinatorServer`、一个 Fluss `TabletServer` 和一个 `ZooKeeper` 服务。
- **Flink 集群**：一个 Flink `JobManager`、一个 Flink `TaskManager` 以及一个用于执行查询的 Flink SQL 客户端容器。快速入门镜像已在 `FLINK_HOME/lib` 中内置基础 Fluss 依赖，`init_iceberg.sh` 会在打印激活横幅后将 Iceberg 专用 JAR 包复制到相应目录。
- **PostgreSQL**：用于存储 Iceberg Catalog 元数据（供 `JdbcCatalog` 使用）。
- **RustFS**：兼容 S3 的存储系统，同时用作 Fluss 远程存储和 Iceberg 的文件系统仓库（warehouse）。

> [!TIP]
>
> 本快速入门示例使用 [RustFS](https://github.com/rustfs/rustfs) 替代 S3；在生产环境中，建议将其配置为云对象存储文件系统。有关如何配置云文件系统，请参阅 [文件系统概览](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)。

4. 运行以下命令启动所有容器：

```shell
docker compose up -d
```

该命令会以后台分离模式自动启动 Docker Compose 配置中定义的所有容器。

统计正在运行的常驻容器数量（排除一次性任务 `rustfs-init` 和交互式服务 `sql-client`）：

```shell
docker compose ps --status running --quiet \
  rustfs postgres coordinator-server tablet-server zookeeper jobmanager taskmanager | wc -l
```

预期输出为 `7`。`rustfs-init` 服务应正常退出，而 `sql-client` 服务由于未附加交互式终端也可能会退出。如果输出结果小于 `7`，说明有常驻容器启动失败，请运行 `docker compose ps -a` 进行排查。

你也可以访问 [http://localhost:8083/](http://localhost:8083/) 查看 Flink 是否正常运行。

> [!NOTE]
>
> - 如果你还希望搭配可观测性组件栈使用，可先参考 [可观测性快速入门](https://fluss.apache.org/docs/maintenance/observability/quickstart/) 中的任意一篇指南，然后再继续本教程。
> - 后续所有涉及 `docker compose` 的命令均应在包含 `docker-compose.yml` 文件的工作目录中执行。

恭喜，环境已全部准备就绪！

## 进入 SQL-Client

**Tab: Paimon**

首先，使用以下命令进入 Flink SQL CLI 容器：

```shell
docker compose run sql-client
```

为简化操作，SQL 客户端会话中已预先创建了基于 `faker` 连接器的演示源表。

**Tab: Iceberg**

首先，使用以下命令进入 Flink SQL CLI 容器：

```shell
docker compose run sql-client
```

为简化操作，SQL 客户端会话中已预先创建了基于 `faker` 连接器的演示源表。

## 创建 Fluss 表

### 创建 Fluss Catalog

执行以下 SQL 创建 Fluss Catalog：

**Tab: Paimon**

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'paimon.s3.access-key' = 'rustfsadmin',
    'paimon.s3.secret-key' = 'rustfsadmin'
);
```

**Tab: Iceberg**

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'iceberg.jdbc.password' = 'iceberg',
    'iceberg.s3.access-key-id' = 'rustfsadmin',
    'iceberg.s3.secret-access-key' = 'rustfsadmin'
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

**Tab: Paimon**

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

**Tab: Iceberg**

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
    `ptime` AS PROCTIME()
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

## 湖仓集成

### 启动湖仓分层服务

**Tab: Paimon**

要与 [Apache Paimon](https://paimon.apache.org/) 集成，你需要启动 `Lakehouse Tiering Service`（湖仓分层服务）。请打开一个新的终端，进入 `fluss-quickstart-paimon` 目录，并执行以下命令启动该服务：

```shell
docker compose exec jobmanager \
    /opt/flink/bin/flink run \
    /opt/flink/opt/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers coordinator-server:9123 \
    --datalake.format paimon \
    --datalake.paimon.metastore filesystem \
    --datalake.paimon.warehouse s3://fluss/paimon \
    --datalake.paimon.s3.endpoint http://rustfs:9000 \
    --datalake.paimon.s3.access.key rustfsadmin \
    --datalake.paimon.s3.secret.key rustfsadmin \
    --datalake.paimon.s3.path.style.access true
```

此时，你应该能在 [Flink Web UI](http://localhost:8083/) 中看到一个正在运行的、负责将数据从 Fluss 分层至 Paimon 的 Flink 作业。

**Tab: Iceberg**

要与 [Apache Iceberg](https://iceberg.apache.org/) 集成，你需要启动 `Lakehouse Tiering Service`（湖仓分层服务）。请打开一个新的终端，进入 `fluss-quickstart-iceberg` 目录，并执行以下命令启动该服务：

```shell
docker compose exec jobmanager \
    /opt/flink/bin/flink run \
    /opt/flink/opt/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers coordinator-server:9123 \
    --datalake.format iceberg \
    --datalake.iceberg.catalog-impl org.apache.iceberg.jdbc.JdbcCatalog \
    --datalake.iceberg.name fluss_catalog \
    --datalake.iceberg.uri "jdbc:postgresql://postgres:5432/iceberg" \
    --datalake.iceberg.jdbc.user iceberg \
    --datalake.iceberg.jdbc.password iceberg \
    --datalake.iceberg.warehouse "s3://fluss/iceberg" \
    --datalake.iceberg.io-impl org.apache.iceberg.aws.s3.S3FileIO \
    --datalake.iceberg.s3.endpoint "http://rustfs:9000" \
    --datalake.iceberg.s3.access-key-id rustfsadmin \
    --datalake.iceberg.s3.secret-access-key rustfsadmin \
    --datalake.iceberg.s3.path-style-access true \
    --datalake.iceberg.client.region us-east-1
```

此时，你应该能在 [Flink Web UI](http://localhost:8083/) 中看到一个正在运行的、负责将数据从 Fluss 分层至 Iceberg 的 Flink 作业。

### 流式写入启用湖仓集成的 Fluss 表

**Tab: Paimon**

默认情况下，新建表未启用数据湖集成，这意味着湖仓分层服务不会将该表的数据分层写入数据湖。

若要为表启用湖仓分层存储能力，必须在建表时指定配置项 `table.datalake.enabled = true`。返回 `SQL client`，执行以下 SQL 语句创建一张启用了数据湖集成的表：

**Flink SQL**

```sql
CREATE TABLE datalake_enriched_orders (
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
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s'
);
```

接下来，向这张**启用数据湖集成**的表 `datalake_enriched_orders` 流式写入数据：

**Flink SQL**

```sql
-- 将数据流式写入 datalake_enriched_orders
INSERT INTO datalake_enriched_orders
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

**Tab: Iceberg**

默认情况下，新建表未启用数据湖集成，这意味着湖仓分层服务不会将该表的数据分层写入数据湖。

若要为表启用湖仓分层存储能力，必须在建表时指定配置项 `table.datalake.enabled = true`。返回 `SQL client`，执行以下 SQL 语句创建一张启用了数据湖集成的表：

**Flink SQL**

```sql
CREATE TABLE datalake_enriched_orders (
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
    `nation_name` STRING
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s'
);
```

接下来，向这张**启用数据湖集成**的表 `datalake_enriched_orders` 流式写入数据：

**Flink SQL**

```sql
-- 将数据流式写入 datalake_enriched_orders
INSERT INTO datalake_enriched_orders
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

### 在启用湖仓集成的 Fluss 表上进行实时分析

**Tab: Paimon**

`datalake_enriched_orders` 表的数据同时保存在 Fluss（实时数据）和 Paimon（历史数据）中。

查询 `datalake_enriched_orders` 表时，Fluss 会通过联合读取（Union Read）合并来自 Fluss 与 Paimon 的数据，从而提供同时包含**实时**与**历史**数据的完整结果集。

如果你希望仅查询保存在 Paimon 中的数据——以获得高性能访问且避免联合读取的开销——可以通过添加 `$lake` 后缀查询 `datalake_enriched_orders$lake` 表。该方式同时支持 Flink Paimon 表源的全部优化和特性，包括 [系统表](https://paimon.apache.org/docs/2.0/concepts/system-tables/)（例如 `datalake_enriched_orders$lake$snapshots`）。

使用以下 SQL 直接查询 Paimon 中的快照信息：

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
-- 查询 Paimon 中的快照
SELECT snapshot_id, total_record_count FROM datalake_enriched_orders$lake$snapshots;
```

**示例输出：**

```shell
+-------------+--------------------+
| snapshot_id | total_record_count |
+-------------+--------------------+
|           1 |                650 |
+-------------+--------------------+
```

**说明：** 请确保等待所配置的 `datalake.freshness`（约 30 秒）完成后再查询快照，否则结果可能为空。

运行以下 SQL 对 Paimon 中的数据进行分析：

**Flink SQL**

```sql
-- 汇总 Paimon 中所有订单的总金额
SELECT sum(total_price) as sum_price FROM datalake_enriched_orders$lake;
```

**示例输出：**

```shell
+------------+
|  sum_price |
+------------+
| 1669519.92 |
+------------+
```

若要获取亚秒级新鲜度的查询结果，可直接查询原表名，系统将无缝联合 Fluss 与 Paimon 中的数据：

**Flink SQL**

```sql
-- 汇总 Fluss 与 Paimon 中所有订单的总金额
SELECT sum(total_price) as sum_price FROM datalake_enriched_orders;
```

查询结果类似如下：

```text
+------------+
|  sum_price |
+------------+
| 1777908.36 |
+------------+
```

你可以多次执行该实时分析查询；由于新数据正实时持续写入 Fluss，每次执行的结果都会随之变化。

分层后的文件遵循 Paimon 标准格式，因此也可无缝使用 [Spark](https://paimon.apache.org/docs/2.0/spark/quick-start/) 和 [Trino](https://paimon.apache.org/docs/2.0/ecosystem/trino/) 等其他计算引擎直接查询。

**Tab: Iceberg**

`datalake_enriched_orders` 表的数据同时保存在 Fluss（实时数据）和 Iceberg（历史数据）中。

查询 `datalake_enriched_orders` 表时，Fluss 会通过联合读取（Union Read）合并来自 Fluss 与 Iceberg 的数据，从而提供同时包含**实时**与**历史**数据的完整结果集。

如果你希望仅查询保存在 Iceberg 中的数据——以获得高性能访问且避免联合读取的开销——可以通过添加 `$lake` 后缀查询 `datalake_enriched_orders$lake` 表。该方式同时支持 Flink Iceberg 表源的全部优化和特性，包括 [系统表](https://iceberg.apache.org/docs/latest/flink-queries/#inspecting-tables)（例如 `datalake_enriched_orders$lake$snapshots`）。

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
-- 查询 Iceberg 中的快照
SELECT snapshot_id, operation FROM datalake_enriched_orders$lake$snapshots;
```

**示例输出：**

```shell
+---------------------+-----------+
|         snapshot_id | operation |
+---------------------+-----------+
| 7792523713868625335 |    append |
| 7960217942125627573 |    append |
+---------------------+-----------+
```

**说明：** 请确保等待所配置的 `datalake.freshness`（约 30 秒）完成后再查询快照，否则结果可能为空。

运行以下 SQL 对 Iceberg 中的数据进行分析：

**Flink SQL**

```sql
-- 汇总 Iceberg 中所有订单的总金额
SELECT sum(total_price) as sum_price FROM datalake_enriched_orders$lake;
```

**示例输出：**

```shell
+-----------+
| sum_price |
+-----------+
| 432880.93 |
+-----------+
```

若要获取亚秒级新鲜度的查询结果，可直接查询原表名，系统将无缝联合 Fluss 与 Iceberg 中的数据：

**Flink SQL**

```sql
-- 汇总所有订单的总金额（联合 Fluss 与 Iceberg 数据）
SELECT sum(total_price) as sum_price FROM datalake_enriched_orders;
```

**示例输出：**

```shell
+-----------+
| sum_price |
+-----------+
| 558660.03 |
+-----------+
```

你可以多次执行该实时分析查询；由于新数据正实时持续写入 Fluss，每次执行的结果都会随之变化。

分层后的文件遵循 Iceberg 标准格式，因此也可无缝使用 [Spark](https://iceberg.apache.org/docs/latest/spark-queries/) 和 [Trino](https://trino.io/docs/current/connector/iceberg.html) 等其他计算引擎直接查询。

### 退出 SQL Client

以下命令用于退出 Flink SQL Client：

**Flink SQL**

```sql
quit;
```

### 分层存储

你可以访问 [http://localhost:9001/](http://localhost:9001/) 并使用 `rustfsadmin` / `rustfsadmin` 登录，查看保存在分层存储中的文件。

## 清理环境

运行以下命令停止并清理所有容器：

```shell
docker compose down -v
```
