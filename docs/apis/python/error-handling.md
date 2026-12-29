<!-- Source: https://fluss.apache.org/docs/apis/python/error-handling/ -->

# 错误处理

客户端会对所有 Fluss 特定错误抛出 `fluss.FlussError`。每个错误都包含 `message` 和 `error_code` 属性。

## 基本用法

```python
import fluss

try:
    await admin.create_table(table_path, table_descriptor)
except fluss.FlussError as e:
    print(f"Error (code {e.error_code}): {e.message}")
```

## 错误码

服务端错误带有特定的错误码（>0 或 -1）。客户端错误（连接失败、类型不匹配等）使用 `ErrorCode.CLIENT_ERROR`（-2）。可使用 `fluss.ErrorCode` 匹配特定错误码：

```python
import fluss

try:
    await admin.drop_table(table_path)
except fluss.FlussError as e:
    if e.error_code == fluss.ErrorCode.TABLE_NOT_EXIST:
        print("Table does not exist")
    elif e.error_code == fluss.ErrorCode.PARTITION_NOT_EXISTS:
        print("Partition does not exist")
    elif e.error_code == fluss.ErrorCode.CLIENT_ERROR:
        print(f"Client-side error: {e.message}")
    else:
        print(f"Server error (code {e.error_code}): {e.message}")
```

### 常见错误码

| 常量 | 错误码 | 说明 |
| --- | --- | --- |
| `ErrorCode.CLIENT_ERROR` | -2 | 客户端错误（非服务端返回） |
| `ErrorCode.UNKNOWN_SERVER_ERROR` | -1 | 未知的服务端错误 |
| `ErrorCode.NETWORK_EXCEPTION` | 1 | 服务端在返回响应前断开连接 |
| `ErrorCode.DATABASE_NOT_EXIST` | 4 | 数据库不存在 |
| `ErrorCode.DATABASE_ALREADY_EXIST` | 6 | 数据库已存在 |
| `ErrorCode.TABLE_NOT_EXIST` | 7 | 表不存在 |
| `ErrorCode.TABLE_ALREADY_EXIST` | 8 | 表已存在 |
| `ErrorCode.INVALID_TABLE_EXCEPTION` | 15 | 无效的表操作 |
| `ErrorCode.REQUEST_TIME_OUT` | 25 | 请求超时 |
| `ErrorCode.PARTITION_NOT_EXISTS` | 36 | 分区不存在 |
| `ErrorCode.PARTITION_ALREADY_EXISTS` | 42 | 分区已存在 |
| `ErrorCode.PARTITION_SPEC_INVALID_EXCEPTION` | 43 | 无效的分区规范 |
| `ErrorCode.LEADER_NOT_AVAILABLE_EXCEPTION` | 44 | 分区没有可用的 Leader |
| `ErrorCode.AUTHENTICATE_EXCEPTION` | 46 | 身份认证失败（凭据错误） |

完整命名常量列表请参阅 `fluss.ErrorCode`。

## 重试逻辑

部分错误属于瞬态错误，例如服务端暂时不可用、正在进行 Leader 选举或负载过高。可以使用 `is_retriable` 来决定是否重试操作，而不是将错误视为永久性失败。

`FlussError.is_retriable` 是异常对象上直接可用的属性：

```python
import fluss

try:
    await writer.append(row)
except fluss.FlussError as e:
    if e.is_retriable:
        # 瞬态故障——可以安全重试
        pass
    else:
        # 永久性故障——记录日志并中止
        print(f"Fatal error (code {e.error_code}): {e.message}")
```

### 可重试错误码

| 常量 | 错误码 | 原因 |
| --- | --- | --- |
| `ErrorCode.NETWORK_EXCEPTION` | 1 | 服务端断开连接 |
| `ErrorCode.CORRUPT_MESSAGE` | 3 | CRC 校验或大小错误 |
| `ErrorCode.SCHEMA_NOT_EXIST` | 9 | Schema 可能尚未存在 |
| `ErrorCode.LOG_STORAGE_EXCEPTION` | 10 | 瞬态日志存储错误 |
| `ErrorCode.KV_STORAGE_EXCEPTION` | 11 | 瞬态 KV 存储错误 |
| `ErrorCode.NOT_LEADER_OR_FOLLOWER` | 12 | 正在进行 Leader 选举 |
| `ErrorCode.CORRUPT_RECORD_EXCEPTION` | 14 | 记录损坏 |
| `ErrorCode.UNKNOWN_TABLE_OR_BUCKET_EXCEPTION` | 21 | 元数据尚未就绪 |
| `ErrorCode.REQUEST_TIME_OUT` | 25 | 请求超时 |
| `ErrorCode.STORAGE_EXCEPTION` | 26 | 瞬态存储错误 |
| `ErrorCode.NOT_ENOUGH_REPLICAS_AFTER_APPEND_EXCEPTION` | 28 | 已写入服务端，但 ISR 副本数不足 |
| `ErrorCode.NOT_ENOUGH_REPLICAS_EXCEPTION` | 29 | 写入时 ISR 副本数不足 |
| `ErrorCode.LEADER_NOT_AVAILABLE_EXCEPTION` | 44 | 分区没有可用的 Leader |

客户端错误（`ErrorCode.CLIENT_ERROR`，错误码 -2）的 `is_retriable` 始终返回 `False`。

## 常见错误场景

### 连接被拒绝

Fluss 集群未运行或地址配置不正确。

```python
try:
    config = fluss.Config({"bootstrap.servers": "127.0.0.1:9123"})
    conn = await fluss.FlussConnection.create(config)
except fluss.FlussError as e:
    # 连接失败时 error_code == ErrorCode.CLIENT_ERROR
    print(f"Cannot connect to cluster: {e.message}")
```

### 表不存在

表不存在或已被删除。

```python
try:
    await admin.drop_table(table_path)
except fluss.FlussError as e:
    if e.error_code == fluss.ErrorCode.TABLE_NOT_EXIST:
        print("Table not found")
```

### 分区不存在

在创建分区之前向分区表写入数据。

```python
try:
    await admin.drop_partition(table_path, {"region": "US"})
except fluss.FlussError as e:
    if e.error_code == fluss.ErrorCode.PARTITION_NOT_EXISTS:
        print("Partition does not exist, create it first")
```

### 身份认证失败

SASL 凭据不正确或用户不存在。

```python
try:
    config = fluss.Config({
        "bootstrap.servers": "127.0.0.1:9123",
        "client.security.protocol": "sasl",
        "client.security.sasl.username": "admin",
        "client.security.sasl.password": "wrong-password",
    })
    conn = await fluss.FlussConnection.create(config)
except fluss.FlussError as e:
    if e.error_code == fluss.ErrorCode.AUTHENTICATE_EXCEPTION:
        print(f"Authentication failed: {e.message}")
```

### Schema 不匹配

行数据与表的 Schema 不匹配。

```python
try:
    writer.append({"wrong_column": "value"})
    await writer.flush()
except fluss.FlussError as e:
    # 类型/Schema 不匹配时 error_code == ErrorCode.CLIENT_ERROR
    print(f"Schema mismatch: {e.message}")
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
- [隐私](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation，采用 Apache License, Version 2.0 许可。

Apache、Apache 项目名称以及羽毛徽标是 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。提及的所有其他商标可能是其各自所有者的商标或注册商标。
