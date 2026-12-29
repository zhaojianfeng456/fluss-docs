<!-- Source: https://fluss.apache.org/docs/maintenance/observability/quickstart/ -->

# 可观测性快速入门指南

在本页面中，你可以找到以下指南，**基于 [Flink 快速入门指南](https://fluss.apache.org/docs/quickstart/flink/)中的步骤**搭建可观测性技术栈：

- [使用 Prometheus、Loki 和 Grafana 实现可观测性](#使用-prometheusloki-和-grafana-实现可观测性)

## 使用 Prometheus、Loki 和 Grafana 实现可观测性

我们提供了一套精简的快速入门配置，用于通过 Prometheus（指标聚合系统）、Loki（日志聚合系统）和 Grafana（仪表盘系统）实现应用可观测性。

该快速入门配置自带 2 个指标仪表盘：

- `Fluss – overview`：精选指标，用于观察集群整体状态
- `Fluss – detail`：[指标列表](https://fluss.apache.org/docs/maintenance/observability/monitor-metrics/#metrics-list)中列出的大部分指标

按照以下步骤为你的环境添加可观测性功能：

1. 下载[可观测性快速入门配置](https://fluss.apache.org/assets/files/fluss-quickstart-observability-b1c7c2103cbbdea2b24816ff0d6f914d.zip)并将 ZIP 压缩包解压到你的工作目录。解压完成后，工作目录的内容应如下所示：

```text
├── docker-compose.yml              # 快速入门指南中的 docker compose 清单
└── fluss-quickstart-observability  # 下载并解压后的 ZIP 压缩包
    ├── grafana
    │   ├── grafana.ini
    │   └── provisioning
    │       ├── dashboards
    │       │   ├── default.yml
    │       │   └── fluss
    │       │       └── ...
    │       └── datatsources
    │           └── default.yml
    ├── prometheus
    │   └── prometheus.yml
    └── slf4j
        └── ...
```

2. 接下来，你需要配置 Fluss 以向 Loki 暴露日志。我们将使用基于 Logback 日志后端的 [Loki4j](https://loki4j.github.io/loki-logback-appender/)。下面的容器清单将 Fluss 配置为使用 Logback 和 Loki4j。将其保存为工作目录中名为 `fluss-slf4j-logback.Dockerfile` 的文件。

```dockerfile
ARG FLUSS_VERSION

FROM apache/fluss:1.0.0

# 从 classpath 中移除默认日志后端并将 logback 添加到 classpath
RUN rm -rf ${FLUSS_HOME}/lib/log4j-slf4j-impl-*.jar && \
    wget https://repo1.maven.org/maven2/ch/qos/logback/logback-classic/1.2.13/logback-classic-1.2.13.jar -P ${FLUSS_HOME}/lib/ && \
    wget https://repo1.maven.org/maven2/ch/qos/logback/logback-core/1.2.13/logback-core-1.2.13.jar -P ${FLUSS_HOME}/lib/

# 将 loki4j logback appender 添加到 classpath
RUN wget https://repo1.maven.org/maven2/com/github/loki4j/loki-logback-appender/1.4.2/loki-logback-appender-1.4.2.jar -P ${FLUSS_HOME}/lib/

# 将日志暴露给 loki 的 logback 配置
COPY fluss-quickstart-observability/slf4j/logback-loki-console.xml ${FLUSS_HOME}/conf/logback-console.xml
```

> [!NOTE]
>
> 关于 Fluss 与 Logback 的详细配置说明，请参阅[此处](https://fluss.apache.org/docs/maintenance/observability/logging/#configuring-logback)。

3. 此外，你还需要修改 `docker-compose.yml`，完成以下更改：

- 添加 Prometheus、Loki 和 Grafana 容器并挂载对应的配置目录。
- 构建并使用新的 Fluss 镜像清单（`fluss-slf4j-logback.Dockerfile`）。
- 配置 Fluss 通过 Prometheus 暴露指标。
- 添加环境变量（`APP_NAME`），指定在 Grafana 中展示日志时使用的应用名称。
- 配置 Flink 通过 Prometheus 暴露指标。

为此，你可以直接将下面的清单复制到你的 `docker-compose.yml` 中。

```yaml
services:
  #begin Fluss cluster
  coordinator-server:
    image: fluss-slf4j-logback:1.0.0
    build:
      args:
        FLUSS_VERSION: 1.0.0
      dockerfile: fluss-slf4j-logback.Dockerfile
    command: coordinatorServer
    depends_on:
      - zookeeper
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: FLUSS://coordinator-server:9123
        remote.data.dir: /tmp/fluss/remote-data
        datalake.enabled: true
        datalake.format: paimon
        datalake.paimon.metastore: filesystem
        datalake.paimon.warehouse: /tmp/paimon
        metrics.reporters: prometheus
        metrics.reporter.prometheus.port: 9250
        logback.configurationFile: logback-loki-console.xml
      - APP_NAME=coordinator-server
  tablet-server:
    image: fluss-slf4j-logback:1.0.0
    build:
      args:
        FLUSS_VERSION: 1.0.0
      dockerfile: fluss-slf4j-logback.Dockerfile
    command: tabletServer
    depends_on:
      - coordinator-server
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: FLUSS://tablet-server:9123
        data.dir: /tmp/fluss/data
        remote.data.dir: /tmp/fluss/remote-data
        kv.snapshot.interval: 0s
        datalake.enabled: true
        datalake.format: paimon
        datalake.paimon.metastore: filesystem
        datalake.paimon.warehouse: /tmp/paimon
        metrics.reporters: prometheus
        metrics.reporter.prometheus.port: 9250
        logback.configurationFile: logback-loki-console.xml
      - APP_NAME=tablet-server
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
        metrics.reporter.prom.factory.class: org.apache.flink.metrics.prometheus.PrometheusReporterFactory
        metrics.reporter.prom.port: 9250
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
        metrics.reporter.prom.factory.class: org.apache.flink.metrics.prometheus.PrometheusReporterFactory
        metrics.reporter.prom.port: 9250
    volumes:
      - shared-tmpfs:/tmp/paimon
  #end
  #begin observability
  prometheus:
    image: bitnami/prometheus:2.55.1-debian-12-r0
    ports:
      - "9092:9090"
    volumes:
      - ./fluss-quickstart-observability/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
  loki:
    image: grafana/loki:3.3.2
    ports:
      - "3102:3100"
  grafana:
    image:
      grafana/grafana:11.4.0
    ports:
      - "3002:3000"
    depends_on:
      - prometheus
      - loki
    volumes:
      - ./fluss-quickstart-observability/grafana:/etc/grafana:ro
  #end

volumes:
  shared-tmpfs:
    driver: local
    driver_opts:
      type: "tmpfs"
      device: "tmpfs"
```

然后运行以下命令以应用更改：

```shell
# 注意 --build 参数！
docker compose up -d --build
```

> [!WARNING]
>
> 这会重新创建 `shared-tmpfs`，所有数据都将丢失（已创建的表、运行中的作业等）。

使用以下命令确认修改和新增的容器均已正常启动并运行：

```shell
docker container ls -a
```

4. 现在一切准备就绪！你可以访问：

- Grafana，使用[日志浏览器](http://localhost:3002/a/grafana-lokiexplore-app/)查看 Fluss 日志，并使用[预置仪表盘](http://localhost:3002/dashboards)观察 Fluss 和 Flink 集群的指标；或
- [Prometheus Web UI](http://localhost:9092)，使用 [PromQL](https://prometheus.io/docs/prometheus/2.55/getting_started/) 直接查询 Prometheus。
