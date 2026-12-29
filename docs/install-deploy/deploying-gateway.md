<!-- Source: https://fluss.apache.org/docs/install-deploy/deploying-gateway/ -->

# 部署 Fluss Gateway

> [!CAUTION]
>
> Fluss Gateway 在 Fluss 1.0 中作为预览版引入。其 API 与配置可能在后续版本中发生变化。

Fluss Gateway 是一个无状态 REST 服务，以 Linux 二进制包和多架构容器镜像的形式发布。

有关 REST API 本身的说明，请参阅 [Fluss Gateway](https://fluss.apache.org/docs/gateway/)。

## 环境要求

**平台**

便捷二进制包和容器镜像面向 `amd64`（x86-64）和 `arm64`（aarch64）架构的 Linux 系统。二进制包要求 glibc 2.36 或更高版本（Debian Bookworm 或同等系统）。容器镜像基于 `debian:bookworm-slim` 构建。

**Fluss 集群**

每个 Gateway 实例都需要能够通过网络访问每个已配置 Fluss 集群的 `gateway.cluster.<id>.bootstrap.servers`，以及客户端从元数据中获取的 CoordinatorServer 和 TabletServer 地址。

**端口**

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| 8080 | HTTP | REST API（二进制发行版默认绑定 `127.0.0.1`，容器镜像默认绑定 `0.0.0.0`） |
| 9095 | HTTP | Prometheus 指标端点 |

## 获取 Gateway

从 Fluss 1.0 开始，Gateway 发行产物随 Fluss 版本一同发布：

| 产物 | 位置 | 标识 |
| --- | --- | --- |
| 二进制发行版 | [Apache 下载页](https://fluss.apache.org/downloads) | `fluss-gateway-<version>-bin-linux-amd64.tgz` / `...-arm64.tgz` |
| 容器镜像 | [Docker Hub](https://hub.docker.com/r/apache/fluss-gateway) | `apache/fluss-gateway:<version>`（多架构 `amd64`/`arm64`） |

请将下方示例中的 `<version>` 替换为实际的 Fluss 发行版本号。在解压归档文件之前，请先校验随版本一同发布的校验和文件（`.sha512`）和签名文件（`.asc`）。

如需使用尚未发布的开发版本，请按照 [fluss-gateway README](https://github.com/apache/fluss/blob/main/fluss-gateway/README.md) 中的说明从源码构建发行包或镜像：`tools/releasing/create_gateway_release.sh` 用于生成二进制归档包，`just image`（或 `docker/fluss-gateway/build.sh`）用于构建容器镜像。

### 二进制发行版目录结构

```text
fluss-gateway-<version>-bin-linux-<arch>/
├── bin/
│   ├── fluss-gateway        # Gateway 可执行文件
│   └── fluss-gateway.sh     # 启动包装脚本：解析 FLUSS_HOME 与默认配置路径
├── conf/
│   └── gateway.yaml         # 默认配置文件
├── openapi.yaml             # OpenAPI 3.1 规范文件
├── DEPENDENCIES.rust.tsv
├── LICENSE
└── NOTICE
```

## 配置 Gateway

配置文件是一个扁平的 `gateway.yaml`，采用点分（dot-separated）键名。环境变量会覆盖配置文件中的值（`FLUSS_GATEWAY__*`），这是在容器化部署中注入配置与密钥的推荐方式；映射规则请参阅 [配置](https://fluss.apache.org/docs/gateway/#configuration)。

最常用的部署配置项如下：

| 配置键 | 默认值 | 用途 |
| --- | --- | --- |
| `gateway.rest.listen` | `127.0.0.1:8080` | REST 绑定地址。容器镜像通过 `FLUSS_GATEWAY__REST__LISTEN` 将其设为 `0.0.0.0:8080` |
| `gateway.rest.request-timeout` | `30s` | 单个 REST 请求的服务端超时时间 |
| `gateway.rest.write.max-request-bytes` | `32MiB` | 最大请求体大小 |
| `gateway.rest.write.max-rows` | `10000` | 单次批量写入的最大行数 |
| `gateway.rest.write.max-concurrent-requests` | `64` | 每个实例的写入并发准入上限 |
| `gateway.rest.metadata.max-concurrent-requests` | `16` | 每个实例的元数据并发准入上限 |
| `gateway.rest.write.rate-limit.*` | 禁用 | 可选的单实例写入限流配置 |
| `gateway.clusters` | `default` | 逗号分隔的逻辑集群 ID 列表 |
| `gateway.cluster.<id>.bootstrap.servers` | `127.0.0.1:9123` | Fluss 客户端引导服务器地址 |
| `gateway.cluster.<id>.connect-timeout` | `10s` | 建立原生 Fluss 客户端连接的超时时间 |
| `gateway.cluster.<id>.connection.idle-timeout` | `10m` | 空闲共享连接在缓存中的保留时长 |
| `gateway.cluster.<id>.connection.security.protocol` | `plaintext` | `plaintext` 或 `sasl` |
| `gateway.cluster.<id>.connection.service.account` / `...service.secret` | — | SASL/PLAIN 服务账号凭据 |
| `gateway.metrics.exporter.prometheus.listen` | `127.0.0.1:9095` | Prometheus 绑定地址。容器镜像将其设为 `0.0.0.0:9095` |
| `gateway.shutdown.drain-timeout` | `30s` | 优雅关闭时排空在途请求的超时预算 |

完整的配置项与默认值请参阅 [`conf/gateway.yaml`](https://github.com/apache/fluss/blob/main/fluss-gateway/conf/gateway.yaml)。

> [!NOTE]
>
> 请勿将服务凭据打包进镜像或提交到打包的 `gateway.yaml` 中。应挂载独立文件或从运行时的密钥存储中注入对应的 `FLUSS_GATEWAY__*` 环境变量。

## 运行二进制发行版

解压归档文件并编辑 `conf/gateway.yaml` 指向你的 Fluss 集群，然后以前台进程方式启动：

```bash
GATEWAY_VERSION=1.0.0
tar -xzf "fluss-gateway-${GATEWAY_VERSION}-bin-linux-amd64.tgz"
cd "fluss-gateway-${GATEWAY_VERSION}-bin-linux-amd64"

# 将默认集群指向你的 Fluss bootstrap servers，然后运行：
bin/fluss-gateway.sh
```

包装脚本会根据自身所在路径解析 `FLUSS_HOME` 并读取 `conf/gateway.yaml`，同时将额外的 CLI 参数透传给二进制文件：

| 选项 | 作用 |
| --- | --- |
| `--config FILE` | 使用指定的配置文件 |
| `--bind-address ADDR` | 覆盖 `gateway.rest.listen` |
| `--version` | 打印二进制版本并退出 |

Gateway 在前台运行，不会自行守护进程化。在生产环境中运行二进制包时，请使用 systemd 等进程管理器。配置错误退出码为 `2`，端口绑定或服务启动失败退出码为 `1`。

## 运行容器镜像

容器镜像以非 root 用户 `fluss`（UID/GID 9999）运行，内置针对 `/health` 的 `HEALTHCHECK`，并通过环境变量默认将 REST 和 Prometheus 监听器绑定到 `0.0.0.0`。

### 使用 Docker 运行

```bash
GATEWAY_VERSION=1.0.0
docker run --rm \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --stop-timeout 35 \
  -p 127.0.0.1:8080:8080 \
  -p 127.0.0.1:9095:9095 \
  -e FLUSS_GATEWAY__CLUSTER__DEFAULT__BOOTSTRAP__SERVERS=host.docker.internal:9123 \
  "apache/fluss-gateway:${GATEWAY_VERSION}"
```

Gateway 既不需要可写的根文件系统，也不需要任何 Linux capabilities：上述参数将根文件系统设为只读、移除所有 capabilities，并阻止进程获取额外权限。

`--stop-timeout 35` 确保停止超时大于排空预算（参阅 [优雅关闭与升级](#优雅关闭与升级)）。在不支持 `host.docker.internal` 的 Linux 主机上，请使用集群 DNS 名称或容器网络别名。若希望通过挂载配置文件而非环境变量进行配置，请添加 `-v /path/to/gateway.yaml:/opt/fluss/conf/gateway.yaml:ro`。

### 使用 Docker Compose 测试

对于本地测试，可先使用 [使用 Docker 部署](https://fluss.apache.org/docs/install-deploy/deploying-with-docker/) 中的 Compose 文件启动 Fluss 集群。由于 Gateway 运行在 Compose 网络内部，请将 CoordinatorServer 和 TabletServer 的 `advertised.listeners` 配置为各自的 Compose 服务名（而非 `localhost`），然后在同一文件中添加如下服务：

```yaml
services:
  gateway:
    image: apache/fluss-gateway:<version>
    restart: always
    depends_on: [tablet-server]
    ports:
      - "8080:8080"
    environment:
      FLUSS_GATEWAY__CLUSTER__DEFAULT__BOOTSTRAP__SERVERS: coordinator-server:9123
    read_only: true
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    stop_grace_period: 35s
```

然后验证 Gateway：

```bash
docker compose up -d
curl --fail http://127.0.0.1:8080/health
curl --fail http://127.0.0.1:8080/ready
```

## 健康检查与优雅关闭

将 `GET /health` 映射为存活检查（liveness check），将 `GET /ready` 映射为就绪检查（readiness check，用于负载均衡器或容器编排器）。端点语义详见 [健康检查](https://fluss.apache.org/docs/gateway/#health-checks)；特别需要注意的是，即使 Fluss 发生故障，`/ready` 仍保持正常状态，因此后端问题不会将 Gateway 实例标记为未就绪。

### 优雅关闭与升级

收到 `SIGTERM`（或 Ctrl-C）时，Gateway 会执行以下步骤：

1. 将 `/ready` 切换为失败状态，使负载均衡器和编排器停止向其发送新请求；
2. 停止接受新请求，并在 `gateway.shutdown.drain-timeout`（默认 `30s`）内排空所有在途请求；
3. 关闭共享的 Fluss 服务连接并以退出码 `0` 退出。

容器和进程的停止超时必须**大于**排空预算，否则进程管理器会在排空途中发送 `SIGKILL`。上述 Docker 示例针对 `30s` 默认值设置了 `35s`。由于实例本身无状态，滚动升级只需配合就绪探针（或从负载均衡器摘除）、发送 `SIGTERM` 并启动新实例即可；不提供 Socket 移交（socket handoff）或热重启机制。

## 扩缩容与负载均衡

Gateway 不保存任何会话、游标或重放状态；每个实例唯一的状态是为每个已配置的 Fluss 集群按需延迟建立的一条共享服务连接。因此：

- 任意 L4 或 L7 负载均衡器均可使用，无需会话亲和性（session affinity）。
- 通过增加实例数量即可水平扩展；诸如 `gateway.rest.write.max-concurrent-requests` 和可选限流等准入限制均按单实例生效，因此整体处理能力随副本数线性增长。
- 任意实例都可以处理面向任意已配置逻辑集群的请求。

## 可观测性

**指标。** 当 `gateway.metrics.enabled` 为 `true`（默认值）时，Gateway 会在 `gateway.metrics.exporter.prometheus.listen`（默认 `127.0.0.1:9095`，容器镜像中为 `0.0.0.0:9095`）上暴露 Prometheus 端点。抓取配置示例：

```yaml
scrape_configs:
  - job_name: fluss-gateway
    static_configs:
      - targets:
          - "gateway-1.example.internal:9095"
          - "gateway-2.example.internal:9095"
```

**日志。** Gateway 将日志输出到标准错误（stderr），容器运行时或进程管理器可直接采集。如需临时开启按请求的访问日志和连接诊断信息，可设置 `RUST_LOG=debug`；默认日志级别已适用于生产环境。

## 安全检查清单

1.0 预览版仅实现了 `trust` 模式（参阅 [安全](https://fluss.apache.org/docs/gateway/#security)）。在将 Gateway 暴露到受信任网络边界之外前，请务必做好以下防护：

- 在经过认证的 Ingress 或负载均衡器上终止 TLS。
- 使用网络策略或防火墙规则限制对 REST 端口（8080）和 Prometheus 端口（9095）的访问。
- 使用 SASL/PLAIN 集群连接时，仅向共享服务账号授予所需的最小权限。
- 使用上文所示的安全加固参数运行容器（`--read-only`、`--cap-drop ALL`、`no-new-privileges`）。
