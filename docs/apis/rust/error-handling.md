<!-- Source: https://fluss.apache.org/docs/apis/rust/error-handling/ -->

# 错误处理

Fluss Rust 客户端为所有可能失败的操作提供了统一的 `Error` 类型和 `Result<T>` 类型别名。

## 基本用法

```rust
use fluss::error::{Error, Result};

// 所有操作均返回 Result<T>
let conn = FlussConnection::new(config).await?;
let admin = conn.get_admin()?;
let table = conn.get_table(&table_path).await?;
```

你可以使用 `?` 运算符向上传播错误，或使用 `match` 匹配特定变体以进行细粒度处理。

## 匹配错误变体

```rust
use fluss::error::Error;

match result {
    Ok(val) => {
        // 处理成功结果
    }
    Err(Error::RpcError { message, .. }) => {
        eprintln!("RPC failure: {}", message);
    }
    Err(Error::UnsupportedOperation { message }) => {
        eprintln!("Unsupported: {}", message);
    }
    Err(Error::FlussAPIError { api_error }) => {
        eprintln!("Server error: {}", api_error);
    }
    Err(e) => {
        eprintln!("Unexpected error: {}", e);
    }
}
```

## 错误变体列表

| 变体 | 描述 |
| --- | --- |
| `UnexpectedError` | 带有消息和可选错误源的通用意外错误 |
| `IoUnexpectedError` | I/O 错误（网络、文件系统） |
| `RemoteStorageUnexpectedError` | 远程存储错误（OpenDAL 后端故障） |
| `RpcError` | RPC 通信故障（连接被拒绝、超时） |
| `RowConvertError` | 行转换失败（类型不匹配、无效数据） |
| `ArrowError` | Arrow 数据处理错误（Schema 不匹配、编码错误） |
| `IllegalArgument` | 传递给 API 方法的参数无效 |
| `UnsupportedOperation` | 当前表类型不支持该操作 |
| `FlussAPIError` | Fluss 集群返回的服务端 API 错误 |

服务端错误以带有特定错误码的 `FlussAPIError` 表示。使用 `api_error()` 辅助方法可以更优雅地匹配它们：

```rust
use fluss::error::FlussError;

match result {
    Err(ref e) if e.api_error() == Some(FlussError::InvalidTableException) => {
        eprintln!("Invalid table: {}", e);
    }
    Err(ref e) if e.api_error() == Some(FlussError::PartitionNotExists) => {
        eprintln!("Partition does not exist: {}", e);
    }
    Err(ref e) if e.api_error() == Some(FlussError::LeaderNotAvailableException) => {
        eprintln!("Leader not available: {}", e);
    }
    Err(ref e) if e.api_error() == Some(FlussError::AuthenticateException) => {
        eprintln!("Authentication failed: {}", e);
    }
    _ => {}
}
```

## 重试逻辑

某些错误是瞬时性的，例如服务端暂时不可用、正在进行 Leader 选举或负载过高。可以使用 `is_retriable()` 来决定是重试操作，还是将其视为永久性错误。

任何 `Error` 值都可以直接调用 `Error::is_retriable()`。`RpcError` 始终可重试；`FlussAPIError` 委托给服务端错误码判断；所有其他变体均返回 `false`。

```rust
use fluss::error::Error;

match writer.append(&row) {
    Ok(_) => {}
    Err(ref e) if e.is_retriable() => {
        // 瞬时性故障 — 可安全重试
    }
    Err(e) => {
        // 永久性故障 — 记录日志并中止
        eprintln!("Fatal error: {}", e);
    }
}
```

### 可重试的错误变体

