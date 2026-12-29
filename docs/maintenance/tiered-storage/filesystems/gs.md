<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/gs/ -->

# Google Cloud Storage

[Google Cloud Storage](https://cloud.google.com/storage)（GCS）是一种面向非结构化数据的托管对象存储服务，提供高可用性、强一致性以及与 Google Cloud 生态系统的深度集成。

## 依赖项

Apache Fluss 将 Google Cloud Storage 文件系统插件发布到了 Maven Central：

| Artifact | Jar |
| --- | --- |
| Fluss Google Cloud Storage filesystem plugin | [fluss-fs-gs-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-gs/1.0.0/fluss-fs-gs-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-fs-gs</artifactId>
  <version>1.0.0</version>
</dependency>
```

请按照[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 文件。

## 手动安装 GS FS 插件

默认的 Fluss 发行版中不包含 Google Cloud Storage 支持。要启用 Google Cloud Storage 支持，您需要手动将文件系统插件安装到 Fluss 中。

1. **准备插件 JAR**：
   - 从上方[依赖项](#依赖项)章节下载 `fluss-fs-gs-1.0.0.jar`。
2. **放置插件**：将插件 JAR 文件放入 `${FLUSS_HOME}/plugins/gs/` 目录：

```bash
mkdir -p ${FLUSS_HOME}/plugins/gs/
cp fluss-fs-gs-1.0.0.jar ${FLUSS_HOME}/plugins/gs/
```

3. 如果 Fluss 集群已在运行，请重启 Fluss 以确保加载新插件。

## 配置设置

要启用 Google Cloud Storage 作为远程存储，请在 Fluss 的 `server.yaml` 中添加必需的配置。Fluss 插件同时接受 `gs.` 和 `fs.gs.` 前缀；配置项会统一以 `fs.gs.` 前缀转发到底层的 `gcs-connector`。

### 服务账号密钥文件

```yaml
# 用作 Fluss 远程存储的目录，使用 gs:// URI Scheme
remote.data.dir: gs://my-fluss-bucket/path
# 使用服务账号 JSON 密钥文件进行认证
fs.gs.auth.type: SERVICE_ACCOUNT_JSON_KEYFILE
# Fluss 主机上服务账号 JSON 密钥文件的路径
fs.gs.auth.service.account.json.keyfile: /etc/fluss/secrets/gcs-sa.json
```

### Application Default Credentials

在 GCE、GKE 或任何可用 [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials) 的环境（例如通过 Workload Identity）中运行时，插件可以自动获取凭证：

```yaml
remote.data.dir: gs://my-fluss-bucket/path
# 委托给 GCE/GKE 元数据服务器或 ADC 获取凭证
fs.gs.auth.type: APPLICATION_DEFAULT
```

`fs.gs.auth.type` 的其他有效值包括 `COMPUTE_ENGINE`、`USER_CREDENTIALS`、`ACCESS_TOKEN_PROVIDER` 和 `UNAUTHENTICATED`。有关 `fs.gs.*` 选项的完整列表，请参阅 [GCS Hadoop Connector 文档](https://github.com/GoogleCloudDataproc/hadoop-connectors/blob/master/gcs/CONFIGURATION.md)。
