<!-- Source: https://fluss.apache.org/docs/apis/python/installation/ -->

# 安装

```bash
pip install pyfluss
```

## 从源码构建（可选）

**前置要求：** Python 3.9+，Rust 1.85+

```bash
git clone https://github.com/apache/fluss.git
cd fluss/fluss-rust/bindings/python
```

安装 [maturin](https://github.com/PyO3/maturin)：

```bash
pip install maturin
```

构建并安装：

```bash
# 开发模式（可编辑安装）
maturin develop

# 或构建 wheel 包
maturin build --release
pip install target/wheels/fluss-*.whl
```

验证安装：

```python
import fluss
print("Fluss Python bindings installed successfully!")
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
