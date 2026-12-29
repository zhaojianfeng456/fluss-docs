<!-- Source: https://fluss.apache.org/docs/security/authorization/ -->

# 授权与 ACL

## 配置

Fluss 提供了一个可插拔的授权框架，使用访问控制列表（Access Control Lists，ACLs）来判断给定的 `FlussPrincipal` 是否被允许在特定资源上执行某项操作。

| 选项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| authorizer.enabled | Boolean | false | 指定是否启用授权功能。 |
| authorizer.type | String | default | 指定用于访问控制的授权器类型。该值对应授权插件的标识符。默认值为 `default`，表示内置的授权器实现。可以通过提供匹配的插件标识符来实现自定义授权器。 |

## ACL 核心组件

Fluss 使用访问控制列表（ACL）机制，在集群、数据库和表等资源上强制实施细粒度权限控制。这使得管理员能够定义谁（主体，Principals）可以对哪些对象（资源，Resources）执行哪些操作（操作，Operations）。

Fluss ACL 的通用定义格式为：

```text
Principal {P} is Allowed Operation {O} From Host {H} on any Resource {R}.
```

### 资源（Resource）

在 Fluss 中，资源表示可以应用访问控制的对象。**资源按层级结构组织**，支持细粒度权限管理以及从更高层级作用域继承权限（例如，数据库级权限适用于该数据库中的所有表）。

主要有三种资源类型：

| 资源类型 | 资源名称格式示例 | 说明 |
| --- | --- | --- |
| Cluster | cluster | 集群资源表示整个 Fluss 集群，用于集群级权限控制。 |
| Database | default_db | 数据库资源表示 Fluss 集群中的特定数据库，用于数据库级权限控制。 |
| Table | default_db.default_table | 表资源表示数据库中的特定表，用于表级权限控制。 |

该层级结构遵循以下模式：

```text
Cluster
 └── Database
     └── Table
```

### 操作（Operation）

在 Fluss 中，`OperationType` 定义了主体（用户或角色）尝试对资源（集群、数据库或表）执行的操作类型。

| 操作类型 | 说明 |
| --- | --- |
| `ANY` | 匹配任意操作类型，仅用于过滤器或查询中匹配 ACL 条目。授予实际权限时不应使用该类型。 |
| `ALL` | 授予对资源执行所有操作的权限。 |
| `READ` | 允许从资源读取数据（例如查询表）。 |
| `WRITE` | 允许向资源写入数据（例如向表中插入或更新数据）。 |
| `CREATE` | 允许创建新资源（例如创建新数据库或表）。 |
| `DROP` | 允许删除资源（例如删除数据库或表）。 |
| `ALTER` | 允许修改资源结构（例如修改表的 Schema）。 |
| `DESCRIBE` | 允许描述资源（例如获取表的元数据）。 |

Fluss 实现了权限继承模型，其中某些操作隐含包含其他操作。这有助于避免显式授予每一项底层权限，从而减少 ACL 规则的冗余。

- `ALL` 隐含所有其他操作。
- `READ`、`WRITE`、`CREATE`、`DROP`、`ALTER` 各自隐含 `DESCRIBE`。

### Fluss Principal

`FlussPrincipal` 是 Fluss 安全架构中的核心概念。它表示已认证实体（如用户或服务）的身份，是认证与授权之间的核心桥梁。一旦客户端通过受支持的机制（例如 SASL/PLAIN、Kerberos）成功认证，系统就会创建一个 `FlussPrincipal` 来表示该客户端的身份。该主体随后在整个系统中用于访问控制决策，将“用户是谁”与“允许其执行什么操作”关联起来。

主体类型（Principal Type）表示主体的类别（例如 `"User"`、`"Group"`、`"Role"`），而名称（Name）标识该类别中的具体实体。默认情况下，简单授权器使用 `"User"` 作为主体类型，但自定义授权器可以对其进行扩展，以支持基于角色或基于用户组的访问控制列表（ACL）。使用示例：

- `new FlussPrincipal("admin", "User")` —— 标准用户主体。
- `new FlussPrincipal("admins", "Group")` —— 用于授权的基于用户组的主体。

## 协议对应的操作与资源

下表汇总了当前公开的协议及其与 ACL 操作和资源类型的对应关系。`None` 表示该协议不执行 ACL 授权检查。

