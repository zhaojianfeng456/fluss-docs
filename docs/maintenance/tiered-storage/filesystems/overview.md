<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/ -->

# 文件系统

Fluss 使用文件系统作为远程存储，用于存放主键表的 Snapshot 以及日志表的分层日志段。Fluss 目前支持多种文件系统，包括 *本地文件系统*、*Hadoop*、*阿里云 OSS*、*腾讯云 COS* 等。

特定文件所使用的文件系统由其 URI Scheme 决定。例如，`file:///home/user/text.txt` 指本地文件系统中的文件，而 `hdfs://namenode:50010/data/user/text.txt` 指特定 HDFS 集群中的文件。

文件系统实例在每个进程中仅实例化一次，随后进行缓存/池化，以避免每次创建流时产生配置开销。

## 本地文件系统

Fluss 内置了对本机文件系统的支持，包括挂载到该本地文件系统中的任何 NFS 或 SAN 驱动器。本地文件使用 `file://` URI Scheme 引用。出于测试目的，您可以在 Fluss 的 `server.yaml` 中使用以下配置将本地文件系统作为远程存储：

```yaml
remote.data.dir: file:///path/to/remote/storage
```

> [!WARNING]
>
> 切勿在生产环境中将本地文件系统用作远程存储，因为它不具备容错能力。请使用[可插拔文件系统](#可插拔文件系统)中列出的分布式文件系统或云对象存储。

## 可插拔文件系统

Fluss 项目支持以下文件系统：

- **[HDFS](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/hdfs/)** 由 `fluss-fs-hadoop` 提供支持，注册在 `hdfs://` URI Scheme 下。HDFS 文件系统已包含在默认的 Fluss 二进制发行版中，因此无需手动安装即可直接使用。
- **[阿里云 OSS](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/oss/)** 由 `fluss-fs-oss` 提供支持，注册在 `oss://` URI Scheme 下。OSS 文件系统已包含在默认的 Fluss 二进制发行版中，因此无需手动安装即可直接使用。
- **[AWS S3](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/s3/)** 由 `fluss-fs-s3` 提供支持，注册在 `s3://` URI Scheme 下。S3 文件系统已包含在默认的 Fluss 二进制发行版中，因此无需手动安装即可直接使用。
- **[Google Cloud Storage](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/gs/)** 由 `fluss-fs-gs` 提供支持，注册在 `gs://` URI Scheme 下。请确保[手动安装 Google Cloud Storage 插件](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/gs/#install-gs-fs-plugin-manually)。
- **[Azure Blob Storage](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/azure/)** 由 `fluss-fs-azure` 提供支持，注册在 `abfs://`、`abfss://`、`wasb://`、`wasbs://` URI Scheme 下。请确保[手动安装 Azure Blob Storage 插件](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/azure/#install-azure-fs-plugin-manually)。
- **[华为云 OBS](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/obs/)** 由 `fluss-fs-obs` 提供支持，注册在 `obs://` URI Scheme 下。请确保[手动安装 OBS 插件](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/obs/#install-obs-plugin-manually)。
- **[腾讯云 COS](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/cos/)** 由 `fluss-fs-cos` 提供支持，注册在 `cosn://` URI Scheme 下。请确保[手动安装 COS 插件](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/cos/#install-cos-plugin-manually)。

这些实现基于 [Hadoop 项目](https://hadoop.apache.org/)，但均为自包含插件，不会带来额外的依赖冲突。
