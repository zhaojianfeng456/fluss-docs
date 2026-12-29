<!-- Source: https://fluss.apache.org/docs/maintenance/observability/metric-reporters/ -->

# 指标报告器（Metric Reporters）

Fluss 支持将[指标](https://fluss.apache.org/docs/maintenance/observability/monitor-metrics/)报告至外部系统。通过在 `conf/server.yaml` 中配置一个或多个报告器，即可向外部系统暴露指标。这些报告器会在每个 CoordinatorServer 和 TabletServer 启动时实例化。

配置多个报告器的示例：

```yaml
metrics.reporters: jmx,prometheus
```

## 推送模式与拉取模式（Push vs. Pull）

指标可以通过推送（Push）或拉取（Pull）方式导出。

基于推送模式的报告器通常实现 `Scheduled` 接口，定期将当前指标摘要发送至外部系统。

基于拉取模式的报告器则由外部系统主动查询获取指标。

## 过滤指标

每个报告器都支持两个过滤器：

- `metrics.reporter.<name>.filter.includes`：要导出的指标（默认：`*:*:*`）。
- `metrics.reporter.<name>.filter.excludes`：要排除的指标（默认：空）。排除规则优先级更高。

规则格式为 `<scope>[:<name>[:<type>]]`，多条规则之间使用 `;` 分隔，多个名称或类型之间使用 `,` 分隔。请使用以 `.` 分隔的逻辑作用域（不含 `fluss_` 前缀或标签值）和原始指标名称。模式支持 `*` 通配符和正则表达式。类型可为 `counter`、`gauge`、`meter` 或 `histogram`；省略名称或类型时默认匹配全部。

例如，从 PushGateway 中排除分桶（bucket）指标（含子组）和直方图（histogram）指标：

```yaml
metrics.reporter.prometheus-push.filter.includes: *:*:*
metrics.reporter.prometheus-push.filter.excludes: *.bucket;*.bucket.*;*:*:histogram
```

重启 Fluss 进程以使更改生效。

## 支持的报告器

以下各节列出了当前支持的指标报告器。

### JMX

类型：拉取（pull）

参数：

- `port` - （可选）JMX 监听连接的端口。为了能够在同一主机上运行多个报告器实例（例如 TabletServer 与 CoordinatorServer 同机部署时），建议使用端口范围，如 `9250-9260`。指定端口范围时，实际使用的端口会显示在对应的服务器日志中。如果配置了该参数，Fluss 将为指定的端口或端口范围启动额外的 JMX 连接器。指标始终可在默认的本地 JMX 接口上访问。

配置示例：

```yaml
metrics.reporters: jmx
metrics.reporter.jmx.port: 9250-9260
```

通过 JMX 暴露的指标由域名（domain）和一组键属性（key-properties）共同标识，两者合起来构成对象名称（object name）。

域名始终以 `org.apache.fluss` 开头，后跟通用指标标识符。例如：`org.apache.fluss.tabletserver.replicaCount`。

键属性列表包含与给定指标关联的所有变量的值。例如：`cluster_id=fluss1,host=localhost,server_id=1`。

因此，域名用于标识指标类，而键属性列表用于标识该指标的一个或多个实例。

### Prometheus

类型：拉取（pull）

参数：

- `metrics.reporter.prometheus.port` - （可选）Prometheus 导出器监听的端口，默认为 [9249](https://github.com/prometheus/prometheus/wiki/Default-port-allocations)。为了能够在同一主机上运行多个报告器实例（例如 TabletServer 与 CoordinatorServer 同机部署时），建议使用端口范围，如 `9250-9260`。

配置示例：

```yaml
metrics.reporters: prometheus
metrics.reporter.prometheus.port: 9250
```

Fluss 指标类型与 Prometheus 指标类型的映射关系如下：

| Fluss | Prometheus | 说明 |
| --- | --- | --- |
| Counter | Gauge | Prometheus 的 Counter 无法递减。 |
| Gauge | Gauge | 仅支持数值和布尔值。 |
| Histogram | Summary | 分位数为 0.5、0.75、0.95、0.98、0.99 和 0.999。 |
| Meter | Gauge | Gauge 导出 Meter 的速率。 |

### PrometheusPushGateway

类型：推送（push）

参数：

- `metrics.reporter.prometheus-push.host-url` - PushGateway 服务器的主机 URL，包含协议、主机名和端口。
- `metrics.reporter.prometheus-push.job-name` - 推送指标时使用的任务名称（job name）。
- `metrics.reporter.prometheus-push.push-interval` - （可选）向 Prometheus PushGateway 推送指标的时间间隔，默认为 `10 SECONDS`。
- `metrics.reporter.prometheus-push.random-job-name-suffix` - （可选）指定是否在任务名称后附加随机后缀，默认为 `true`。当同一主机上运行多个报告器实例时，此选项非常有用。
- `metrics.reporter.prometheus-push.delete-on-shutdown` - （可选）指定关闭时是否从 PushGateway 删除指标，默认为 `true`。Fluss 会尽力删除指标，但不保证一定成功。
- `metrics.reporter.prometheus-push.grouping-key` - 指定分组键（grouping key），即所有指标的分组和全局标签。标签名与值之间用 `=` 分隔，多个标签之间用 `;` 分隔，例如 `k1=v1;k2=v2`。
- `metrics.reporter.prometheus-push.username` - （可选）Prometheus PushGateway 基础认证（Basic Auth）的用户名。不设置则禁用认证。
- `metrics.reporter.prometheus-push.password` - （可选）Prometheus PushGateway 基础认证（Basic Auth）的密码。仅在配置了 `username` 时生效。

配置示例：

```yaml
metrics.reporters: prometheus-push
metrics.reporter.prometheus-push.host-url: http://localhost:9091
metrics.reporter.prometheus-push.job-name: fluss-tablet-server
metrics.reporter.prometheus-push.push-interval: 10 SECONDS
metrics.reporter.prometheus-push.random-job-name-suffix: true
metrics.reporter.prometheus-push.delete-on-shutdown: true
metrics.reporter.prometheus-push.grouping-key: instance=instance01;cluster=clusterA
metrics.reporter.prometheus-push.username: myuser
metrics.reporter.prometheus-push.password: mypassword
```

### InfluxDB

类型：推送（push）

InfluxDB 报告器同时支持 InfluxDB v2 和 InfluxDB v3，默认版本为 v3。

参数：

- `metrics.reporter.influxdb.version` - （可选）要连接的 InfluxDB 版本，默认为 `v3`。支持的值为 `v2` 和 `v3`。
- `metrics.reporter.influxdb.host-url` - InfluxDB 服务器的主机 URL，包含协议、主机名和端口。
- `metrics.reporter.influxdb.bucket` - InfluxDB 的 bucket/数据库名称。
- `metrics.reporter.influxdb.org` - InfluxDB 的组织（organization）名称。InfluxDB v2 必填，InfluxDB v3 不需要。
- `metrics.reporter.influxdb.token` - InfluxDB 认证令牌（token）。
- `metrics.reporter.influxdb.push-interval` - （可选）向 InfluxDB 报告指标的时间间隔，默认为 `10 SECONDS`。

InfluxDB v3（默认）配置示例：

```yaml
metrics.reporters: influxdb
metrics.reporter.influxdb.host-url: http://localhost:8181
metrics.reporter.influxdb.bucket: fluss_metrics
metrics.reporter.influxdb.token: your-influxdb-token
metrics.reporter.influxdb.push-interval: 10 SECONDS
```

InfluxDB v2 配置示例：

```yaml
metrics.reporters: influxdb
metrics.reporter.influxdb.version: v2
metrics.reporter.influxdb.host-url: http://localhost:8086
metrics.reporter.influxdb.bucket: fluss_metrics
metrics.reporter.influxdb.org: fluss_org
metrics.reporter.influxdb.token: your-influxdb-token
metrics.reporter.influxdb.push-interval: 10 SECONDS
```
