<!-- Source: https://fluss.apache.org/docs/apis/cpp/error-handling/ -->

# 错误处理

所有 C++ 客户端操作均返回 `fluss::Result` 结构体，而不是抛出异常。这为您提供了显式的错误处理控制权。

## `Result` 结构体

```cpp
#include "fluss.hpp"

// 所有操作均返回 fluss::Result
fluss::Result result = admin.CreateTable(path, descriptor);
if (!result.Ok()) {
    std::cerr << "Error code: " << result.error_code << std::endl;
    std::cerr << "Error message: " << result.error_message << std::endl;
}
```

| 字段 / 方法 | 类型 | 说明 |
| --- | --- | --- |
| `error_code` | `int32_t` | 0 表示成功，非 0 表示错误 |
| `error_message` | `std::string` | 人类可读的错误描述 |
| `Ok()` | `bool` | 如果操作成功返回 `true` |

## 处理错误

在每次操作后检查 `Result` 并决定如何响应，例如记录日志并继续、重试或中止：

```cpp
fluss::Connection conn;
fluss::Result result = fluss::Connection::Create(config, conn);
if (!result.Ok()) {
    // 根据需要记录日志、重试或向上传播错误
    std::cerr << "Connection failed (code " << result.error_code
              << "): " << result.error_message << std::endl;
    return 1;
}
```

## 连接状态检查

在使用连接或对象之前，使用 `Available()` 验证其是否有效：

```cpp
fluss::Connection conn;
if (!conn.Available()) {
    // 连接尚未初始化或已被移动
}

fluss::Configuration config;
config.bootstrap_servers = "127.0.0.1:9123";
fluss::Result result = fluss::Connection::Create(config, conn);
if (result.Ok() && conn.Available()) {
    // 连接已就绪，可以使用
}
```

## 错误码

服务端错误会携带特定的错误码（>0 或 -1）。客户端错误（连接失败、类型不匹配等）使用 `ErrorCode::CLIENT_ERROR`（-2）。使用 `fluss::ErrorCode` 匹配特定错误码：

```cpp
fluss::Result result = admin.DropTable(table_path);
if (!result.Ok()) {
    if (result.error_code == fluss::ErrorCode::TABLE_NOT_EXIST) {
        std::cerr << "Table does not exist" << std::endl;
    } else if (result.error_code == fluss::ErrorCode::PARTITION_NOT_EXISTS) {
        std::cerr << "Partition does not exist" << std::endl;
    } else if (result.error_code == fluss::ErrorCode::CLIENT_ERROR) {
        std::cerr << "Client-side error: " << result.error_message << std::endl;
    } else {
        std::cerr << "Server error (code " << result.error_code
                  << "): " << result.error_message << std::endl;
    }
}
```

### 常见错误码

| 常量 | 错误码 | 说明 |
| --- | --- | --- |
| `ErrorCode::CLIENT_ERROR` | -2 | 客户端错误（非服务端返回） |
| `ErrorCode::UNKNOWN_SERVER_ERROR` | -1 | 未知服务端错误 |
| `ErrorCode::NETWORK_EXCEPTION` | 1 | 服务端在响应前断开连接 |
| `ErrorCode::DATABASE_NOT_EXIST` | 4 | 数据库不存在 |
| `ErrorCode::DATABASE_ALREADY_EXIST` | 6 | 数据库已存在 |
| `ErrorCode::TABLE_NOT_EXIST` | 7 | 表不存在 |
| `ErrorCode::TABLE_ALREADY_EXIST` | 8 | 表已存在 |
| `ErrorCode::INVALID_TABLE_EXCEPTION` | 15 | 无效的表操作 |
| `ErrorCode::REQUEST_TIME_OUT` | 25 | 请求超时 |
| `ErrorCode::PARTITION_NOT_EXISTS` | 36 | 分区不存在 |
| `ErrorCode::PARTITION_ALREADY_EXISTS` | 42 | 分区已存在 |
| `ErrorCode::PARTITION_SPEC_INVALID_EXCEPTION` | 43 | 无效的分区规范 |
| `ErrorCode::LEADER_NOT_AVAILABLE_EXCEPTION` | 44 | 分区无可用 Leader |
| `ErrorCode::AUTHENTICATE_EXCEPTION` | 46 | 认证失败（凭据错误） |

完整命名常量列表请参见 `fluss.hpp` 中的 `fluss::ErrorCode`。

## 重试逻辑

部分错误属于瞬态错误，此时服务端可能暂时不可用、正处于选举过程中或负载过高。可以使用 `IsRetriable()` 来决定是否重试操作，而不是将错误视为永久性失败。

`ErrorCode::IsRetriable(int32_t code)` 是直接提供在错误码上的静态辅助方法：

```cpp
fluss::Result result = writer.Append(row);
if (!result.Ok()) {
    if (result.IsRetriable()) {
        // 瞬态失败 — 可以安全重试
    } else {
        // 永久性失败 — 记录日志并中止
        std::cerr << "Fatal error (code " << result.error_code
                  << "): " << result.error_message << std::endl;
    }
}
```

