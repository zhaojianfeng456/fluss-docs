<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/oss/ -->

# 阿里云 OSS

## OSS：对象存储服务

[阿里云对象存储服务](https://www.aliyun.com/product/oss)（Aliyun OSS）应用广泛，尤其深受中国云用户的欢迎，能够为各种业务场景提供云对象存储服务。

## 依赖项

Apache Fluss 将 OSS 文件系统插件发布到了 Maven Central：

| Artifact | Jar |
| --- | --- |
| Fluss OSS filesystem plugin | [fluss-fs-oss-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-oss/1.0.0/fluss-fs-oss-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-fs-oss</artifactId>
  <version>1.0.0</version>
</dependency>
```

请按照[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 文件。

## 配置设置

要启用 OSS 作为远程存储，必须在 Fluss 的 `server.yaml` 中添加以下必需配置：

```yaml
# 用作 Fluss 远程存储的目录
remote.data.dir: oss://<your-bucket>/path/to/remote/storage
# 要连接的阿里云 OSS 端点，例如：oss-cn-hangzhou.aliyuncs.com
fs.oss.endpoint: <your-endpoint>
# 用于获取 STS Token 的阿里云 STS 端点，例如：sts.cn-hangzhou.aliyuncs.com
fs.oss.sts.endpoint: <your-sts-endpoint>
# 从 STS 端点获取 STS Token 对应的角色，例如：acs:ram::123456789012:role/testrole
fs.oss.roleArn: <your-role-arn>

# 认证方式（从以下选项中二选一）

# 选项 1：直接配置凭证
# 阿里云 AccessKey ID
fs.oss.accessKeyId: <your-access-key>
# 阿里云 AccessKey Secret
fs.oss.accessKeySecret: <your-secret-key>

# 选项 2：安全凭证提供程序
fs.oss.credentials.provider: <your-credentials-provider>
```

为避免在 `server.yaml` 中直接暴露敏感的访问密钥信息，您可以选择选项 2，通过设置 `fs.oss.credentials.provider` 属性来使用凭证提供程序。

例如，使用环境变量进行凭证管理：

```yaml
fs.oss.credentials.provider: com.aliyun.oss.common.auth.EnvironmentVariableCredentialsProvider
```

然后，在启动 Fluss 服务之前设置以下环境变量：

```bash
export OSS_ACCESS_KEY_ID=<your-access-key>
export OSS_ACCESS_KEY_SECRET=<your-secret-key>
```

这种方式将敏感凭证移出配置文件，从而提升了安全性。

## 基于 Token 的认证

客户端在访问远程存储（例如读取 Snapshot 或分层日志）时，必须从 Fluss 集群获取 STS Token。因此您必须配置 `fs.oss.sts.endpoint` 和 `fs.oss.roleArn`。`fs.oss.sts.endpoint` 是用于获取 STS Token 的 STS 端点（例如杭州地域为 `sts.cn-hangzhou.aliyuncs.com`），您可以在[阿里云 STS 服务接入地址](https://help.aliyun.com/zh/ram/developer-reference/api-sts-2015-04-01-endpoint)中查找不同地域对应的端点。`fs.oss.roleArn` 指定从 STS 端点获取的 STS Token 所扮演的角色，格式应为 `acs:ram::<aliyun-account-id>:role/<role-name>`，例如 `acs:ram::123456789012:role/testrole`。由于客户端将使用该 STS Token 读取远程存储，因此必须为该角色授予远程存储的读取权限。更多详情请参阅 [AssumeRole](https://help.aliyun.com/zh/ram/developer-reference/api-sts-2015-04-01-assumerole)。

除上述配置外，您还可以在 Fluss 的 `server.yaml` 中定义 [Hadoop OSS 文档](http://hadoop.apache.org/docs/current/hadoop-aliyun/tools/hadoop-aliyun/index.html) 中提到的配置项。Hadoop OSS 文档中定义的这些配置项属于高级配置，通常用于性能调优。
