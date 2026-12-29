<!-- Source: https://fluss.apache.org/docs/install-deploy/deploying-with-helm/ -->

# 使用 Helm Charts 部署

本页介绍如何使用 Helm Charts 在 Kubernetes 上部署 Fluss 集群。该 Chart 会创建一个包含 CoordinatorServer 和 TabletServer 组件的分布式流存储系统。

## 前置条件

在安装 Fluss Helm Chart 之前，请确保你已具备：

- Kubernetes
- Helm
- **本地开发**：Minikube 和 Docker（参阅 [使用 Minikube 在本地运行 Fluss](#使用-minikube-在本地运行-fluss)）

> [!NOTE]
>
> Fluss 集群部署需要一个正在运行的 ZooKeeper 集群。为了提供部署灵活性并便于复用现有基础设施，Fluss Helm Chart 未内置 ZooKeeper 集群。如果你尚未运行 ZooKeeper，本安装文档提供了使用 Bitnami Helm Chart 部署 ZooKeeper 的说明。

## 支持的版本

| 组件 | 最低版本 | 推荐版本 |
| --- | --- | --- |
| [Kubernetes](https://kubernetes.io) | v1.19+ | v1.25+ |
| [Helm](https://helm.sh) | v3.8.0+ | v3.18.6+ |
| [ZooKeeper](https://zookeeper.apache.org) | v3.6+ | v3.8+ |
| [Apache Fluss](https://fluss.apache.org/docs/)（容器镜像） | 1.0.0 | 1.0.0 |
| [Minikube](https://minikube.sigs.k8s.io)（本地开发） | v1.25+ | v1.32+ |
| [Docker](https://docs.docker.com/)（本地开发） | v20.10+ | v24.0+ |

## 安装

### 使用 Minikube 在本地运行 Fluss

对于本地测试和开发，你可以在 Minikube 上部署 Fluss。这非常适合开发、测试和学习用途。

#### 前置条件

- Docker 容器运行时
- 至少 4GB 可用于 Minikube 的内存
- 至少 2 个可用的 CPU 核心

#### 启动 Minikube

```bash
# 使用推荐配置为 Fluss 启动 Minikube
minikube start

# 验证集群已就绪
kubectl cluster-info
```

#### 配置 Docker 环境（可选）

要在 Minikube 中直接构建镜像，需要配置 Docker CLI 使用 Minikube 内部的 Docker 守护进程：

```bash
# 配置 shell 使用 Minikube 的 Docker 守护进程
eval $(minikube docker-env)
```

如需构建自定义镜像，请参阅 [自定义容器镜像](#自定义容器镜像)。

### 在集群上安装 Chart

此安装流程通用于分布式 Kubernetes 集群以及 Minikube 环境。

### 第 1 步：部署 ZooKeeper（如已有 ZooKeeper 可选）

可使用 Bitnami 的 Chart 或你自己的部署方式来启动 ZooKeeper。如果你已有正在运行的 ZooKeeper 集群，可以跳过此步骤。使用 Bitnami Chart 的示例：

```bash
# 添加 Bitnami 仓库
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 部署 ZooKeeper
helm install zk bitnami/zookeeper
```

### 第 2 步：部署 Fluss

#### 从 Helm 仓库安装

```bash
helm repo add fluss https://downloads.apache.org/fluss/helm-chart
helm repo update
helm install helm-repo/fluss
```

#### 从本地 Chart 安装

```bash
helm install fluss ./helm
```

#### 使用自定义 Values 安装

你可以通过提供自己的 `values.yaml` 文件或通过 `--set` 参数设置单个配置项来自定义安装。使用自定义 values 文件：

```bash
helm install fluss ./helm -f my-values.yaml
```

或者通过 `--set` 参数修改 ZooKeeper 地址：

```bash
helm install fluss ./helm \
  --set configurationOverrides.zookeeper.address=<my-zk-cluster>:2181
```

### 清理

```bash
# 卸载 Fluss
helm uninstall fluss

# 卸载 ZooKeeper
helm uninstall zk

# 删除 PVC
kubectl delete pvc -l app.kubernetes.io/name=fluss

# 停止 Minikube
minikube stop

# 删除 Minikube 集群
minikube delete
```

## 架构概览

Fluss Helm Chart 会部署以下 Kubernetes 资源：

### 核心组件

- **CoordinatorServer**：1 个 StatefulSet 及 Headless Service，用于集群协调
- **TabletServer**：3 个副本的 StatefulSet 及 Headless Service，用于数据存储与处理
- **ConfigMap**：用于管理 `server.yaml` 配置
- **Services**：提供稳定 Pod DNS 名称的 Headless Service，以及在启用指标时可选的专用 Headless Service

### 第 3 步：验证安装

```bash
# 检查 Pod 状态
kubectl get pods -l app.kubernetes.io/name=fluss

# 检查 Service
kubectl get svc -l app.kubernetes.io/name=fluss

# 查看日志
kubectl logs -l app.kubernetes.io/component=coordinator
kubectl logs -l app.kubernetes.io/component=tablet
```

## 配置参数

下表列出了 Fluss Chart 的可配置参数及其默认值。

### 全局参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `nameOverride` | 覆盖 Chart 名称 | `""` |
| `fullnameOverride` | 覆盖资源的完整名称 | `""` |

### 镜像参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `image.registry` | 容器镜像仓库地址 | `""` |
| `image.repository` | 容器镜像名称 | `fluss` |
| `image.tag` | 容器镜像标签 | `1.0.0` |
| `image.pullPolicy` | 容器镜像拉取策略 | `IfNotPresent` |
| `image.pullSecrets` | 容器镜像拉取密钥 | `[]` |

### 应用配置

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `listeners.internal.port` | 内部通信端口 | `9123` |
| `listeners.client.port` | 客户端端口（集群内） | `9124` |

### 安全配置

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `security.client.sasl.mechanism` | 客户端监听器 SASL 机制（`""`、`plain`） | `""` |
| `security.internal.sasl.mechanism` | 内部监听器 SASL 机制（`""`、`plain`） | `""` |
| `security.client.sasl.plain.users` | 客户端监听器 PLAIN 认证的用户名与密码对列表 | `[]` |
| `security.internal.sasl.plain.username` | 内部监听器 PLAIN 用户名 | `""` |
| `security.internal.sasl.plain.password` | 内部监听器 PLAIN 密码 | `""` |
| `security.internal.sasl.plain.existingSecret` | 引用已有 Secret 作为内部 SASL 凭据 | `{}` |

目前仅支持 `plain` 机制。空字符串表示禁用 SASL 认证，对应 `PLAINTEXT` 协议。

如果内部 SASL 用户名或密码留空，Chart 会根据 Helm release 名称自动生成凭据：

- 用户名设为 `"fluss-internal-user-<release-name>"`
- 密码设为 `"fluss-internal-password-<release-name>"` 的 SHA-256 哈希值

在生产环境中建议显式配置这些凭据。

#### ZooKeeper SASL 参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `security.zookeeper.sasl.mechanism` | ZooKeeper SASL 机制（`""`、`plain`） | `""` |
| `security.zookeeper.sasl.plain.username` | ZooKeeper SASL 用户名 | `""` |
| `security.zookeeper.sasl.plain.password` | ZooKeeper SASL 密码 | `""` |
| `security.zookeeper.sasl.plain.loginModuleClass` | ZooKeeper 的 JAAS 登录模块类 | `org.apache.fluss.shaded.zookeeper3.org.apache.zookeeper.server.auth.DigestLoginModule` |
| `security.zookeeper.sasl.plain.existingSecret` | 引用已有 Secret 作为 ZooKeeper SASL 凭据 | `{}` |

#### 从已有 Secret 加载 SASL 凭据

为了避免将 SASL 密码写入 `values.yaml` 和 Helm release 存储中，可以引用外部管理的 Secret——例如通过 External Secrets Operator、Sealed Secrets 或 CI 流水线创建的 Secret。

对于内部监听器和 ZooKeeper 监听器，可在监听器上配置 `existingSecret`：

```yaml
security:
  internal:
    sasl:
      mechanism: plain
      plain:
        existingSecret:
          name: fluss-internal-sasl   # 必填
          usernameKey: username       # 可选，默认为 "username"
          passwordKey: password       # 可选，默认为 "password"
  zookeeper:
    sasl:
      mechanism: plain
      plain:
        existingSecret:
          name: fluss-zk-sasl
```

客户端用户遵循与内部/ZooKeeper 监听器相同的结构：每个条目既可以是字面量 `{username, password}` 对，也可以是从 Secret 中读取这两个字段的 `existingSecret` 引用。

```yaml
security:
  client:
    sasl:
      mechanism: plain
      plain:
        users:
          - username: alice
            password: alice-literal-password   # 字面量——在 values.yaml 中可见
          - existingSecret:                    # 或在 Pod 启动时解析
              name: fluss-client-sasl-bob
              usernameKey: username            # 可选，默认为 "username"
              passwordKey: password            # 可选，默认为 "password"
```

每当需要 JAAS 时，Chart 会渲染一个包含 `jaas.conf` *模板*的 ConfigMap（`<release>-fluss-sasl-jaas-config`），其中仅包含 `${FLUSS_JAAS_…}` 占位符，不含任何凭据。一个 Init 容器会挂载该模板，使用通过环境变量注入的凭据（来自 `values.yaml` 的字面量 `value:` 或指向已有 Secret 的 `valueFrom.secretKeyRef`）运行 `envsubst`，并将解析后的 `jaas.conf` 写入内存型 `emptyDir`，供主 Fluss 容器读取。

- 不同监听器之间可以混合使用字面量凭据和来自 Secret 的凭据。
- 当所有凭据均来自 Secret 时，Helm release 中不会保存任何明文密码。
- Init 容器复用主 Fluss 镜像（节点上已存在），无需引入额外镜像依赖。

##### 示例：External Secrets Operator

如果你使用 [External Secrets Operator](https://external-secrets.io) 从上游密钥管理系统（AWS Secrets Manager、Vault、GCP Secret Manager 等）同步凭据，流程为：上游系统 → `ExternalSecret` CR → Kubernetes `Secret` → Chart。

对于存储在 AWS Secrets Manager 路径 `prod/fluss/internal` 下、包含 `username` 和 `password` 字段的内部监听器凭据：

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: fluss-internal-sasl
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: fluss-internal-sasl
  data:
    - secretKey: username
      remoteRef:
        key: prod/fluss/internal
        property: username
    - secretKey: password
      remoteRef:
        key: prod/fluss/internal
        property: password
```

然后在 `values.yaml` 中配置：

```yaml
security:
  internal:
    sasl:
      mechanism: plain
      plain:
        existingSecret:
          name: fluss-internal-sasl
```

对于多用户的客户端监听器，为每个用户准备一个包含 `username` 和 `password` 键的 Secret：

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: fluss-client-sasl-alice
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: fluss-client-sasl-alice
  data:
    - secretKey: username
      remoteRef:
        key: prod/fluss/clients/alice
        property: username
    - secretKey: password
      remoteRef:
        key: prod/fluss/clients/alice
        property: password
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: fluss-client-sasl-bob
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: fluss-client-sasl-bob
  data:
    - secretKey: username
      remoteRef:
        key: prod/fluss/clients/bob
        property: username
    - secretKey: password
      remoteRef:
        key: prod/fluss/clients/bob
        property: password
```

```yaml
security:
  client:
    sasl:
      mechanism: plain
      plain:
        users:
          - existingSecret: { name: fluss-client-sasl-alice }
          - existingSecret: { name: fluss-client-sasl-bob }
```

同样的模式也适用于 Sealed Secrets、HashiCorp Vault Agent Injector（生成原生 Secret）或任何其他将凭据写入 `Secret` 的控制器——Chart 只关心最终的 `Secret`，而不关心它的来源方式。

### 指标参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `metrics.reporters` | 逗号分隔的指标上报器选择器；设为 `""` 表示禁用指标 | `""` |
| `metrics.jmx.port` | JMX 上报器端口范围 | `9250` |
| `metrics.prometheus.port` | Prometheus 上报器端口 | `9249` |
| `metrics.prometheus.service.portName` | 指标 Service 上暴露的命名端口 | `metrics` |
| `metrics.prometheus.service.labels` | 添加到指标 Service 的额外标签 | `{}` |
| `metrics.prometheus.service.annotations` | 添加到指标 Service 的可选注解 | `{}` |

### Fluss 配置覆盖

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `configurationOverrides.default.bucket.number` | 表的默认分桶数 | `3` |
| `configurationOverrides.default.replication.factor` | 默认副本因子 | `3` |
| `configurationOverrides.zookeeper.path.root` | Fluss 在 ZooKeeper 中的根路径 | `/fluss` |
| `configurationOverrides.zookeeper.address` | ZooKeeper 集群地址 | `zk-zookeeper.{{ .Release.Namespace }}.svc.cluster.local:2181` |
| `configurationOverrides.remote.data.dir` | 用于存放 Snapshot 的远程数据目录 | `/tmp/fluss/remote-data` |
| `configurationOverrides.data.dir` | 本地数据目录 | `/tmp/fluss/data` |
| `configurationOverrides.internal.listener.name` | 内部监听器名称 | `INTERNAL` |

### 配置覆盖中的 Secret

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `secrets.basePath` | Secret 挂载的基础目录 | `/etc/fluss/secrets` |
| `secrets.mounts` | 以文件形式挂载到 `<basePath>/<name>` 下的 Secret，条目格式为 `{name, secretName}` | `[]` |
| `secrets.env` | 通过 `secretKeyRef` 注入为环境变量的 Secret 值，条目格式为 `{name, secretName, key}` | `[]` |

任何 `configurationOverrides` 的值都可以通过 [配置提供者占位符（config provider marker）](https://fluss.apache.org/docs/security/secrets/) 引用 Secret，而非直接填写字面量，从而保证渲染后的 `server.yaml` ConfigMap 中绝不包含敏感凭据。Chart 会自动生成对应的 `config.providers` 配置，且访问范围仅限于已声明的挂载路径和环境变量名称。

```bash
kubectl create secret generic fluss-paimon-creds \
  --from-literal=access-key=... --from-literal=secret-key=...
```

```yaml
secrets:
  mounts:
    - name: paimon-creds
      secretName: fluss-paimon-creds

configurationOverrides:
  datalake.paimon.s3.access-key: ${directory:/etc/fluss/secrets/paimon-creds:access-key}
  datalake.paimon.s3.secret-key: ${directory:/etc/fluss/secrets/paimon-creds:secret-key}
```

或者，也可以将值注入为环境变量：

```yaml
secrets:
  env:
    - name: PAIMON_S3_ACCESS_KEY
      secretName: fluss-paimon-creds
      key: access-key

configurationOverrides:
  datalake.paimon.s3.access-key: ${env:PAIMON_S3_ACCESS_KEY}
```

要轮换 Secret，请更新 Kubernetes Secret 并重启 Pod（`kubectl rollout restart statefulset -l app.kubernetes.io/name=fluss`）；占位符在服务端启动时解析。

此机制可与任何 Secret 生成工具配合使用——例如通过 [External Secrets Operator](https://external-secrets.io/) 的 `ExternalSecret` 从 AWS Secrets Manager 或 Vault 同步到被引用的 Secret。若希望在 Secret 变更时自动重启 Pod，可以使用 [Reloader](https://github.com/stakater/Reloader) 等控制器监听该 Secret（为 StatefulSet 添加注解 `secret.reloader.stakater.com/reload: "<secret-name>"`），实现全自动无人工干预的密钥轮换。

### TabletServer 参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `tablet.numberOfReplicas` | 要部署的 TabletServer 副本数 | `3` |

### 调度参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `tablet.affinity` | TabletServer Pod 的亲和性规则 | `{}` |
| `tablet.nodeSelector` | TabletServer Pod 的节点选择器 | `{}` |
| `tablet.tolerations` | TabletServer Pod 的容忍度配置 | `[]` |
| `tablet.topologySpreadConstraints` | TabletServer Pod 的拓扑分布约束 | `[]` |
| `coordinator.affinity` | CoordinatorServer Pod 的亲和性规则 | `{}` |
| `coordinator.nodeSelector` | CoordinatorServer Pod 的节点选择器 | `{}` |
| `coordinator.tolerations` | CoordinatorServer Pod 的容忍度配置 | `[]` |
| `coordinator.topologySpreadConstraints` | CoordinatorServer Pod 的拓扑分布约束 | `[]` |

### 存储参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `coordinator.storage.enabled` | 为 CoordinatorServer 启用持久化卷声明（PVC） | `false` |
| `coordinator.storage.size` | Coordinator 持久化卷大小 | `1Gi` |
| `coordinator.storage.storageClass` | Coordinator 存储类名称 | `nil`（使用默认值） |
| `tablet.storage.enabled` | 为 TabletServer 启用持久化卷声明（PVC） | `false` |
| `tablet.storage.size` | Tablet 持久化卷大小 | `1Gi` |
| `tablet.storage.storageClass` | Tablet 存储类名称 | `nil`（使用默认值） |

### 资源参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `resources.coordinatorServer.requests.cpu` | Coordinator 的 CPU 请求量 | 未设置 |
| `resources.coordinatorServer.requests.memory` | Coordinator 的内存请求量 | 未设置 |
| `resources.coordinatorServer.limits.cpu` | Coordinator 的 CPU 上限 | 未设置 |
| `resources.coordinatorServer.limits.memory` | Coordinator 的内存上限 | 未设置 |
| `resources.tabletServer.requests.cpu` | TabletServer 的 CPU 请求量 | 未设置 |
| `resources.tabletServer.requests.memory` | TabletServer 的内存请求量 | 未设置 |
| `resources.tabletServer.limits.cpu` | TabletServer 的 CPU 上限 | 未设置 |
| `resources.tabletServer.limits.memory` | TabletServer 的内存上限 | 未设置 |

### Pod 扩展参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `coordinator.annotations` | 添加到 CoordinatorServer StatefulSet 的注解 | `{}` |
| `coordinator.service.annotations` | 添加到 CoordinatorServer Headless Service 的注解 | `{}` |
| `coordinator.extraVolumes` | 添加到 CoordinatorServer Pod 规格的额外卷 | `[]` |
| `coordinator.extraVolumeMounts` | 添加到 Coordinator 容器的额外卷挂载 | `[]` |
| `coordinator.initContainers` | 在 Coordinator 容器启动前运行的 Init 容器 | `[]` |
| `coordinator.extraEnv` | Coordinator 容器的额外环境变量 | `[]` |
| `coordinator.envFrom` | Coordinator 容器的额外 `envFrom` 来源（如 Secret、ConfigMap） | `[]` |
| `coordinator.podAnnotations` | 添加到 CoordinatorServer Pod 的注解 | `{}` |
| `coordinator.podLabels` | 添加到 CoordinatorServer Pod 的额外标签 | `{}` |
| `coordinator.podDisruptionBudget.enabled` | 为 CoordinatorServer 启用 PodDisruptionBudget | `false` |
| `coordinator.podDisruptionBudget.minAvailable` | 中断期间可用的最小 Coordinator Pod 数 | 未设置 |
| `coordinator.podDisruptionBudget.maxUnavailable` | 中断期间不可用的最大 Coordinator Pod 数 | 未设置 |
| `tablet.annotations` | 添加到 TabletServer StatefulSet 的注解 | `{}` |
| `tablet.service.annotations` | 添加到 TabletServer Headless Service 的注解 | `{}` |
| `tablet.extraVolumes` | 添加到 TabletServer Pod 规格的额外卷 | `[]` |
| `tablet.extraVolumeMounts` | 添加到 Tablet 容器的额外卷挂载 | `[]` |
| `tablet.initContainers` | 在 Tablet 容器启动前运行的 Init 容器 | `[]` |
| `tablet.extraEnv` | Tablet 容器的额外环境变量 | `[]` |
| `tablet.envFrom` | Tablet 容器的额外 `envFrom` 来源（如 Secret、ConfigMap） | `[]` |
| `tablet.podAnnotations` | 添加到 TabletServer Pod 的注解 | `{}` |
| `tablet.podLabels` | 添加到 TabletServer Pod 的额外标签 | `{}` |
| `tablet.podDisruptionBudget.enabled` | 为 TabletServer 启用 PodDisruptionBudget | `false` |
| `tablet.podDisruptionBudget.minAvailable` | 中断期间可用的最小 TabletServer Pod 数 | 未设置 |
| `tablet.podDisruptionBudget.maxUnavailable` | 中断期间不可用的最大 TabletServer Pod 数 | 未设置 |

工作负载和 Service 注解常用于接入 [Reloader](https://github.com/stakater/Reloader)（在 Secret 变更时自动重启）或 Argo CD（sync-waves）等控制器：

```yaml
coordinator:
  annotations:
    secret.reloader.stakater.com/reload: fluss-internal-sasl
tablet:
  annotations:
    secret.reloader.stakater.com/reload: fluss-internal-sasl
```

## 高级配置

### 从外部 Secret 注入环境变量

你可以使用 `envFrom` 从 Kubernetes Secret 或 ConfigMap 注入环境变量。这在与 [External Secrets Operator](https://external-secrets.io/) 或类似从外部存储（AWS Secrets Manager、HashiCorp Vault 等）同步 Secret 的工具结合使用时非常有用。

```yaml
tablet:
  envFrom:
    - secretRef:
        name: aws-credentials
coordinator:
  envFrom:
    - secretRef:
        name: aws-credentials
```

你也可以使用 `extraEnv` 设置单个环境变量：

```yaml
tablet:
  extraEnv:
    - name: AWS_REGION
      value: us-east-1
    - name: MY_SECRET
      valueFrom:
        secretKeyRef:
          name: my-secret
          key: password
```

### 自定义 ZooKeeper 配置

连接外部 ZooKeeper 集群时：

```yaml
configurationOverrides:
  zookeeper.address: "zk1.example.com:2181,zk2.example.com:2181,zk3.example.com:2181"
  zookeeper.path.root: "/my-fluss-cluster"
```

### 网络配置

Chart 会自动配置用于集群内部通信和外部客户端访问的监听器：

- **内部端口（9123）**：用于集群内部通信
- **客户端端口（9124）**：用于客户端连接

自定义监听器配置：

```yaml
listeners:
  internal:
    port: 9123
  client:
    port: 9124

security:
  client:
    sasl:
      mechanism: ""
  internal:
    sasl:
      mechanism: ""
```

### 启用安全连接

通过 Helm 部署时，你可以指定连接 Fluss 集群所用的认证机制。

下表展示了支持的机制及其提供的安全能力：

| 机制 | 方式 | 身份认证 | TLS 加密 |
| --- | --- | --- | --- |
| `""` | `PLAINTEXT` | 否 | 否 |
| `plain` | `SASL` | 是 | 否 |

默认使用 `PLAINTEXT` 协议。

你可以通过启用 `plain` 机制来配置 SASL 认证：

```yaml
security:
  client:
    sasl:
      mechanism: plain
      plain:
        users:
          - username: client-user
            password: client-password
  internal:
    sasl:
      mechanism: plain
      plain:
        username: internal-user
        password: internal-password
```

### 启用 ZooKeeper SASL 认证

你可以在 Fluss Helm Chart 中通过以下 values 启用 ZooKeeper 集群的 SASL 认证：

```yaml
security:
  zookeeper:
    sasl:
      mechanism: plain
      plain:
        username: fluss-zk-user
        password: fluss-zk-password
```

当 `security.zookeeper.sasl.mechanism` 设为 `plain` 时，必须填写 `security.zookeeper.sasl.plain.username` 和 `security.zookeeper.sasl.plain.password`。

ZooKeeper SASL 可以独立启用，也可以与监听器 SASL 认证同时启用。

### 指标与监控

当设置了 `metrics.reporters` 时，Chart 会添加以下 `server.yaml` 配置项：

- `metrics.reporters`：来自 `metrics.reporters` 的逗号分隔上报器名称列表
- `metrics.reporter.<name>.port`：来自 `metrics.<name>.port` 的端口值

这些值由 Chart 管理，无法通过 `configurationOverrides` 设置。所有其他指标上报器选项（请参阅 [Fluss 配置](https://fluss.apache.org/docs/maintenance/configuration/#metrics)）应通过 `configurationOverrides` 指定。

#### 基于 Prometheus 注解的抓取

以下 values 示例展示了如何向指标 Service 添加注解，使 Prometheus 服务器能够根据注解自动发现并抓取它们：

```yaml
metrics:
  reporters: prometheus
  prometheus:
    port: 9249
    service:
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/path: "/metrics"
        prometheus.io/port: "9249"
```

#### 基于 Prometheus ServiceMonitor 的抓取

同样，如果使用 [Prometheus Operator](https://prometheus-operator.dev/)，可通过以下 values 为指标 Service 添加标签：

```yaml
metrics:
  reporters: prometheus
  prometheus:
    port: 9249
    service:
      portName: metrics
      labels:
        monitoring: enabled
```

然后创建一个按标签匹配它们的 [`ServiceMonitor`](https://prometheus-operator.dev/docs/api-reference/api/#monitoring.coreos.com/v1.ServiceMonitor)：

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: fluss-metrics
spec:
  selector:
    matchLabels:
      monitoring: enabled
  endpoints:
    # 匹配 `metrics.prometheus.service.portName`
    - port: metrics
```

### 存储配置

为 Coordinator 或 Tablet Pod 配置不同的存储卷：

```yaml
coordinator:
  storage:
    enabled: true
    size: 5Gi
    storageClass: fast-ssd

tablet:
  storage:
    enabled: true
    size: 20Gi
    storageClass: fast-ssd
```

配置远程存储：

```yaml
configurationOverrides:
  data.dir: "/data/fluss"
  remote.data.dir: "s3://my-bucket/fluss-data"
```

### Pod 调度

默认情况下，Kubernetes 可能会将所有 TabletServer Pod 调度到同一个节点上。即使副本因子为 3，单节点故障也可能导致所有副本同时宕机，从而使尚未分层到远程存储的日志段发生数据丢失。

使用 Pod 反亲和性将 TabletServer Pod 分散到不同的可用区和节点上：

```yaml
tablet:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: topology.kubernetes.io/zone
            labelSelector:
              matchLabels:
                app.kubernetes.io/instance: <release-name>
                app.kubernetes.io/component: tablet
        - weight: 50
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels:
                app.kubernetes.io/instance: <release-name>
                app.kubernetes.io/component: tablet
```

请将 `<release-name>` 替换为你的 Helm release 名称（即传给 `helm install` 的值），以便选择器仅限定在当前 release 的 Pod 范围内。当多个 Fluss release 共享同一个集群时这一点尤为重要——否则反亲和性会跨 release 计算 Pod。

上述配置优先实现可用区级别的分散调度（权重 100），同时尽量避免调度到同一节点（权重 50）。如需更严格的保证，可改用 `requiredDuringSchedulingIgnoredDuringExecution`——但需注意，如果没有满足条件的节点，Pod 将一直处于 Pending 状态。

或者，也可以使用 `topologySpreadConstraints` 在故障域之间实现均匀分布：

```yaml
tablet:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app.kubernetes.io/instance: <release-name>
          app.kubernetes.io/component: tablet
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app.kubernetes.io/instance: <release-name>
          app.kubernetes.io/component: tablet
```

你还可以使用 `nodeSelector` 将 Pod 固定到特定节点，或使用 `tolerations` 允许调度到带有污点的节点：

```yaml
tablet:
  nodeSelector:
    workload: fluss
  tolerations:
    - key: dedicated
      operator: Equal
      value: fluss
      effect: NoSchedule
```

CoordinatorServer 同样支持这些调度字段：`coordinator.affinity`、`coordinator.nodeSelector`、`coordinator.tolerations` 和 `coordinator.topologySpreadConstraints`。

### 通过 Init 容器加载文件系统插件

Fluss 在启动时会扫描 `$FLUSS_HOME/plugins/` 下的子目录以发现文件系统插件。
要加载未打包在基础镜像中的插件，可以使用 Init 容器在主容器启动之前将插件 JAR 下载到共享的 `emptyDir` 卷中。

以下示例加载 Azure 文件系统插件（`fluss-fs-azure`），使 Fluss 能够向 Azure Blob Storage 读写远程数据（示例针对 `0.9` 版本，请按实际需要调整）：

```yaml
_fsAzurePlugin: &fsAzurePlugin
  extraVolumes:
    - name: azure-plugin
      emptyDir: {}
  extraVolumeMounts:
    - name: azure-plugin
      mountPath: /opt/fluss/plugins/azure
      subPath: azure
  initContainers:
    - name: download-fs-azure
      image: alpine:3.20
      command:
        - sh
        - -c
        - |
          wget -O /plugins/azure/fluss-fs-azure-1.0.0.jar \
            https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-azure/1.0.0/fluss-fs-azure-1.0.0.jar
      volumeMounts:
        - name: azure-plugin
          mountPath: /plugins

coordinator:
  <<: *fsAzurePlugin

tablet:
  <<: *fsAzurePlugin
```

## 升级

### 升级 Chart

```bash
# 升级到更新的 Chart 版本
helm upgrade fluss ./helm

# 使用新配置升级
helm upgrade fluss ./helm -f values-new.yaml
```

### 滚动更新

StatefulSet 支持滚动更新。更新配置时，Pod 会逐个重启以维持服务可用性。

#### 集群健康就绪探针

TabletServer 就绪探针执行两步检查，以确保滚动升级安全可靠：

1. **本地 TCP 端口检查**——确认 TabletServer 进程已启动并正在监听。
2. **集群健康检查**——调用 Coordinator 的 Cluster Health API，确认整个集群处于 GREEN 状态（所有副本均同步、所有 Leader 均活跃）。

只有当两步检查都通过时，Pod 才会被标记为 Ready，从而允许 StatefulSet 控制器继续处理下一个 Pod。如果 Coordinator 不支持 Cluster Health API（例如从旧版本进行混合版本升级期间），探针会立即回退为仅检查 TCP 端口就绪。

你可以在 values 中调整探针参数：

```yaml
tablet:
  readinessProbe:
    # 调用 Coordinator 的 RPC 超时时间（毫秒，默认：5000）
    rpcTimeoutMs: 5000
    # 标准 Kubernetes 探针参数（针对恢复检查调优）
    failureThreshold: 200
    timeoutSeconds: 10
    initialDelaySeconds: 15
    periodSeconds: 5
```

| 参数 | 默认值 | 描述 |
| --- | --- | --- |
| `rpcTimeoutMs` | `5000` | 调用 Coordinator 的 RPC 超时时间（毫秒）。 |
| `failureThreshold` | `200` | 将 Pod 标记为未就绪前的最大连续探针失败次数。当 `periodSeconds=5` 时，最多允许约 16 分钟用于恢复。 |
| `periodSeconds` | `5` | 探针执行频率。 |

> [!NOTE]
>
> CoordinatorServer 不需要 Cluster Health API 探针——它不承载数据副本，简单的 TCP 检查即可满足需求。应在所有 TabletServer 完全升级并恢复**之后**再升级 Coordinator。

## 自定义容器镜像

### 构建自定义镜像

要构建并使用自定义的 Fluss 镜像：

1. 使用 Maven 构建项目：

```bash
mvn clean package -DskipTests
```

2. 构建 Docker 镜像：

```bash
# 复制构建产物
cp -r build-target/* docker/fluss/build-target

# 构建镜像
cd docker
docker build -t my-registry/fluss:custom-tag .
```

3. 在 Helm values 中使用：

```yaml
image:
  registry: my-registry
  repository: fluss
  tag: custom-tag
  pullPolicy: Always
```

## 监控与可观测性

### 健康检查

Chart 内置了存活探针和就绪探针。默认情况下，两者均使用 TCP 套接字检查：

```yaml
livenessProbe:
  tcpSocket:
    port: 9124
  initialDelaySeconds: 10
  periodSeconds: 3
  failureThreshold: 100

readinessProbe:
  tcpSocket:
    port: 9124
  initialDelaySeconds: 10
  periodSeconds: 3
  failureThreshold: 100
```

对于 TabletServer，你可以启用集群健康就绪探针以实现安全的滚动升级。详情请参阅 [集群健康就绪探针](#集群健康就绪探针)。

### 日志

查看不同组件的日志：

```bash
# Coordinator 日志
kubectl logs -l app.kubernetes.io/component=coordinator -f

# TabletServer 日志
kubectl logs -l app.kubernetes.io/component=tablet -f

# 指定 Pod 日志
kubectl logs coordinator-server-0 -f
kubectl logs tablet-server-0 -f
```

## 故障排查

### 常见问题

#### Pod 启动问题

**症状**：Pod 卡在 `Pending` 或 `CrashLoopBackOff` 状态

**解决方案**：

```bash
# 检查 Pod 事件
kubectl describe pod <pod-name>

# 检查资源可用性
kubectl describe nodes

# 验证 ZooKeeper 连通性
kubectl exec -it <fluss-pod> -- nc -zv <zookeeper-host> 2181
```

#### 镜像拉取错误

**症状**：`ImagePullBackOff` 或 `ErrImagePull`

**解决方案**：

- 验证镜像仓库地址和标签是否存在
- 检查拉取密钥（pullSecrets）配置
- 确保网络可以访问镜像仓库

#### 连接问题

**症状**：客户端无法连接到 Fluss 集群

**解决方案**：

```bash
# 检查 Service 端点
kubectl get endpoints

# 测试网络连通性
kubectl exec -it <client-pod> -- nc -zv <fluss-service> 9124

# 验证 DNS 解析
kubectl exec -it <client-pod> -- nslookup <fluss-service>
```

### 调试命令

```bash
# 获取所有资源
kubectl get all -l app.kubernetes.io/name=fluss

# 检查配置
kubectl get configmap fluss-conf-file -o yaml

# 获取详细的 Pod 信息
kubectl get pods -o wide -l app.kubernetes.io/name=fluss
```
