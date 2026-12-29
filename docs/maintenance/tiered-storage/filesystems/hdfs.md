<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/hdfs/ -->

# HDFS

[HDFS（Hadoop 分布式文件系统）](https://hadoop.apache.org/docs/stable/) 是 Hadoop 应用程序使用的主要存储系统。Fluss 支持将 HDFS 用作远程存储。

## 依赖项

Apache Fluss 将 HDFS 文件系统插件发布到了 Maven Central：

| Artifact | Jar |
| --- | --- |
| Fluss HDFS filesystem plugin | [fluss-fs-hdfs-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-fs-hdfs/1.0.0/fluss-fs-hdfs-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-fs-hdfs</artifactId>
  <version>1.0.0</version>
</dependency>
```

请按照[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 文件。

## 配置设置

要启用 HDFS 作为远程存储，您需要在 Fluss 的 `server.yaml` 中将 HDFS 路径定义为远程存储目录：

**conf/server.yaml**

```yaml
# 用作 Fluss 远程存储的目录
remote.data.dir: hdfs://namenode:50010/path/to/remote/storage
```

### 配置 Hadoop 相关参数

有时，您可能需要配置 Fluss 访问 Hadoop 文件系统的方式。Fluss 支持三种加载 Hadoop 配置的方法，按优先级从高到低排列如下：

1. **带 `fluss.hadoop.*` 前缀的 Fluss 配置。** 在 `server.yaml` 中任何以 `fluss.hadoop.` 为前缀的配置项，在去除该前缀后都会直接传递给 Hadoop 配置。
2. **环境变量。** 系统会自动在以下位置查找 Hadoop 配置文件：
   - `$HADOOP_CONF_DIR`（如果已设置）
   - `$HADOOP_HOME/conf`（如果已设置 `HADOOP_HOME`）
   - `$HADOOP_HOME/etc/hadoop`（如果已设置 `HADOOP_HOME`）
3. **Classpath 加载。** 自动加载在 classpath 中找到的配置文件（`core-site.xml`、`hdfs-site.xml`）。

#### 配置示例

以下是在 `server.yaml` 中设置 Hadoop 配置的示例：

**conf/server.yaml**

```yaml
# 以下所有 Hadoop 相关配置仅用于演示如何在 `server.yaml` 中
# 配置 Hadoop 相关参数，您不一定需要全部配置

# 使用 fluss.hadoop.* 前缀的基础 HA Hadoop 配置
fluss.hadoop.fs.defaultFS: hdfs://mycluster
fluss.hadoop.dfs.nameservices: mycluster
fluss.hadoop.dfs.ha.namenodes.mycluster: nn1,nn2
fluss.hadoop.dfs.namenode.rpc-address.mycluster.nn1: namenode1:9000
fluss.hadoop.dfs.namenode.rpc-address.mycluster.nn2: namenode2:9000
fluss.hadoop.dfs.namenode.http-address.mycluster.nn1: namenode1:9870
fluss.hadoop.dfs.namenode.http-address.mycluster.nn2: namenode2:9870
fluss.hadoop.dfs.ha.automatic-failover.enabled: true
fluss.hadoop.dfs.client.failover.proxy.provider.mycluster: org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider

# 可选：可能需要 Kerberos 认证
fluss.hadoop.hadoop.security.authentication: kerberos
fluss.hadoop.hadoop.security.authorization: true
fluss.hadoop.dfs.namenode.kerberos.principal: hdfs/_HOST@REALM.COM
fluss.hadoop.dfs.datanode.kerberos.principal: hdfs/_HOST@REALM.COM
fluss.hadoop.dfs.web.authentication.kerberos.principal: HTTP/_HOST@REALM.COM
# 客户端 principal 与 keytab（请按需调整路径）
fluss.hadoop.hadoop.security.kerberos.ticket.cache.path: /tmp/krb5cc_1000
```

#### 使用本机 Hadoop 环境配置

Fluss 内置打包了 3.4.3 版本的 Hadoop 库，以便在未安装 Hadoop 的机器上部署 Fluss。在大多数场景下，这些内置库都能正常工作。但在以下情况下，您应配置机器原生的 Hadoop 环境：

1. 您的 HDFS 启用了 Kerberos 安全认证
2. 您需要避免 Fluss 内置的 Hadoop 库与您的 HDFS 集群之间发生版本冲突

Fluss 会通过 `HADOOP_CLASSPATH` 环境变量自动加载机器上的 HDFS 依赖。请确保已设置 `HADOOP_CLASSPATH` 环境变量（可通过运行 `echo $HADOOP_CLASSPATH` 检查）。如果未设置，可使用以下命令进行设置：

```bash
export HADOOP_CLASSPATH=`hadoop classpath`
```
