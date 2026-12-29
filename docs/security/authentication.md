<!-- Source: https://fluss.apache.org/docs/security/authentication/ -->

# 身份认证 (Authentication)

Fluss 提供可插拔的身份认证机制，允许用户根据自身安全需求配置客户端和服务端认证方式。

## 概览

Fluss 中的身份认证通过监听器（Listener）进行处理，每个连接会根据配置触发特定的认证协议。支持的机制包括：

- **PLAINTEXT**：默认值，不进行身份认证。
- **SASL**：基于 SASL（Simple Authentication and Security Layer，简单认证和安全层）的身份认证机制。目前仅支持 SASL/PLAIN，即通过用户名和密码进行认证。
- **自定义插件**：可通过接口扩展，用于企业级或第三方集成。

你可以在 `conf/server.yaml` 中通过 `security.protocol.map` 属性为不同监听器配置不同的认证协议。

## PLAINTEXT

PLAINTEXT 是 Fluss 默认使用的认证方式。它不执行任何身份验证，适用于以下场景：

- 本地开发与调试。
- 可信集群内部的通信。
- 无需访问控制的轻量级部署。

该模式不需要任何额外配置。

## SASL

该机制基于 SASL（Simple Authentication and Security Layer）身份认证。目前仅支持 SASL/PLAIN，即使用用户名和密码进行认证。推荐在生产环境中使用。

### SASL 服务端配置

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `security.sasl.enabled.mechanisms` | List | `PLAIN` | 以逗号分隔的启用 SASL 机制列表。目前仅支持 `PLAIN`（使用用户名和密码进行认证）。 |
| `security.sasl.listener.name.{listenerName}.plain.jaas.config` | String | `(none)` | 针对特定监听器和 PLAIN 机制的 JAAS 配置。 |
| `security.sasl.plain.jaas.config` | String | `(none)` | 针对所有使用 PLAIN 机制的监听器的全局 JAAS 配置。 |
| `security.sasl.plain.credentials` | Map | `(none)` | 格式为 `username:password` 的用户映射，例如 `admin:admin-secret,bob:bob-secret`。它是生成 PLAIN JAAS 配置的语法糖，支持无需重启即可动态更新。 |

> [!WARNING]
> 系统会按以下顺序尝试加载 JAAS 配置：
>
> 1. 监听器级别配置：`security.sasl.listener.name.{listenerName}.{mechanism}.jaas.config`
> 2. 机制级别全局配置：`security.sasl.{mechanism}.jaas.config`
> 3. 系统级回退：`-Djava.security.auth.login.config` JVM 启动参数

以下示例展示如何配置 9093 端口，要求用户 `admin` 和 `fluss` 使用 SASL/PLAIN 认证：

**conf/server.yaml**

```yaml
# port 9093 use SASL authentication for clients
bind.listeners: INTERNAL://localhost:9092, CLIENT://localhost:9093
advertised.listeners: CLIENT://host:9093,
security.protocol.map: CLIENT:SASL, INTERNAL:PLAINTEXT
internal.listener.name: INTERNAL
# use SASL/PLAIN
security.sasl.enabled.mechanisms: PLAIN
security.sasl.plain.jaas.config: org.apache.fluss.security.auth.sasl.plain.PlainLoginModule required user_admin="admin-pass" user_fluss="fluss-pass";
```

### 管理多个用户

你无需手动编写 JAAS 配置字符串，可以使用 Map 配置项 `security.sasl.plain.credentials` 声明用户。Fluss 会据此自动生成等价的 `security.sasl.plain.jaas.config`，因此上面的示例可以写为：

**conf/server.yaml**

```yaml
security.sasl.enabled.mechanisms: PLAIN
security.sasl.plain.credentials: admin:admin-pass,fluss:fluss-pass
```

用户名只能包含字母、数字和下划线，因为它们会成为 JAAS 配置键 `user_<username>` 的一部分。密码不能包含逗号、冒号、双引号、分号、反斜杠或控制字符，因为这些字符会破坏 Map 格式或生成的 JAAS 配置字符串。