| 协议 | 操作 | 资源 | 说明 |
| --- | --- | --- | --- |
| API_VERSIONS | None | None | 列出支持的 API 和版本。 |
| CREATE_DATABASE | CREATE | Cluster |  |
| DROP_DATABASE | DROP | Database |  |
| LIST_DATABASES | DESCRIBE | Database | 仅返回用户有权限访问的数据库。 |
| DATABASE_EXISTS | DESCRIBE | Database | 如果用户缺乏权限，则返回 `false`。出于兼容性考虑，默认数据库不受限制。 |
| GET_DATABASE_INFO | DESCRIBE | Database |  |
| ALTER_DATABASE | ALTER | Database |  |
| CREATE_TABLE | CREATE | Database |  |
| DROP_TABLE | DROP | Table |  |
| ALTER_TABLE | ALTER | Table |  |
| GET_TABLE_INFO | DESCRIBE | Table |  |
| GET_TABLE_SCHEMA | DESCRIBE | Table |  |
| TABLE_EXISTS | DESCRIBE | Table | 如果用户缺乏权限，则返回 `false`。 |
| LIST_TABLES | DESCRIBE | Table | 仅返回用户有权限访问的表。 |
| LIST_PARTITION_INFOS | DESCRIBE | Table | 需要对所属表的权限。不检查分区级 ACL。 |
| GET_METADATA | DESCRIBE | Table | 仅返回用户有权限访问的元数据。 |
| GET_LATEST_KV_SNAPSHOTS | DESCRIBE | Table |  |
| GET_KV_SNAPSHOT_METADATA | DESCRIBE | Table |  |
| GET_LAKE_SNAPSHOT | DESCRIBE | Table |  |
| LIST_REMOTE_LOG_MANIFESTS | DESCRIBE | Table |  |
| LIST_KV_SNAPSHOTS | DESCRIBE | Table |  |
| PRODUCE_LOG | WRITE | Table |  |
| FETCH_LOG | READ | Table | 普通客户端拉取需要 `READ` 权限；副本 Follower 拉取视为内部请求。 |
| PUT_KV | WRITE | Table |  |
| LOOKUP | READ 或 WRITE | Table | 普通点查需要 `READ`；带 `insertIfNotExists` 的点查需要 `WRITE`。 |
| PREFIX_LOOKUP | READ | Table |  |
| LIMIT_SCAN | READ | Table |  |
| SCAN_KV | READ | Table | 开启扫描需要对表拥有 `READ` 权限。 |
| GET_TABLE_STATS | READ | Table |  |
| LIST_OFFSETS | DESCRIBE | Table |  |
| INIT_WRITER | WRITE | Table | 只要用户对请求的任意一张表拥有 `WRITE` 权限即通过授权。 |
| CREATE_PARTITION | WRITE | Table |  |
| DROP_PARTITION | WRITE | Table |  |
| CREATE_ACLS | ALL | 目标资源 | 需要对正在创建 ACL 的资源拥有 `ALL` 权限。对于表 ACL，最小授权粒度为数据库。 |
| DROP_ACLS | ALL | 目标资源 | 需要对每个匹配的资源拥有 `ALL` 权限。对于表 ACL，最小授权粒度为数据库。 |
| LIST_ACLS | DESCRIBE | 目标资源 | 仅返回用户具有 `DESCRIBE` 权限的资源上的 ACL。 |
| DESCRIBE_CLUSTER_CONFIGS | DESCRIBE | Cluster |  |
| ALTER_CLUSTER_CONFIGS | ALTER | Cluster |  |
| ADD_SERVER_TAG | ALTER | Cluster |  |
| ADD_SERVER_TAG_BY_RACK | ALTER | Cluster | 如果没有已注册的 TabletServer 匹配，仍会检查授权，请求作为空操作（no-op）成功返回。 |
| REMOVE_SERVER_TAG | ALTER | Cluster |  |
| REMOVE_SERVER_TAG_BY_RACK | ALTER | Cluster | 如果没有已注册的 TabletServer 匹配，仍会检查授权，请求作为空操作（no-op）成功返回。 |
| REBALANCE | WRITE | Cluster |  |
| LIST_REBALANCE_PROGRESS | DESCRIBE | Cluster |  |
| CANCEL_REBALANCE | WRITE | Cluster |  |
| GET_CLUSTER_HEALTH | DESCRIBE | Cluster |  |
| REGISTER_PRODUCER_OFFSETS | WRITE | Table | 需要对请求中的所有表拥有 `WRITE` 权限。 |
| GET_PRODUCER_OFFSETS | READ | Table | 没有 `READ` 权限的表的 Offset 会被过滤掉。 |
| DELETE_PRODUCER_OFFSETS | WRITE | Table | 需要对 Producer Offset Snapshot 中的所有表拥有 `WRITE` 权限。 |
| ACQUIRE_KV_SNAPSHOT_LEASE | READ | Table | 需要对请求中的所有表拥有 `READ` 权限。 |
| RELEASE_KV_SNAPSHOT_LEASE | READ | Table | 需要对请求中的所有表拥有 `READ` 权限。 |
| DROP_KV_SNAPSHOT_LEASE | READ | Table | 需要对租约持有的所有表拥有 `READ` 权限。 |
| GET_FILESYSTEM_SECURITY_TOKEN | None | None | 目前该协议未强制执行 ACL。 |

## ACL 操作

Fluss 提供了 Flink SQL 接口，通过 Flink `CALL` 语句管理访问控制列表（ACL）。这使得管理员和用户能够动态控制主体（用户或角色）在集群、数据库和表等各类资源上的访问权限。

### 添加 ACL

通用语法为：

**Flink SQL**

```sql
-- 推荐：使用命名参数（仅 Flink 1.19 及以上版本支持）
CALL [catalog].sys.add_acl(
    resource => '[resource]',
    permission => 'ALLOW',
    principal => '[principal_type:principal_name]',
    operation  => '[operation_type]',
    host => '[host]'
);
     
-- 使用位置参数
CALL [catalog].sys.add_acl(
    '[resource]', 
    '[permission]',
    '[principal_type:principal_name]', 
    '[operation_type]',
    '[host]'
);
```

