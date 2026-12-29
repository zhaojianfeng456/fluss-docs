<!-- Source: https://fluss.apache.org/docs/security/overview/ -->

# 安全概览

Fluss 提供了一套基于两大核心组件的综合安全模型：

- **[认证（Authentication）](https://fluss.apache.org/docs/security/authentication/)**：验证客户端身份的过程
- **[授权（Authorization）](https://fluss.apache.org/docs/security/authorization/)**：控制该身份可以访问哪些资源以及可以执行哪些操作

默认情况下，Fluss 不启用这两项功能，这意味着所有客户端都可以在无需验证或限制的情况下访问系统。虽然这便于开发和测试，但由于存在潜在的安全风险，并不适合生产环境。

Fluss 为认证和授权均提供了**可插拔机制**，允许用户根据自身需求定制安全策略。

## Fluss 中的认证工作原理

### 什么是认证？

认证是识别谁正在尝试访问系统的过程。

当客户端（如应用程序或用户）连接到 Fluss 时，必须使用受支持的方法之一证明其身份。Fluss 目前支持：

- `PLAINTEXT`：无认证（默认）。仅适用于内部或开发环境。
- `SASL`：基于 SASL（Simple Authentication and Security Layer，简单认证与安全层）的认证机制。目前仅支持 SASL/PLAIN，即使用用户名和密码进行认证。
- 自定义插件：可通过插件扩展，用于企业级或第三方系统集成。

### 基于监听器的安全配置

在 Fluss 中，监听器（Listener）指服务端用于监听来自客户端或内部服务传入连接的网络端点。每个监听器都关联一个名称（如 `CLIENT`、`INTERNAL`）以及一个地址/端口绑定。

监听器使 Fluss 服务端（TabletServer 和 CoordinatorServer）能够支持具有不同用途和安全要求的多个连接端点：一个监听器可用于服务端之间的内部通信，而其他监听器可暴露给外部客户端并要求使用不同的认证协议。这种灵活性使运维人员能够针对每个监听器应用不同的安全协议，根据连接来源确保恰当的安全防护级别。

服务端监听器配置：

| 选项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| bind.listeners | String | FLUSS://localhost:9123 | 服务端绑定并接收连接的网络地址和端口。该项定义了服务端监听传入请求的网卡接口和端口。格式为 `listener_name://host:port`，可指定多个地址并用逗号分隔。将 `host` 设为 `0.0.0.0` 会绑定到所有可用网卡接口，这在生产环境中存在安全风险，不建议用于生产。`listener_name` 用作配置中该地址的标识符。例如，`internal.listener.name` 指定用于服务端内部通信的地址。如果配置了多个地址，请确保 `listener_name` 值唯一。 |
| advertised.listeners | String | (无) | 对外公布的供客户端连接的地址和端口。在分布式环境中，当绑定地址无法从外部直接访问时必须配置该项。格式与 `bind.listeners` 一致（`listener_name://host:port`）。如果未显式配置，默认与 `bind.listeners` 的值相同。 |
| internal.listener.name | String | FLUSS | 用于服务端内部通信的监听器名称。 |
| security.protocol.map | Map | (无) | 定义每个监听器所使用认证协议的映射。格式为 `listenerName1:protocol1,listenerName2:protocol2`，例如 `CLIENT:SASL, INTERNAL:PLAINTEXT`。每个监听器都可以关联特定的认证协议。未包含在映射中的监听器默认使用 `PLAINTEXT`，即不需要认证。目前仅支持 `PLAINTEXT` 和 `SASL/PLAIN`。 |

以下是服务端配置示例：

**conf/server.yaml**

```yaml
bind.listeners: INTERNAL://localhost:9092, CLIENT://localhost:9093
advertised.listeners: CLIENT://node1:9093
security.protocol.map: CLIENT:SASL, INTERNAL:PLAINTEXT
internal.listener.name: INTERNAL
```

在此示例中：

- 端口 **9092（INTERNAL）** 用于内部通信，采用 `PLAINTEXT`（无需认证）。
- 端口 **9093（CLIENT）** 要求使用 `SASL/PLAIN` 认证以保障客户端安全访问，并对外暴露外部地址 `node1` 供外部连接。

每个连接都必须使用 `security.protocol.map` 中定义的协议。如果客户端尝试使用错误的协议连接，认证将会失败。

### 服务端认证属性

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| security.protocol.map | 定义每个监听器所使用认证协议的映射。格式为 `listenerName1:protocol1,listenerName2:protocol2`，例如 `CLIENT:SASL, INTERNAL:PLAINTEXT`。 | (无) |
| `security.{protocol}.*` | 特定协议的配置属性。例如用于 SASL 认证设置的 `security.sasl.jaas.config`。 | (无) |

### 客户端认证属性

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| client.security.protocol | 与服务端通信所用的安全协议。目前仅支持 `PLAINTEXT` 和 `SASL`，配置值不区分大小写。 | PLAINTEXT |
| `client.security.{protocol}.*` | 特定认证协议的客户端配置属性。例如 `client.security.sasl.jaas.config`。 | (无) |

## Fluss 中的授权工作原理

### 什么是授权？

授权决定**已通过认证的用户被允许执行哪些操作**。即使认证成功，用户也可能没有权限执行某些操作（如读取或写入数据）。

Fluss 使用**访问控制列表（Access Control Lists，ACLs）**为特定用户或角色定义权限。这些规则可以在不同层级上进行设置，例如表、数据库或集群层级。

例如：

- 用户 `admin` 可能拥有对所有表的完全读写权限。
- 用户 `guest` 可能仅被允许从特定表中消费消息。

### Fluss Principal —— 认证与授权之间的桥梁

一旦客户端认证成功，Fluss 会创建一个 **Fluss Principal**，用于表示已认证的身份。该 **Fluss Principal** 会在整个系统的授权检查中使用。

主体类型（Principal Type）表示主体的类别（例如 `"User"`、`"Group"`、`"Role"`），而名称（Name）标识该类别中的具体实体。默认情况下，简单授权器使用 `"User"` 作为主体类型，但自定义授权器可以对其进行扩展，以支持基于角色或基于用户组的访问控制列表（ACL）。使用示例：

- `new FlussPrincipal("admin", "User")` —— 标准用户主体。
- `new FlussPrincipal("admins", "Group")` —— 用于授权的基于用户组的主体。

### 启用授权并指定超级用户

Fluss 提供了一个可插拔的授权框架，使用访问控制列表（ACL）来判断给定的 Fluss Principal 是否被允许在特定资源上执行某项操作。要启用授权，需要配置以下属性：

| 选项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| authorizer.enabled | Boolean | false | 指定是否启用授权功能。 |
| authorizer.type | String | default | 指定用于访问控制的授权器类型。该值对应授权插件的标识符。默认值为 `default`，表示内置的授权器实现。可以通过提供匹配的插件标识符来实现自定义授权器。 |
| super.users | String | (无) | 以分号分隔的超级用户列表，超级用户对所有操作和资源拥有不受限制的访问权限。注意分隔符为分号（因为 SSL 用户名可能包含逗号），每个超级用户应按 `principal_type:principal_name` 格式指定，例如 `User:admin;User:bob`。此配置对于定义系统中的管理权限至关重要。 |

## 客户端建立连接时的安全工作流程

本节详细介绍客户端从建立连接开始在 Fluss 中经历的完整安全工作流程，涵盖认证和授权两个阶段。

1. **客户端与服务端建立连接**：客户端（如 Flink 作业、生产者或消费者）向 Fluss 服务端端点（即监听器）发起连接。每个监听器都有一个名称（例如 `CLIENT`、`INTERNAL`），并关联特定的 `host:port` 绑定。
2. **选择认证协议**：Fluss 根据 `security.protocol.map` 中的配置，为客户端所连接的监听器选择对应的认证协议。例如：

```yaml
security.protocol.map: CLIENT:SASL, INTERNAL:PLAINTEXT
```

如果客户端连接到 `CLIENT` 监听器，将使用 SASL 认证。

3. **认证过程**：客户端使用选定的认证方法提交凭据。对于 SASL/PLAIN，通常包含用户名和密码。如果凭据有效且认证成功，客户端即可继续执行后续操作；否则连接将被拒绝，并返回认证错误。
4. **创建 Fluss Principal**：认证成功后，Fluss 会创建一个 `FlussPrincipal`，表示已认证用户的身份。
5. **执行授权检查**：在允许任何操作（如生产或消费数据）之前，Fluss 会根据配置的 ACL 规则检查该 Fluss Principal 是否有权限执行该操作。
6. **向客户端返回响应**：如果授权检查通过，客户端即可继续执行其预期操作（例如读取或写入数据）；如果检查失败，则返回授权错误。
