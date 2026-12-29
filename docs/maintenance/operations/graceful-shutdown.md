<!-- Source: https://fluss.apache.org/docs/maintenance/operations/graceful-shutdown/ -->

# 优雅停机（Graceful Shutdown）

Apache Fluss 提供了一套**完善的优雅停机机制**，以确保在停止服务器或服务时保障数据完整性并妥善清理资源。

本指南介绍各 Fluss 组件的停机流程、配置选项及最佳实践。

## 概述

Fluss 的优雅停机可确保：

- 所有正在进行的操作安全完成
- 各类资源得到妥善释放
- 数据一致性得以维持
- 网络连接干净关闭
- 后台任务正确终止

这些保障能够防止数据损坏，并确保系统平稳重启。

## 服务器停机

### CoordinatorServer 停机

**CoordinatorServer** 采用多阶段停机流程，按正确顺序安全终止所有服务。

#### 停机流程

1. **注册关闭钩子（Shutdown Hook）**：服务器注册 JVM 关闭钩子，在进程终止时触发优雅停机。
2. **服务终止**：按特定顺序停止所有服务以保持一致性：**CoordinatorServer 停机顺序：**
   1. Server Metric Group → Metric Registry（异步）
   2. Auto Partition Manager → IO Executor（5 秒超时）
   3. Coordinator Event Processor → Coordinator Channel Manager
   4. RPC Server（异步）→ Coordinator Service
   5. Coordinator Context → Lake Table Tiering Manager
   6. ZooKeeper Client → Authorizer
   7. Dynamic Config Manager → Lake Catalog Dynamic Loader
   8. RPC Client → Client Metric Group
3. **资源清理**：正确关闭线程池、连接及其他资源。

```bash
# 通过 SIGTERM 触发优雅停机
kill -TERM <coordinator-pid>

# 或使用停机脚本（如可用）
./bin/stop-coordinator.sh
```

### TabletServer 停机

**TabletServer** 支持**受控停机流程（controlled shutdown process）**，旨在最大限度减少数据不可用时间，并确保在进程终止前完成 Leader 权移交。

**停机顺序：**

1. Tablet Server Metric Group → Metric Registry（异步）
2. RPC Server（异步）→ Tablet Service
3. ZooKeeper Client → RPC Client → Client Metric Group
4. Scheduler → KV Manager → Remote Log Manager
5. Log Manager → Replica Manager
6. Authorizer → Dynamic Config Manager → Lake Catalog Dynamic Loader

#### 受控停机流程

1. **Leader 权移交（Leadership Transfer）**：服务器尝试将其作为 Leader 的所有分桶的 Leader 权移交给其他副本。
2. **重试逻辑**：如果 Leader 权移交失败，服务器会按可配置的时间间隔进行重试。
3. **超时处理**：达到最大重试次数后，必要时服务器将执行非优雅停机（unclean shutdown）。

```bash
# 发起受控停机
kill -TERM <tablet-server-pid>
```

#### 配置选项

受控停机流程可通过以下选项进行配置：

- **`tablet-server.controlled-shutdown.max-retries`**：在转为非优雅停机之前尝试移交 Leader 权的最大次数（默认：`3`）
- **`tablet-server.controlled-shutdown.retry-interval`**：两次重试之间的时间间隔（默认：`1000ms`）

**配置示例：**

```yaml
# server.yaml
tablet-server.controlled-shutdown.max-retries: 5
tablet-server.controlled-shutdown.retry-interval: 2000ms
```

## 监控停机过程

### 日志

Fluss 在停机过程中提供详细的日志记录：

- **INFO**：正常的停机进度
- **WARN**：重试尝试或超时警告
- **ERROR**：停机失败或异常信息

### 指标

监控与停机相关的指标：

- 停机持续时间
- 失败的停机尝试次数
- 资源清理状态

## 故障排查

### 常见问题

| 问题 | 可能原因 | 建议措施 |
| --- | --- | --- |
| **停机挂起** | 阻塞操作、线程池配置不当或死锁 | 检查无超时的阻塞调用，分析线程转储（thread dump） |
| **资源泄漏** | 未关闭的资源或连接 | 确认所有 `AutoCloseable` 资源和文件句柄均已关闭 |
| **数据丢失** | 非优雅停机或 Leader 权移交失败 | 始终对 TabletServer 使用受控停机并核查副本因子 |

### 调试步骤

1. 为停机相关组件启用 DEBUG 日志级别
2. 在停机期间监控 JVM 线程转储
3. 检查系统资源使用情况
4. 检查网络连接状态

## 配置参考

| 配置项 | 描述 | 默认值 |
| --- | --- | --- |
| `tablet-server.controlled-shutdown.max-retries` | 受控停机的最大重试次数 | 3 |
| `tablet-server.controlled-shutdown.retry-interval` | 重试尝试之间的时间间隔 | 1000ms |
| `shutdown.timeout.ms` | 通用停机超时时间 | 30000 |

## 另请参阅

- [配置参考](https://fluss.apache.org/docs/maintenance/configuration/)
- [监控与可观测性](https://fluss.apache.org/docs/maintenance/observability/monitor-metrics/)
- [升级 Fluss](https://fluss.apache.org/docs/maintenance/operations/upgrading/)