| 参数 | 是否必需 | 说明 |
| --- | --- | --- |
| resource | 是 | 应用 ACL 的资源（例如 `cluster`、`cluster.db1`、`cluster.db1.table1`）。 |
| permission | 是 | 在该资源上授予主体的权限。目前仅支持 `ALLOW`。 |
| principal | 是 | 应用 ACL 的主体（例如 `User:alice`、`Role:admin`）。 |
| operation | 是 | 允许主体在该资源上执行的操作（例如 `READ`、`WRITE`、`CREATE`、`DROP`、`ALTER`、`DESCRIBE`、`ALL`）。`ANY` 仅用于过滤，添加 ACL 时不应使用。 |
| host | 否 | 应用 ACL 的主机（例如 `127.0.0.1`）。如未指定，ACL 适用于所有主机（等同于 `*`）。 |

### 移除 ACL

通用语法为：

**Flink SQL**

```sql
-- 推荐：使用命名参数（仅 Flink 1.19 及以上版本支持）
CALL [catalog].sys.drop_acl(
    resource => '[resource]',
    permission => 'ALLOW',
    principal => '[principal_type:principal_name]',
    operation  => '[operation_type]',
    host => '[host]'
);
     
-- 使用位置参数
CALL [catalog].sys.drop_acl(
    '[resource]', 
    '[permission]',
    '[principal_type:principal_name]', 
    '[operation_type]',
    '[host]'
);
```

| 参数 | 是否必需 | 说明 |
| --- | --- | --- |
| resource | 否 | 要匹配的资源（例如 `cluster`、`cluster.db1`、`cluster.db1.table1`）。如未指定，匹配所有资源（等同于 `ANY`）。 |
| permission | 否 | 要匹配的权限（例如 `ALLOW`、`ANY`）。如未指定，匹配所有权限（等同于 `ANY`）。 |
| principal | 否 | 要匹配的主体（例如 `User:alice`、`Role:admin`）。如未指定，匹配所有主体（等同于 `ANY`）。 |
| operation | 否 | 要匹配的操作（例如 `READ`、`WRITE`、`CREATE`、`DROP`、`ALTER`、`DESCRIBE`、`ANY`、`ALL`）。如未指定，匹配所有操作（等同于 `ANY`）。 |
| host | 否 | 要匹配的主机（例如 `127.0.0.1`）。如未指定，匹配所有主机（等同于 `ANY`）。 |

### 列出 ACL

列出 ACL 将返回符合指定条件的 ACL 列表。通用语法为：

**Flink SQL**

```sql
-- 推荐：使用命名参数（仅 Flink 1.19 及以上版本支持）
CALL [catalog].sys.list_acl(
    resource => '[resource]',
    permission => 'ALLOW',
    principal => '[principal_type:principal_name]',
    operation  => '[operation_type]',
    host => '[host]'
);
     
-- 使用位置参数
CALL [catalog].sys.list_acl(
    '[resource]', 
    '[permission]',
    '[principal_type:principal_name]', 
    '[operation_type]',
    '[host]'
);
```

| 参数 | 是否必需 | 说明 |
| --- | --- | --- |
| resource | 否 | 要匹配的资源（例如 `cluster`、`cluster.db1`、`cluster.db1.table1`）。如未指定，匹配所有资源（等同于 `ANY`）。 |
| permission | 否 | 要匹配的权限（例如 `ALLOW`、`ANY`）。如未指定，匹配所有权限（等同于 `ANY`）。 |
| principal | 否 | 要匹配的主体（例如 `User:alice`、`Role:admin`）。如未指定，匹配所有主体（等同于 `ANY`）。 |
| operation | 否 | 要匹配的操作（例如 `READ`、`WRITE`、`CREATE`、`DROP`、`ALTER`、`DESCRIBE`、`ANY`、`ALL`）。如未指定，匹配所有操作（等同于 `ANY`）。 |
| host | 否 | 要匹配的主机（例如 `127.0.0.1`）。如未指定，匹配所有主机（等同于 `ANY`）。 |

## 扩展授权方法（面向开发者）

Fluss 通过插件架构支持自定义授权逻辑。

实现自定义授权逻辑的步骤：

1. **实现 `AuthorizationPlugin` 接口**。
2. **服务端插件安装**：将插件打包为独立的 JAR 文件，并将其复制到 Fluss 服务端的插件目录：`<FLUSS_HOME>/plugins/<custom_auth_plugin>/`。服务端启动时会自动加载该插件。
3. **配置所需协议**：在 Fluss 服务端配置文件中，将 `org.apache.fluss.server.authorizer.AuthorizationPlugin.identifier` 设置为 `authorizer.type` 的值。

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速上手](https://fluss.apache.org/docs/quickstart/flink/)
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

- [演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [发行版](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称及羽毛徽标均为 Apache 软件基金会（Apache Software Foundation）在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他标志可能是其各自所有者的商标或注册商标。
