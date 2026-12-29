<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/cos/ -->

# 腾讯云 COS

[腾讯云对象存储](https://cloud.tencent.com/product/cos)（Tencent Cloud COS）是腾讯云提供的分布式存储服务，用于存储海量数据，具有高可扩展性、低成本、高可靠性和高安全性等特点。

## 手动安装 COS 插件

默认的 Fluss 发行版中不包含腾讯云 COS 支持。要启用 COS 支持，您需要手动将文件系统插件安装到 Fluss 中。

1. **准备插件 JAR**：
   - 从 [Maven 仓库](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-cos/1.0.0/fluss-fs-cos-1.0.0.jar)下载 `fluss-fs-cos-1.0.0.jar`。
2. **放置插件**：将插件 JAR 文件放入 `${FLUSS_HOME}/plugins/cos/` 目录：

```bash
mkdir -p ${FLUSS_HOME}/plugins/cos/
cp fluss-fs-cos-1.0.0.jar ${FLUSS_HOME}/plugins/cos/
```

3. 如果 Fluss 集群已在运行，请重启 Fluss 以确保加载新插件。

## 配置设置

要启用腾讯云 COS 作为远程存储，必须在 Fluss 的 `server.yaml` 中添加以下必需配置：

```yaml
# 用作 Fluss 远程存储的目录
remote.data.dir: cosn://<your-bucket>/path/to/remote/storage
# COS 端点后缀，例如：cos.ap-guangzhou.myqcloud.com
fs.cosn.bucket.endpoint_suffix: <your-endpoint-suffix>
# COS 地域，例如：ap-guangzhou
fs.cosn.userinfo.region: <your-cos-region>

# 认证方式（从以下选项中二选一）

# 选项 1：直接配置凭证
# 腾讯云 SecretId
fs.cosn.userinfo.secretId: <your-secret-id>
# 腾讯云 SecretKey
fs.cosn.userinfo.secretKey: <your-secret-key>

# 选项 2：安全凭证提供程序
fs.cosn.credentials.provider: <your-credentials-provider>
```

为避免在 `server.yaml` 中直接暴露敏感的访问密钥信息，您可以选择选项 2，通过设置 `fs.cosn.credentials.provider` 属性来使用凭证提供程序。

例如，使用环境变量进行凭证管理：

```yaml
fs.cosn.credentials.provider: org.apache.hadoop.fs.cosn.auth.EnvironmentVariableCredentialsProvider
```

然后，在启动 Fluss 服务之前设置以下环境变量：

```bash
export COSN_SECRET_ID=<your-secret-id>
export COSN_SECRET_KEY=<your-secret-key>
```

这种方式将敏感凭证移出配置文件，从而提升了安全性。

## 基于 Token 的认证

客户端在访问远程存储（例如读取 Snapshot 或分层日志）时，必须从 Fluss 集群获取临时凭证（STS Token）。

Fluss 使用腾讯云 STS 的 [GetFederationToken](https://cloud.tencent.com/document/product/1312/48195) API 来获取临时凭证。与 `AssumeRole` 不同，`GetFederationToken` 不需要角色 ARN，而是直接根据调用者的永久凭证（`secretId` / `secretKey`）生成临时凭证。

要启用此功能，您必须配置调用 STS API 所需的 `fs.cosn.userinfo.region`。`fs.cosn.userinfo.region` 指定存储桶所在的 COS 地域，例如 `ap-guangzhou`、`ap-beijing` 等。您可以在[腾讯云 COS 地域与访问域名](https://cloud.tencent.com/document/product/436/6224)中查找不同的地域。

### 工作原理

1. Fluss 服务端使用配置的永久凭证调用 `GetFederationToken`，获取由临时 SecretId、临时 SecretKey 和会话 Token 组成的临时凭证。
2. 默认情况下，临时凭证被授予作用域为 `remote.data.dir` 所配置存储桶的 **完整 COS 读写权限**（`name/cos:*`），**有效期为 1 小时**。您可以通过将 `fs.cosn.security.token.policy` 设置为自定义 STS 策略 JSON 来覆盖此默认策略。
3. 临时凭证会被分发给客户端，客户端使用该凭证直接访问 COS。
4. Fluss 会在凭证过期前自动刷新凭证。

> [!NOTE]
>
> 临时凭证的实际有效权限是永久凭证权限与 `GetFederationToken` 请求中指定策略的**交集**。因此，永久凭证（在 `server.yaml` 中配置的 `secretId` / `secretKey`）必须具备足够的 COS 权限。更多详情请参阅[腾讯云 COS 访问策略](https://cloud.tencent.com/document/product/436/6884)。

## 高级配置

除上述配置外，您还可以在 Fluss 的 `server.yaml` 中定义 [Hadoop-COS 文档](https://hadoop.apache.org/docs/current/hadoop-cos/cloud-storage/index.html)中提到的配置项。Hadoop-COS 文档中定义的这些配置项属于高级配置，通常用于性能调优。
