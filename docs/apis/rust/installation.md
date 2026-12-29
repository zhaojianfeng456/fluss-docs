<!-- Source: https://fluss.apache.org/docs/apis/rust/installation/ -->

# 安装

Fluss Rust 客户端以 `fluss-rs` 的名称发布在 [crates.io](https://crates.io/crates/fluss-rs) 上。该 crate 的库名称为 `fluss`，因此导入时请使用 `use fluss::...`。

```toml
[dependencies]
fluss-rs = "1.0.0"
tokio = { version = "1", features = ["full"] }
```

## 特性开关（Feature Flags）

```toml
[dependencies]
# 默认：内存和本地文件系统存储
fluss-rs = "1.0.0"

# 启用 S3 存储支持
fluss-rs = { version = "0.1", features = ["storage-s3"] }

# 启用 OSS 存储支持
fluss-rs = { version = "0.1", features = ["storage-oss"] }

# 启用所有存储后端
fluss-rs = { version = "0.1", features = ["storage-all"] }
```

可用的特性（features）：

- `storage-memory`（默认：内存存储）
- `storage-fs`（默认：本地文件系统存储）
- `storage-s3`（Amazon S3 存储）
- `storage-oss`（阿里云 OSS 存储）
- `storage-all`（所有存储后端）

## Git 或本地路径依赖

如需基于未发布的变更进行开发：

```toml
[dependencies]
# 从 Git 引入
fluss = { git = "https://github.com/apache/fluss.git", package = "fluss-rs" }

# 从本地路径引入
fluss = { path = "/path/to/fluss/fluss-rust/crates/fluss", package = "fluss-rs" }
```

> **注意：** 使用 `git` 或 `path` 依赖时，必须指定 `package = "fluss-rs"` 字段，以便 Cargo 解析正确的包，同时仍然允许使用 `use fluss::...` 导入。

## 从源码构建

**前置条件：** Rust 1.85+

```bash
git clone https://github.com/apache/fluss.git
cd fluss/fluss-rust
```

构建：

```bash
cargo build --workspace --all-targets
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