| 变体 / 错误 | 错误码 | 原因 |
| --- | --- | --- |
| `Error::RpcError` | — | 网络层故障，始终可重试 |
| `FlussError::NetworkException` | 1 | 服务端断开连接 |
| `FlussError::CorruptMessage` | 3 | CRC 校验或大小错误 |
| `FlussError::SchemaNotExist` | 9 | Schema 可能尚未存在 |
| `FlussError::LogStorageException` | 10 | 瞬时性日志存储错误 |
| `FlussError::KvStorageException` | 11 | 瞬时性 KV 存储错误 |
| `FlussError::NotLeaderOrFollower` | 12 | 正在进行 Leader 选举 |
| `FlussError::CorruptRecordException` | 14 | 记录损坏 |
| `FlussError::UnknownTableOrBucketException` | 21 | 元数据尚不可用 |
| `FlussError::RequestTimeOut` | 25 | 请求超时 |
| `FlussError::StorageException` | 26 | 瞬时性存储错误 |
| `FlussError::NotEnoughReplicasAfterAppendException` | 28 | 已写入服务端但 ISR 数量不足 |
| `FlussError::NotEnoughReplicasException` | 29 | 写入时 ISR 数量不足 |
| `FlussError::LeaderNotAvailableException` | 44 | 分区无可用 Leader |

所有其他 `Error` 变体（例如 `RowConvertError`、`IllegalArgument`、`UnsupportedOperation`）调用 `is_retriable()` 时始终返回 `false`。

## 常见错误场景

### 连接被拒绝

Fluss 集群未运行或地址配置不正确。

```rust
let result = FlussConnection::new(config).await;
match result {
    Err(Error::RpcError { message, .. }) => {
        eprintln!("Cannot connect to cluster: {}", message);
    }
    _ => {}
}
```

### 表不存在

表不存在或已被删除。

```rust
use fluss::error::{Error, FlussError};

// Admin 操作返回 FlussError::TableNotExist（错误码 7）
let result = admin.drop_table(&table_path, false).await;
match result {
    Err(ref e) if e.api_error() == Some(FlussError::TableNotExist) => {
        eprintln!("Table not found: {}", e);
    }
    _ => {}
}

// conn.get_table() 包装错误的方式不同，直接匹配 FlussAPIError
let result = conn.get_table(&table_path).await;
match result {
    Err(Error::FlussAPIError { ref api_error }) => {
        eprintln!("Server error (code {}): {}", api_error.code, api_error.message);
    }
    _ => {}
}
```

### 分区不存在

分区表上不存在指定的分区。

```rust
use fluss::error::FlussError;

let result = admin.drop_partition(&table_path, &spec, false).await;
match result {
    Err(ref e) if e.api_error() == Some(FlussError::PartitionNotExists) => {
        eprintln!("Partition does not exist: {}", e);
    }
    _ => {}
}
```

### 认证失败

SASL 凭据不正确或用户不存在。

```rust
use fluss::error::{Error, FlussError};

let result = FlussConnection::new(config).await;
match result {
    Err(ref e) if e.api_error() == Some(FlussError::AuthenticateException) => {
        eprintln!("Authentication failed: {}", e);
    }
    _ => {}
}
```

### Schema 不匹配

行数据与预期的表 Schema 不匹配。

```rust
let result = writer.append(&row);
match result {
    Err(Error::RowConvertError { .. }) => {
        eprintln!("Row does not match table schema");
    }
    _ => {}
}
```

## 在应用代码中使用 `Result<T>`

`fluss::error::Result<T>` 类型别名让你可以在应用函数中方便地结合 `?` 运算符使用 Fluss 错误：

```rust
use fluss::error::Result;

async fn my_pipeline() -> Result<()> {
    let conn = FlussConnection::new(config).await?;
    let admin = conn.get_admin()?;
    let table = conn.get_table(&table_path).await?;
    let writer = table.new_append()?.create_writer()?;
    writer.append(&row)?;
    writer.flush().await?;
    Ok(())
}
```

对于同时使用其他错误类型与 Fluss 错误的应用程序，你可以通过标准 `From` / `Into` trait 进行转换，或者使用 `anyhow` 等 crate：

```rust
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    let conn = FlussConnection::new(config).await?;
    // fluss::error::Error 实现了 std::error::Error，
    // 因此会自动转换为 anyhow::Error
    Ok(())
}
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