与 `security.sasl.plain.jaas.config` 不同，该配置项属于[动态集群配置](https://fluss.apache.org/docs/maintenance/operations/updating-configs/#updating-cluster-configs)：你可以在运行中的集群上添加、修改和删除用户，变更会对所有服务器的新连接立即生效。

**Flink SQL**

```sql
-- 添加用户 "bob"
CALL sys.append_cluster_configs(
  config_pairs => 'security.sasl.plain.credentials', 'bob:bob-secret'
);

-- 删除用户 "bob"（传入的密码会被忽略，删除操作仅按用户名匹配）
CALL sys.subtract_cluster_configs(
  config_pairs => 'security.sasl.plain.credentials', 'bob:any-secret'
);
```

同时使用这两个配置项时，请注意以下几点：

- 在 `conf/server.yaml` 的 `security.sasl.plain.jaas.config` 中定义的用户仍然有效；`credentials` 映射会合并覆盖在其之上，用户名冲突时以 `credentials` 映射为准。因此，从映射中删除某个用户仅当该用户未同时在 `conf/server.yaml` 中定义时才会撤销其访问权限。
- 该映射仅作用于机制级别的全局 JAAS 配置。如果某个监听器单独设置了 `security.sasl.listener.name.{listenerName}.plain.jaas.config`，则会继续使用该监听器专属配置并忽略此映射。
- 回读配置时（例如通过 `sys.get_cluster_configs`），密码会被自动脱敏。

### SASL 客户端配置

客户端在连接 Fluss 服务端节点（Broker）时，必须指定相应的安全协议和认证机制。

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `client.security.protocol` | String | `PLAINTEXT` | 与服务端通信所使用的安全协议。目前仅支持 `PLAINTEXT` 和 `SASL`，配置值不区分大小写。 |
| `client.security.sasl.mechanism` | String | `PLAIN` | 用于身份认证的 SASL 机制。目前仅支持 `PLAIN`，未来将支持更多机制。 |
| `client.security.sasl.username` | String | `(none)` | 客户端 SASL JAAS 认证所使用的用户名。当客户端连接启用了 SASL 认证的 Fluss 集群时使用。若未提供，将从 `client.security.sasl.jaas.config` 指定的 JAAS 配置字符串中读取用户名。 |
| `client.security.sasl.password` | String | `(none)` | 客户端 SASL JAAS 认证所使用的密码。当客户端连接启用了 SASL 认证的 Fluss 集群时使用。若未提供，将从 `client.security.sasl.jaas.config` 指定的 JAAS 配置字符串中读取密码。 |
| `client.security.sasl.jaas.config` | String | `(none)` | SASL 的 JAAS 配置。若未设置，则回退到系统属性 `-Djava.security.auth.login.config`。 |

以下是使用 Flink SQL 创建 Catalog 时的客户端配置示例：

**Flink SQL**

```sql
CREATE CATALOG fluss_catalog WITH (
  'type' = 'fluss',
  'bootstrap.servers' = 'fluss-server-1:9123',
  'client.security.protocol' = 'SASL',
  'client.security.sasl.mechanism' = 'PLAIN',
  'client.security.sasl.username' = '<my-username>',
  'client.security.sasl.password' = '<my-password>',
);
```

## 扩展认证方式（面向开发者）

Fluss 通过插件架构支持自定义认证逻辑。

实现自定义认证器的步骤如下：

1. **实现 AuthenticationPlugin 接口**：为客户端逻辑实现 `ClientAuthenticationPlugin`，为服务端逻辑实现 `ServerAuthenticationPlugin`。
2. **服务端插件安装**：将插件打包为独立的 JAR 文件，并复制到 Fluss 服务端的插件目录：`<FLUSS_HOME>/plugins/<custom_auth_plugin>/`。服务端将在启动时自动加载该插件。
3. **客户端插件打包**：要在客户端启用插件功能，请将该插件 JAR 添加到应用程序的 classpath 中，使 Fluss 客户端能够在运行时自动发现该插件。
4. **配置所需协议**：
   - `security.protocol.map`：用于服务端监听器认证，使用 `org.apache.fluss.security.auth.AuthenticationPlugin#authProtocol()` 作为协议标识符。
   - `client.security.protocol`：用于客户端认证，使用 `org.apache.fluss.security.auth.AuthenticationPlugin#authProtocol()` 作为协议标识符。
