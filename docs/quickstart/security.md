<!-- Source: https://fluss.apache.org/docs/quickstart/security/ -->

# 几分钟内保护你的 Fluss 集群

本指南通过两个实用示例演示如何为 Fluss 集群配置安全机制：

1. 在部门内部为不同角色配置 Fluss 集群安全控制
2. 在 Fluss 集群中启用多租户隔离

这两个场景将帮助你掌握如何在实际业务中配置身份认证与授权、管理访问控制以及实现数据隔离。

## 示例 1：为不同角色配置 Fluss 安全控制

在本示例中，假设某部门内部有以下三个用户：

- `admin`：超级用户，拥有管理整个 Fluss 集群的权限。
- `developer`：允许读取和写入数据的用户。
- `consumer`：仅允许读取数据的用户。

### 环境准备

#### 前置条件

在开始之前，请确保你的机器上已安装 [Docker](https://docs.docker.com/engine/install/) 以及 [Docker Compose 插件](https://docs.docker.com/compose/install/linux/)。本指南中的所有命令均已在 Docker 27.4.0 和 Docker Compose v2.30.3 环境下测试通过。

> [!NOTE]
>
> 我们建议使用较新版本的 Docker 和 [Compose v2](https://docs.docker.com/compose/releases/migrate/)（Compose v1 经少量调整后也可能可用）。

#### 启动所需组件

我们将使用 `docker compose` 启动本教程所需的各个组件。

1. 为本指南创建一个工作目录。

```shell
mkdir fluss-quickstart-security
cd fluss-quickstart-security
```

2. 创建一个 `docker-compose.yml` 文件，内容如下：

```yaml
services:
  #begin Fluss cluster
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      - zookeeper
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://coordinator-server:0, CLIENT://coordinator-server:9123
        internal.listener.name: INTERNAL
        remote.data.dir: /tmp/fluss/remote-data
        # security properties
        security.protocol.map: CLIENT:SASL, INTERNAL:PLAINTEXT
        security.sasl.enabled.mechanisms: PLAIN
        security.sasl.plain.jaas.config: org.apache.fluss.security.auth.sasl.plain.PlainLoginModule required user_admin="admin-pass" user_developer="developer-pass" user_consumer="consumer-pass";
        authorizer.enabled: true
        super.users: User:admin
  tablet-server:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://tablet-server:0, CLIENT://tablet-server:9123
        internal.listener.name: INTERNAL
        tablet-server.id: 0
        kv.snapshot.interval: 0s
        data.dir: /tmp/fluss/data
        remote.data.dir: /tmp/fluss/remote-data
        # security properties
        security.protocol.map: CLIENT:SASL, INTERNAL:PLAINTEXT
        security.sasl.enabled.mechanisms: PLAIN
        security.sasl.plain.jaas.config: org.apache.fluss.security.auth.sasl.plain.PlainLoginModule required user_admin="admin-pass" user_developer="developer-pass" user_consumer="consumer-pass";
        authorizer.enabled: true
        super.users: User:admin
    volumes:
      - shared-tmpfs:/tmp/fluss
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
    volumes:
      - shared-tmpfs:/tmp/paimon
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
    volumes:
      - shared-tmpfs:/tmp/paimon
  #end

volumes:
  shared-tmpfs:
    driver: local
    driver_opts:
      type: "tmpfs"
      device: "tmpfs"
```

该 Docker Compose 环境包含以下容器：

- **Fluss 集群**：一个 Fluss `CoordinatorServer`、一个 Fluss `TabletServer` 和一个 `ZooKeeper` 服务。集群使用 SASL/PLAIN 进行用户身份认证，并定义了三个用户：`admin`、`developer` 和 `consumer`。其中 `admin` 被配置为 `super.users`，拥有 Fluss 集群的完整管理权限。
- **Flink 集群**：一个 Flink `JobManager` 和一个 Flink `TaskManager` 容器，用于执行查询。

3. 运行以下命令启动所有容器：

```shell
docker compose up -d
```

该命令会以后台分离模式自动启动 Docker Compose 配置中定义的所有容器。

统计正在运行的常驻容器数量：

```shell
docker compose ps --status running --quiet \
  coordinator-server tablet-server zookeeper jobmanager taskmanager | wc -l
```

预期输出为 `5`。如果输出结果小于 `5`，说明有容器启动失败，请运行 `docker compose ps -a` 进行排查。

你也可以访问 [http://localhost:8083/](http://localhost:8083/) 查看 Flink 是否正常运行。

### 进入 SQL-Client

首先，使用以下命令进入 Flink SQL CLI 容器：

```shell
docker compose exec jobmanager bin/sql-client.sh
```

### 为每个用户创建 Catalog

为三个用户分别创建对应的 Catalog：

**Flink SQL**

```sql
CREATE CATALOG admin_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'client.security.protocol' = 'SASL',
    'client.security.sasl.mechanism' = 'PLAIN',
    'client.security.sasl.username' = 'admin',
    'client.security.sasl.password' = 'admin-pass'
);
```

**Flink SQL**

```sql
CREATE CATALOG developer_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'client.security.protocol' = 'SASL',
    'client.security.sasl.mechanism' = 'PLAIN',
    'client.security.sasl.username' = 'developer',
    'client.security.sasl.password' = 'developer-pass'
);
```

**Flink SQL**

```sql
CREATE CATALOG consumer_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'client.security.protocol' = 'SASL',
    'client.security.sasl.mechanism' = 'PLAIN',
    'client.security.sasl.username' = 'consumer',
    'client.security.sasl.password' = 'consumer-pass'
);
```

### 为用户添加 ACL 权限

以 `admin` 用户身份添加 ACL 规则以授予权限：

允许 `developer` 用户读写数据：

```sql
CALL admin_catalog.sys.add_acl(
    resource => 'cluster', 
    permission => 'ALLOW',
    principal => 'User:developer', 
    operation => 'WRITE'
);

CALL admin_catalog.sys.add_acl(
    resource => 'cluster', 
    permission => 'ALLOW',
    principal => 'User:developer', 
    operation => 'READ'
);
```

允许 `consumer` 用户读取数据：

```sql
CALL admin_catalog.sys.add_acl(
    resource => 'cluster', 
    permission => 'ALLOW',
    principal => 'User:consumer', 
    operation => 'READ'
);
```

查看已配置的 ACL 规则：

```sql
CALL admin_catalog.sys.list_acl(
    resource => 'cluster'
);
```

输出类似如下：

```text
+---------------------------------------------------------------------------------------------+
|                                                                                      result |
+---------------------------------------------------------------------------------------------+
|  resource="cluster";permission="ALLOW";principal="User:developer";operation="READ";host="*" |
| resource="cluster";permission="ALLOW";principal="User:developer";operation="WRITE";host="*" |
|   resource="cluster";permission="ALLOW";principal="User:consumer";operation="READ";host="*" |
+---------------------------------------------------------------------------------------------+
3 rows in set
```

### 使用不同用户创建表

只有 `admin` 用户可以创建表：

```sql
-- 切换到 admin 用户上下文
USE CATALOG admin_catalog;

-- 使用 admin 凭证建表
CREATE TABLE fluss_order (
    `order_key`  INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    PRIMARY KEY (`order_key`) NOT ENFORCED
);
```

**输出：**

```text
[INFO] Execute statement succeeded.
```

`developer` 用户无法创建表：

```sql
-- 切换到 developer 用户上下文
USE CATALOG developer_catalog;

-- 使用 developer 凭证建表
CREATE TABLE fluss_order1(
    `order_key`  INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    PRIMARY KEY (`order_key`) NOT ENFORCED
);
```

**输出：**

```text
[ERROR] Could not execute SQL statement. Reason:
org.apache.fluss.exception.AuthorizationException: Principal FlussPrincipal{name='developer', type='User'} have no authorization to operate CREATE on resource Resource{type=DATABASE, name='fluss'} 
```

`consumer` 用户同样无法创建表：

```sql
-- 切换到 consumer 用户上下文
USE CATALOG consumer_catalog;

-- 使用 consumer 凭证建表
CREATE TABLE fluss_order2(
    `order_key`  INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    PRIMARY KEY (`order_key`) NOT ENFORCED
);
```

**输出：**

```text
[ERROR] Could not execute SQL statement. Reason:
org.apache.fluss.exception.AuthorizationException: Principal FlussPrincipal{name='consumer', type='User'} have no authorization to operate CREATE on resource Resource{type=DATABASE, name='fluss'} 
```

### 写入数据

使用 `developer` 用户写入数据：

```sql
-- 切换到 developer 用户上下文
USE CATALOG developer_catalog;

-- 使用 developer 凭证写入数据
INSERT INTO fluss_order VALUES (1, 1.0);
```

在 Flink UI 中可以看到该作业成功完成。

尝试使用 `consumer` 用户写入数据会在 Flink UI 中失败：

```sql
-- 切换到 consumer 用户上下文
USE CATALOG consumer_catalog;

-- 使用 consumer 凭证写入数据
INSERT INTO fluss_order VALUES (1, 1.0);
```

**输出：**

```text
Caused by: java.util.concurrent.CompletionException: org.apache.fluss.exception.AuthorizationException: No WRITE permission among all the tables: [fluss.fluss_order]
```

### 读取数据

使用 `consumer` 用户读取数据：

```sql
SET 'execution.runtime-mode' = 'batch';
-- 使用 tableau 结果展示模式
SET 'sql-client.execution.result-mode' = 'tableau';
    
-- 切换到 consumer 用户上下文
USE CATALOG consumer_catalog;
-- 使用 consumer 凭证读取数据
SELECT * FROM `consumer_catalog`.`fluss`.`fluss_order` LIMIT 10;
```

**输出：**

```text
+-----------+-------------+
| order_key | total_price |
+-----------+-------------+
|         1 |        1.00 |
+-----------+-------------+
1 row in set (5.27 seconds)
```

使用 `developer` 用户读取数据也会获得相同的结果：

```sql
SET 'execution.runtime-mode' = 'batch';
-- 使用 tableau 结果展示模式
SET 'sql-client.execution.result-mode' = 'tableau';
-- 切换到 developer 用户上下文
USE CATALOG developer_catalog;

-- 使用 developer 凭证读取数据
SELECT * FROM `developer_catalog`.`fluss`.`fluss_order` LIMIT 10;
```

## 示例 2：Fluss 集群中的多租户隔离

本示例演示如何在 Fluss 集群中启用多租户隔离。

我们将演示两个部门——`marketing` 和 `finance`——各自拥有专属数据库。集群包含以下用户：

- `admin`：拥有全部权限的超级用户。
- `marketing`：仅能访问 `marketing_db` 数据库的用户。
- `finance`：仅能访问 `finance_db` 数据库的用户。

### 环境准备

所有步骤与示例 1 相同，只需更新 JAAS 配置以包含新的用户列表：

```yaml
services:
  #begin Fluss cluster
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      - zookeeper
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://coordinator-server:0, CLIENT://coordinator-server:9123
        internal.listener.name: INTERNAL
        remote.data.dir: /tmp/fluss/remote-data
        # security properties
        security.protocol.map: CLIENT:SASL, INTERNAL:PLAINTEXT
        security.sasl.enabled.mechanisms: PLAIN
        security.sasl.plain.jaas.config: org.apache.fluss.security.auth.sasl.plain.PlainLoginModule required user_admin="admin-pass" user_marketing="marketing-pass" user_finance="finance-pass";
        authorizer.enabled: true
        super.users: User:admin
  tablet-server:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: INTERNAL://tablet-server:0, CLIENT://tablet-server:9123
        internal.listener.name: INTERNAL
        tablet-server.id: 0
        kv.snapshot.interval: 0s
        data.dir: /tmp/fluss/data
        remote.data.dir: /tmp/fluss/remote-data
        # security properties
        security.protocol.map: CLIENT:SASL, INTERNAL:PLAINTEXT
        security.sasl.enabled.mechanisms: PLAIN
        security.sasl.plain.jaas.config: org.apache.fluss.security.auth.sasl.plain.PlainLoginModule required user_admin="admin-pass" user_marketing="marketing-pass" user_finance="finance-pass";
        authorizer.enabled: true
        super.users: User:admin
    volumes:
      - shared-tmpfs:/tmp/fluss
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
    volumes:
      - shared-tmpfs:/tmp/paimon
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
    volumes:
      - shared-tmpfs:/tmp/paimon
  #end
volumes:
  shared-tmpfs:
    driver: local
    driver_opts:
      type: "tmpfs"
      device: "tmpfs"
```

### 进入 SQL-Client

首先，使用以下命令进入 Flink SQL CLI 容器：

```shell
docker compose exec jobmanager bin/sql-client.sh
```

### 为每个用户创建 Catalog

为 `admin`、`marketing` 和 `finance` 用户分别创建 Catalog：

**Flink SQL**

```sql
CREATE CATALOG admin_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'client.security.protocol' = 'SASL',
    'client.security.sasl.mechanism' = 'PLAIN',
    'client.security.sasl.username' = 'admin',
    'client.security.sasl.password' = 'admin-pass'
);
```

**Flink SQL**

```sql
CREATE CATALOG marketing_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'client.security.protocol' = 'SASL',
    'client.security.sasl.mechanism' = 'PLAIN',
    'client.security.sasl.username' = 'marketing',
    'client.security.sasl.password' = 'marketing-pass'
);
```

**Flink SQL**

```sql
CREATE CATALOG finance_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123',
    'client.security.protocol' = 'SASL',
    'client.security.sasl.mechanism' = 'PLAIN',
    'client.security.sasl.username' = 'finance',
    'client.security.sasl.password' = 'finance-pass'
);
```

### 创建数据库并设置 ACL

以 `admin` 用户身份创建两个数据库并分配相应的 ACL 权限：

**Flink SQL**

```sql
CREATE DATABASE `admin_catalog`.`marketing_db`;
CALL admin_catalog.sys.add_acl(
    resource => 'cluster.marketing_db', 
    permission => 'ALLOW',
    principal => 'User:marketing', 
    operation => 'ALL'
);

CREATE DATABASE `admin_catalog`.`finance_db`;
CALL admin_catalog.sys.add_acl(
    resource => 'cluster.finance_db', 
    permission => 'ALLOW',
    principal => 'User:finance', 
    operation => 'ALL'
);
```

查看已配置的 ACL 规则：

```sql
CALL admin_catalog.sys.list_acl(
    resource => 'ANY'
);
```

输出类似如下：

```text
+--------------------------------------------------------------------------------------------------------+
|                                                                                                 result |
+--------------------------------------------------------------------------------------------------------+
| resource="cluster.marketing_db";permission="ALLOW";principal="User:marketing";operation="ALL";host="*" |
|     resource="cluster.finance_db";permission="ALLOW";principal="User:finance";operation="ALL";host="*" |
+--------------------------------------------------------------------------------------------------------+
2 rows in set
```

### 数据库可见性粒度

`marketing` 用户只能看到 `marketing_db` 数据库：

**Flink SQL**

```sql
-- 切换到 marketing 用户上下文
USE CATALOG marketing_catalog;
-- 使用 marketing 凭证查看数据库列表
SHOW DATABASES;
```

**输出：**

```text
+---------------+
| database name |
+---------------+
|  marketing_db |
+---------------+
1 row in set
```

`finance` 用户只能看到 `finance_db` 数据库：

**Flink SQL**

```sql
-- 切换到 finance 用户上下文
USE CATALOG finance_catalog;
-- 使用 finance 凭证查看数据库列表
SHOW DATABASES;
```

**输出：**

```text
+---------------+
| database name |
+---------------+
|    finance_db |
+---------------+
1 row in set
```

`marketing` 用户可以在自己的数据库中执行操作：

**Flink SQL**

```sql
-- 切换到 marketing 用户上下文
USE CATALOG marketing_catalog;
-- 使用 marketing 凭证建表
CREATE TABLE `marketing_db`.`order` (
    `order_key`  INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    PRIMARY KEY (`order_key`) NOT ENFORCED
);
```

**输出：**

```text
[INFO] Execute statement succeeded.
```

`finance` 用户无法访问 `marketing_db` 数据库：

**Flink SQL**

```sql
-- 切换到 finance 用户上下文
USE CATALOG finance_catalog;
-- 使用 finance 凭证尝试在 marketing_db 中建表
CREATE TABLE `marketing_db`.`order` (
    `order_key`  INT NOT NULL,
    `total_price` DECIMAL(15, 2),
    PRIMARY KEY (`order_key`) NOT ENFORCED
);
```

**输出：**

```text
[ERROR] Could not execute SQL statement. Reason:
org.apache.fluss.exception.AuthorizationException: Principal FlussPrincipal{name='finance', type='User'} have no authorization to operate CREATE on resource Resource{type=DATABASE, name='marketing_db'} 
```
