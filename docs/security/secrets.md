<!-- Source: https://fluss.apache.org/docs/security/secrets/ -->

# 配置中的密钥管理

数据湖 Catalog 或对象存储的凭据等配置值无需以明文字面量的形式写入 `server.yaml`（或客户端配置）中。相反，配置值可以是一个指向外部数据源的**间接引用标记（indirection marker）**，Fluss 会在加载时解析它：

**conf/server.yaml**

```yaml
config.providers: directory,env
config.providers.directory.param.allowed.paths: /etc/fluss/secrets

# 从文件 /etc/fluss/secrets/s3-secret-key 读取
datalake.paimon.s3.secret-key: ${directory:/etc/fluss/secrets:s3-secret-key}
# 从环境变量读取
datalake.paimon.s3.access-key: ${env:PAIMON_S3_ACCESS_KEY}
```

这使得配置文件中不包含任何敏感密钥内容，因此可以安全地提交到版本控制系统或作为普通的 Kubernetes ConfigMap 分发，而密钥本身则保存在挂载的 `Secret` 卷或注入的环境变量中。

## 引用标记（Markers）

标记的格式为 `${provider:[path:]key}`，且必须作为**整个**配置值；嵌入在更长字符串值内部的标记不会被解析。如果需要使用以 `${` 开头的字面量值，可以通过双写美元符号进行转义：`$${literal}` 会变为 `${literal}`。与标记解析一样，转义仅在设置了 `config.providers` 时生效。

解析仅在配置加载时发生一次：包括服务端启动时、通过 `ConnectionFactory` 创建客户端连接时，以及数据湖分层服务解析其参数时。轮换密钥需要重启受影响的进程。动态修改集群配置时不允许使用标记。如果某个值看起来像标记但未设置 `config.providers`，它会作为字面量保留并记录一条警告日志。

## 提供程序（Providers）

提供程序通过 `config.providers` 显式启用；引用了未声明提供程序的标记会导致启动失败。提供程序参数通过 `config.providers.<identifier>.param.<parameter>` 传递。

| 提供程序 | 标记格式 | 说明 |
| --- | --- | --- |
| `directory` | `${directory:/dir:file}` | 按原样（UTF-8）读取 `/dir/file` 的内容。适用于作为卷挂载的 Kubernetes `Secret`（每个密钥键对应一个文件）。 |
| `env` | `${env:VAR}` | 读取环境变量，例如通过 `secretKeyRef` 注入的变量。 |
| `file` | `${file:/path/creds.properties:key}` | 从 Java properties 文件中读取单个属性。 |

读取文件系统的提供程序（`directory`、`file`）必须配置 `allowed.paths` 参数——即允许读取的根目录列表（以逗号分隔）。解析到所有根目录之外文件的标记会被拒绝，从而防止异常标记读取任意文件。`env` 提供程序可选接受 `allowlist.pattern` 参数，即环境变量名称必须匹配的正则表达式。

可以通过实现 `org.apache.fluss.config.provider.ConfigProvider` 并将其注册到 Java `ServiceLoader` 来添加自定义提供程序。该提供程序必须对加载 Fluss 本身的类加载器可见：将 JAR 包放置在服务端类路径（`lib/`）中，或为 Flink 作业将其与 Fluss 连接器打包在一起。插件目录不会被扫描。

## Kubernetes 示例

使用 Helm Chart 部署时，`secrets.mounts` / `secrets.env` 配置项会自动生成以下所有内容——请参阅[使用 Helm 部署](https://fluss.apache.org/docs/install-deploy/deploying-with-helm/#secrets-in-configuration-overrides)。

```yaml
# 作为普通 ConfigMap 分发的 server.yaml —— 不包含任何密钥
config.providers: directory
config.providers.directory.param.allowed.paths: /etc/fluss/secrets
datalake.paimon.s3.secret-key: ${directory:/etc/fluss/secrets:s3-secret-key}
```

```yaml
# Pod 规格：密钥以普通 Secret 卷的形式挂载，绝不出现在 ConfigMap 中
volumes:
  - name: fluss-secrets
    secret:
      secretName: fluss-paimon-creds
containers:
  - name: tablet-server
    volumeMounts:
      - name: fluss-secrets
        mountPath: /etc/fluss/secrets
        readOnly: true
```

通过提供程序解析的所有值均被视为敏感信息，无论配置键名称是什么，在记录配置日志时都会被隐藏。

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速上手](https://fluss.apache.org/docs/quickstart/flink/)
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

- [演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [发行版](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称及羽毛徽标均为 Apache 软件基金会（Apache Software Foundation）在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他标志可能是其各自所有者的商标或注册商标。
