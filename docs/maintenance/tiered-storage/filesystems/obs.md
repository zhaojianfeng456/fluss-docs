<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/obs/ -->

# 华为云 OBS

[华为云对象存储服务](https://www.huaweicloud.com/product/obs.html)（HuaweiCloud OBS）是一种企业级对象存储解决方案，提供业界领先的可扩展性、数据持久性、安全性和成本效益。OBS 深受金融、医疗、制造和媒体等行业组织的信赖，可帮助您安全地存储、管理、分析和保护海量数据，适用于 AI 训练、数据湖、多云备份和实时媒体处理等多种场景。

## 依赖项

Apache Fluss 将 OBS 文件系统插件发布到了 Maven Central：

| Artifact | Jar |
| --- | --- |
| Fluss OBS filesystem plugin | [fluss-fs-obs-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-obs/1.0.0/fluss-fs-obs-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-fs-obs</artifactId>
  <version>1.0.0</version>
</dependency>
```

请按照[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 文件。

## 手动安装 OBS 插件

默认的 Fluss 发行版中不包含华为云 OBS 支持。要启用 OBS 支持，您需要手动将文件系统插件安装到 Fluss 中。

1. **准备插件 JAR**：
   - 从上方[依赖项](#依赖项)章节下载 `fluss-fs-obs-1.0.0.jar`。
2. **放置插件**：将插件 JAR 文件放入 `${FLUSS_HOME}/plugins/obs/` 目录：

```bash
mkdir -p ${FLUSS_HOME}/plugins/obs/
cp fluss-fs-obs-1.0.0.jar ${FLUSS_HOME}/plugins/obs/
```

3. 如果 Fluss 集群已在运行，请重启 Fluss 以确保加载新插件。

## 配置设置

要启用华为云 OBS 作为远程存储，必须在 Fluss 的 `server.yaml` 中添加以下必需配置：

```yaml
# 用作 Fluss 远程存储的目录
remote.data.dir: obs://<your-bucket>/path/to/remote/storage
# OBS 端点，例如：https://obs.cn-north-4.myhuaweicloud.com
fs.obs.endpoint: <obs-endpoint-hostname>
# OBS 区域，例如：cn-north-4
fs.obs.region: <your-obs-region>

# 认证方式（从以下选项中二选一）

# 选项 1：直接配置凭证
# 华为云 Access Key
fs.obs.access.key: <your-access-key>
# 华为云 Secret Key
fs.obs.secret.key: <your-secret-key>

# 选项 2：安全凭证提供程序
fs.obs.security.provider: <your-credentials-provider>
```

为避免在 `server.yaml` 中直接暴露敏感的访问密钥信息，您可以选择选项 2，通过设置 `fs.obs.security.provider` 属性来使用凭证提供程序。

例如，使用环境变量进行凭证管理：

```yaml
fs.obs.security.provider: com.obs.services.EnvironmentVariableObsCredentialsProvider
```

然后，在启动 Fluss 服务之前设置以下环境变量：

```bash
export OBS_ACCESS_KEY_ID=<your-access-key>
export OBS_SECRET_ACCESS_KEY=<your-secret-key>
```

这种方式将敏感凭证移出配置文件，从而提升了安全性。
