<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/azure/ -->

# Azure Blob Storage

[Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs)（Azure Blob Storage）是一种大规模可扩展且安全的对象存储服务，适用于云原生工作负载、归档、数据湖、高性能计算（HPC）和机器学习等场景。

## 依赖项

Apache Fluss 将 Azure 文件系统插件发布到了 Maven Central：

| Artifact | Jar |
| --- | --- |
| Fluss Azure filesystem plugin | [fluss-fs-azure-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-azure/1.0.0/fluss-fs-azure-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-fs-azure</artifactId>
  <version>1.0.0</version>
</dependency>
```

请按照[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 文件。

## 手动安装 Azure FS 插件

默认的 Fluss 发行版中不包含 Azure Blob Storage 支持。要启用 Azure Blob Storage 支持，您需要手动将文件系统插件安装到 Fluss 中。

1. **准备插件 JAR**：
   - 从上方[依赖项](#依赖项)章节下载 `fluss-fs-azure-1.0.0.jar`。
2. **放置插件**：将插件 JAR 文件放入 `${FLUSS_HOME}/plugins/azure/` 目录：

```bash
mkdir -p ${FLUSS_HOME}/plugins/azure/
cp fluss-fs-azure-1.0.0.jar ${FLUSS_HOME}/plugins/azure/
```

3. 如果 Fluss 集群已在运行，请重启 Fluss 以确保加载新插件。

## 配置设置

要启用 Azure Blob Storage 作为远程存储，必须在 Fluss 的 `server.yaml` 中添加以下必需配置：

```yaml
# 用作 Fluss 远程存储的目录，使用 Azure Data Lake Storage URI
remote.data.dir: abfs://fluss@flussblob.dfs.core.windows.net/path
# Azure Blob Storage 账户的访问密钥
fs.azure.account.key: 09a295d5-3da5-4435-a660-f438b331ade8
# 用于基于 Token 认证的 OAuth 账户提供程序类型
fs.azure.account.oauth.provider.type: org.apache.fluss.fs.azure.token.DynamicTemporaryAzureCredentialsProvider
# 用于基于 Token 认证的 OAuth2 客户端 ID
fs.azure.account.oauth2.client.id: ed953f8a-d5e9-481c-b355-62794f178f66
# 用于基于 Token 认证的 OAuth2 客户端密钥
fs.azure.account.oauth2.client.secret: ec29f904-64f6-4372-831a-dc28ec818683
# 用于基于 Token 认证生成访问令牌的 OAuth2 端点
fs.azure.account.oauth2.client.endpoint: https://login.microsoftonline.com/154b1d91-2d07-4e3a-beb6-9261ab4926ab/oauth2/token
```