`Result::IsRetriable()` 委托给 `ErrorCode::IsRetriable()`，因此也可以直接传入错误码调用：

```cpp
if (fluss::ErrorCode::IsRetriable(result.error_code)) {
    // 重试
}
```

### 可重试错误码

| 常量 | 错误码 | 原因 |
| --- | --- | --- |
| `ErrorCode::NETWORK_EXCEPTION` | 1 | 服务端断开连接 |
| `ErrorCode::CORRUPT_MESSAGE` | 3 | CRC 或大小错误 |
| `ErrorCode::SCHEMA_NOT_EXIST` | 9 | Schema 可能不存在 |
| `ErrorCode::LOG_STORAGE_EXCEPTION` | 10 | 瞬态日志存储错误 |
| `ErrorCode::KV_STORAGE_EXCEPTION` | 11 | 瞬态 KV 存储错误 |
| `ErrorCode::NOT_LEADER_OR_FOLLOWER` | 12 | 正在进行 Leader 选举 |
| `ErrorCode::CORRUPT_RECORD_EXCEPTION` | 14 | 记录损坏 |
| `ErrorCode::UNKNOWN_TABLE_OR_BUCKET_EXCEPTION` | 21 | 元数据尚未可用 |
| `ErrorCode::REQUEST_TIME_OUT` | 25 | 请求超时 |
| `ErrorCode::STORAGE_EXCEPTION` | 26 | 瞬态存储错误 |
| `ErrorCode::NOT_ENOUGH_REPLICAS_AFTER_APPEND_EXCEPTION` | 28 | 已写入服务端，但 ISR 副本数不足 |
| `ErrorCode::NOT_ENOUGH_REPLICAS_EXCEPTION` | 29 | 写入时 ISR 副本数不足 |
| `ErrorCode::LEADER_NOT_AVAILABLE_EXCEPTION` | 44 | 分区无可用 Leader |

客户端错误（`ErrorCode::CLIENT_ERROR`，错误码 -2）调用 `IsRetriable()` 始终返回 `false`。

## 常见错误场景

### 连接被拒绝

集群未运行或地址不正确：

```cpp
fluss::Configuration config;
config.bootstrap_servers = "127.0.0.1:9123";
fluss::Connection conn;
fluss::Result result = fluss::Connection::Create(config, conn);
if (!result.Ok()) {
    // "Connection refused" 或超时错误
    std::cerr << "Cannot connect to cluster: " << result.error_message << std::endl;
}
```

### 表不存在

尝试访问不存在的表：

```cpp
fluss::Table table;
fluss::Result result = conn.GetTable(fluss::TablePath("fluss", "nonexistent"), table);
if (!result.Ok()) {
    if (result.error_code == fluss::ErrorCode::TABLE_NOT_EXIST) {
        std::cerr << "Table not found" << std::endl;
    }
}
```

### 分区不存在

在创建分区之前向分区主键表写入数据：

```cpp
// 如果未先创建分区，该操作将失败
auto row = table.NewRow();
row.Set("user_id", 1);
row.Set("region", "US");
row.Set("score", static_cast<int64_t>(100));
fluss::WriteResult wr;
fluss::Result result = writer.Upsert(row, wr);
if (!result.Ok()) {
    if (result.error_code == fluss::ErrorCode::PARTITION_NOT_EXISTS) {
        std::cerr << "Partition not found, create partitions before writing" << std::endl;
    }
}
```

### 认证失败

SASL 凭据不正确或用户不存在：

```cpp
fluss::Configuration config;
config.bootstrap_servers = "127.0.0.1:9123";
config.security_protocol = "sasl";
config.security_sasl_username = "admin";
config.security_sasl_password = "wrong-password";

fluss::Connection conn;
fluss::Result result = fluss::Connection::Create(config, conn);
if (!result.Ok()) {
    if (result.error_code == fluss::ErrorCode::AUTHENTICATE_EXCEPTION) {
        std::cerr << "Authentication failed: " << result.error_message << std::endl;
    }
}
```

### Schema 不匹配

写入时使用了错误的类型或列索引：

```cpp
fluss::GenericRow row;
// 为列设置错误的类型将在行发送到服务端时返回错误
row.SetString(0, "not_an_integer");  // 第 0 列期望 Int
fluss::Result result = writer.Append(row);
if (!result.Ok()) {
    std::cerr << "Schema mismatch: " << result.error_message << std::endl;
}
```

## 最佳实践

1. **始终检查 `Result`**：切勿忽略返回 `Result` 的操作的返回值。
2. **优雅地处理错误**：记录错误并进行重试或优雅失败，而非直接崩溃。
3. **验证连接状态**：在执行操作前使用 `Available()` 检查连接有效性。
4. **写入前先创建分区**：对于分区主键表，务必在尝试 upsert 之前先创建分区。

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
- [欢迎加入](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)
资源

- [技术演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [版本发布](https://github.com/apache/fluss/releases)
Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称及羽毛徽标是 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他商标均归其各自所有者所有。
