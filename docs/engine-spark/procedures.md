<!-- Source: https://fluss.apache.org/docs/engine-spark/procedures/ -->

# Spark 存储过程

Fluss 提供了存储过程（Stored Procedures），用于通过 Spark SQL 执行行政和管理操作。所有存储过程都位于 `sys` 命名空间下，可以使用 `CALL` 语句进行调用。

## 配置

要在 Spark 中启用 Fluss 存储过程，需要配置 Spark 会话扩展：

```scala
spark.conf.set("spark.sql.extensions", "org.apache.fluss.spark.FlussSparkSessionExtensions")
```

或者在 `spark-defaults.conf` 中配置：

```properties
spark.sql.extensions=org.apache.fluss.spark.FlussSparkSessionExtensions
```

## 语法

调用存储过程的通用语法为：

```sql
CALL [catalog_name.]sys.procedure_name(
  parameter_name => 'value',
  another_parameter => 'value'
)
```

### 参数传递

存储过程支持两种参数传递方式：

1. **命名参数**（推荐）：

```sql
CALL catalog.sys.procedure_name(parameter => 'value')
```

2. **位置参数**：

```sql
CALL catalog.sys.procedure_name('value')
```

注意：在同一次存储过程调用中不能混用命名参数和位置参数。

## 集群配置存储过程

Fluss 提供了用于动态管理集群配置的存储过程，无需重启服务端。

### get_cluster_configs

获取集群配置值。

**语法：**

```sql
CALL [catalog_name.]sys.get_cluster_configs()
CALL [catalog_name.]sys.get_cluster_configs(config_keys => ARRAY('key1', 'key2'))
```

**参数：**

- `config_keys`（可选）：要获取的配置键数组。如果省略，则返回所有集群配置。

**返回值：** 一张包含以下列的表：

- `config_key`：配置键名称
- `config_value`：当前配置值
- `config_source`：配置来源（例如 `DEFAULT`、`DYNAMIC`、`STATIC`）

**示例：**

**Spark SQL**

```sql
-- 使用 Fluss Catalog（如果 Catalog 名称不同，请替换 'fluss_catalog'）
USE fluss_catalog;

-- 获取所有集群配置
CALL sys.get_cluster_configs();

-- 获取指定配置
CALL sys.get_cluster_configs(config_keys => ARRAY('kv.rocksdb.shared-rate-limiter.bytes-per-sec', 'datalake.format'));
```

## 错误处理

在以下情况下，存储过程会抛出异常：

- **缺少必需参数**：未提供必需参数
- **无效的存储过程名称**：指定的存储过程不存在
- **类型不匹配**：参数值无法转换为预期类型
- **权限不足**：用户没有执行该操作的权限

## 实现说明

- 存储过程同步执行并立即返回结果
- `sys` 命名空间保留给系统存储过程使用
- 可以通过实现 `Procedure` 接口来添加自定义存储过程

## 另请参阅

- [Flink 存储过程](https://fluss.apache.org/docs/engine-flink/procedures/)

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
