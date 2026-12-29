<!-- Source: https://fluss.apache.org/docs/apis/rust/metrics/ -->

# 监控指标（Metrics）

Fluss Rust 客户端为连接层、写入流水线和读取（扫描器）流水线内置了客户端侧监控指标。指标通过 [`metrics`](https://docs.rs/metrics) crate 门面（facade）发出，因此指标采集是按需开启（opt-in）的，在安装 recorder 之前不会产生任何开销。

## 工作原理

客户端从不决定指标发送到*哪里*，它只负责通过 `metrics` 门面发出指标。你的应用程序负责安装全局 **recorder**（例如 Prometheus exporter），由该 recorder 决定如何存储和暴露指标值。

- **未安装 recorder** — 每次指标调用都是零成本的空操作（no-op）。这是默认行为，除非你主动开启，否则客户端不会引入任何额外开销。
- **已安装 recorder** — 指标值会流向该 recorder 对应的后端（Prometheus、StatsD、OpenTelemetry、测试 recorder 等）。

这与 Fluss Java 客户端不同：Java 客户端在服务端的 `conf/server.yaml` 中配置指标上报器（`metrics.reporters: jmx,prometheus`）并通过插件发现。而 Rust 客户端遵循惯用的 Rust `metrics` 生态：应用程序拥有 recorder 的安装控制权，速率计算交由后端完成（例如使用 PromQL 的 `rate()`），而不是内置后台速率计算线程。

## 安装 Recorder

你可以使用任意[兼容 `metrics` 的 exporter](https://docs.rs/metrics/latest/metrics/#related-crates)。下面的示例使用 `metrics-exporter-prometheus` 暴露抓取端点：

```rust
use metrics_exporter_prometheus::PrometheusBuilder;

PrometheusBuilder::new()
    .with_http_listener(([0, 0, 0, 0], 9000))
    .install()
    .expect("failed to install Prometheus recorder");
```

在 `fluss-examples` crate 中提供了名为 `example-prometheus-metrics` 的完整可运行示例程序。

> [!WARNING]
>
> 客户端会在首次创建写入器或扫描器时缓存指标句柄，并将其绑定到当时已安装的 recorder。请在调用 `FlussConnection::new` **之前**安装全局 recorder（理想情况下作为 `main` 函数的第一步）。如果在创建写入器或扫描器之后再安装，这些指标将会绑定到空操作 recorder，永远不会出现。

## 指标目录

所有指标名称均以 `fluss.client.` 为前缀。Prometheus exporter 会将 `.` 转换为 `_`，因此 `fluss.client.writer.send_latency_ms` 在抓取时的名称为 `fluss_client_writer_send_latency_ms`。

### 连接 / RPC

针对四个可上报的 API key 按 RPC 记录，带有 `api_key` 标签（`produce_log`、`fetch_log`、`put_kv`、`lookup`）。

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `fluss.client.requests.total` | Counter | 发送到服务端的请求总数。 |
| `fluss.client.responses.total` | Counter | 从服务端收到的响应总数。 |
| `fluss.client.bytes_sent.total` | Counter | 发送的请求体字节数（不含协议帧头）。 |
| `fluss.client.bytes_received.total` | Counter | 接收的响应体字节数（不含协议帧头）。 |
| `fluss.client.request_latency_ms` | Histogram | 每个请求的往返延迟（毫秒）。 |
| `fluss.client.requests_in_flight` | Gauge | 当前正在等待响应的请求数。 |

### 写入器（Writer）

在写入流水线中记录。这些指标**不带标签**（每个进程一条时间序列），与 Java 的 `WriterMetricGroup`（不携带表标签）保持一致。

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `fluss.client.writer.send_latency_ms` | Histogram | 每次写入请求（ProduceLog / PutKv）的往返延迟。 |
| `fluss.client.writer.batch_queue_time_ms` | Histogram | 批次在累加器（accumulator）中排队等待被排空的时间。 |
| `fluss.client.writer.records_send.total` | Counter | 所有已发送批次中提交给集群的记录总数。 |
| `fluss.client.writer.bytes_send.total` | Counter | 已发送的序列化批次字节总数。 |
| `fluss.client.writer.records_retry.total` | Counter | 重新入队等待重试的记录总数。 |
| `fluss.client.writer.records_per_batch` | Histogram | 每个已发送批次的记录数。 |
| `fluss.client.writer.bytes_per_batch` | Histogram | 每个已发送批次的序列化字节数。 |
| `fluss.client.writer.buffer_total_bytes` | Gauge | 写入器缓冲区总内存大小（字节）。 |
| `fluss.client.writer.buffer_available_bytes` | Gauge | 当前可用的写入器缓冲区内存大小（字节）。 |
| `fluss.client.writer.buffer_waiting_threads` | Gauge | 因等待缓冲区内存而被阻塞的生产者线程数（反压信号）。 |

### 扫描器（Scanner）

在读取流水线中记录。带有 `database` 和 `table` 标签，因此每张被扫描的表都有各自的时间序列。

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `fluss.client.scanner.time_between_poll_ms` | Gauge | 连续两次 `poll()` 调用开始时间之间的间隔（毫秒）。 |
| `fluss.client.scanner.poll_idle_ratio` | Gauge | 挂钟时间中花费在 `poll()` 内部的比例（接近 1.0 表示处于无数据饥饿状态）。 |
| `fluss.client.scanner.last_poll_seconds_ago` | Gauge | 自最近一次 `poll()` 开始以来经过的秒数（消费者卡住信号）。 |
| `fluss.client.scanner.fetch_latency_ms` | Histogram | 每次成功 FetchLog RPC 的延迟（毫秒）。 |
| `fluss.client.scanner.fetch_requests.total` | Counter | 尝试发起的 FetchLog RPC 请求总数。 |
| `fluss.client.scanner.bytes_per_request` | Histogram | 每次成功 FetchLog 响应的序列化字节数。 |
| `fluss.client.scanner.remote_fetch_requests.total` | Counter | 远程日志下载尝试次数（包含单段重试）。 |
| `fluss.client.scanner.remote_fetch_bytes.total` | Counter | 从远程日志存储下载的字节数。 |
| `fluss.client.scanner.remote_fetch_errors.total` | Counter | 远程日志下载失败次数（每次重试均计数）。 |

## 与 Java 客户端的差异

Rust 客户端在与 Java 相同的位置记录相同的事件，但采用了更契合 `metrics` 生态的指标类型：

| 方面 | Java | Rust |
| --- | --- | --- |
| 延迟指标（`send_latency_ms`、`batch_queue_time_ms`、`fetch_latency_ms`） | Volatile-long Gauge（仅保留最新值） | Histogram（完整的 p50/p95/p99 分布） |
| 吞吐量 / 重试指标 | 在后台线程上计算的 `MeterView` 速率 | 原始 Counter；使用 PromQL `rate()` 计算速率 |
| 写入器表标签 | 无表标签 | 无表标签（保持一致） |

这些属于客户端内部实现选择，上报给服务端的值不受影响。

## 调整直方图分桶（Histogram Buckets）

`metrics-exporter-prometheus` 的默认分桶可能无法为亚毫秒级或多秒级延迟提供有意义的分位数。安装 recorder 时可以按指标配置分桶：

```rust
use metrics_exporter_prometheus::PrometheusBuilder;
use metrics::Unit;

PrometheusBuilder::new()
    .set_buckets_for_metric(
        metrics_exporter_prometheus::Matcher::Suffix("_ms".to_string()),
        &[0.5, 1.0, 5.0, 10.0, 50.0, 100.0, 500.0, 1000.0],
    )
    .expect("invalid bucket configuration")
    .with_http_listener(([0, 0, 0, 0], 9000))
    .install()
    .expect("failed to install Prometheus recorder");

let _ = Unit::Milliseconds; // 可选：注册单位以提供更丰富的元数据
```

## 基数（Cardinality）

扫描器指标带有 `database` 和 `table` 标签，因此扫描器时间序列的数量会随单个客户端扫描的表数量线性增长。通常这个数量很小，但如果客户端扫描大量短生命周期的表，时间序列数量可能会随时间增长。连接指标是有界的（四个 API key），写入器指标不带标签，因此两者都不会对基数产生显著影响。

## Grafana / PromQL 技巧

默认情况下，`metrics-exporter-prometheus` 将直方图指标作为 Prometheus **Summary** 导出（不含 `_bucket` 序列）。只有当你按上一节说明通过 `set_buckets(...)` 或 `set_buckets_for_metric(...)` 启用了分桶模式后，基于 `_bucket` 的 `histogram_quantile` 查询才有效。

```promql
# 写入吞吐量（records/sec），通过原始 Counter 计算类似 Java 风格的速率
rate(fluss_client_writer_records_send_total[1m])

# p99 发送延迟（默认 summary 模式）
fluss_client_writer_send_latency_ms{quantile="0.99"}

# p99 发送延迟（启用分桶模式）
histogram_quantile(0.99, sum(rate(fluss_client_writer_send_latency_ms_bucket[5m])) by (le))

# 反压：因等待缓冲区内存而被阻塞的生产者线程数
fluss_client_writer_buffer_waiting_threads

# 按表统计的拉取速率
sum(rate(fluss_client_scanner_fetch_requests_total[1m])) by (database, table)

# 消费者卡住告警：过去 60 秒内未调用 poll
fluss_client_scanner_last_poll_seconds_ago > 60
```

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速开始](https://fluss.apache.org/docs/quickstart/flink/)
- [路线图](https://fluss.apache.org/roadmap/)
- [下载](https://fluss.apache.org/downloads/)
- [博客](https://fluss.apache.org/blog/)

社区

- [用户案例](https://fluss.apache.org/user-stories/)
- [GitHub](https://github.com/apache/fluss)
- [Slack](https://join.slack.com/t/apache-fluss/shared_invite/zt-473vgmvjr-cmIma~_iAA4cN02o5u2pDQ)
- [欢迎](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)

资源

- [演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [问题反馈](https://github.com/apache/fluss/issues)
- [发布版本](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称以及羽毛标志均为 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。提及的所有其他商标均为其各自所有者的商标或注册商标。
