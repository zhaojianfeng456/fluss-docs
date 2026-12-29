<!-- Source: https://fluss.apache.org/docs/engine-spark/ddl/ -->

# Spark DDL

## 创建 Catalog

Fluss 支持在 Spark 中通过 Fluss Catalog 创建和管理表。Catalog 通过 Spark 的 Catalog 插件机制进行配置。

**spark-defaults.conf**

```properties
spark.sql.catalog.fluss_catalog=org.apache.fluss.spark.SparkCatalog
spark.sql.catalog.fluss_catalog.bootstrap.servers=fluss-server-1:9123
```

**Spark SQL**

```sql
USE fluss_catalog;
```

使用 Fluss Catalog 时可设置以下属性：

| 选项 | 是否必需 | 默认值 | 说明 |
| --- | --- | --- | --- |
| bootstrap.servers | 必需 | (无) | 以逗号分隔的 Fluss 服务端地址列表。 |

以下语句假设已使用 `USE fluss_catalog` 语句将当前 Catalog 切换为 Fluss Catalog。

## 创建数据库

默认情况下，FlussCatalog 会使用 `fluss` 数据库。你可以使用以下示例创建一个独立的数据库：

**Spark SQL**

```sql
CREATE DATABASE my_db COMMENT 'created by spark';
```

**Spark SQL**

```sql
USE my_db;
```

## 删除数据库

删除数据库时，该数据库中的所有表也会一并被删除：

**Spark SQL**

```sql
-- 先切换到其他数据库
USE fluss;
```

**Spark SQL**

```sql
-- 删除数据库
DROP DATABASE my_db;
```

## 创建表

### 日志表

以下 SQL 语句通过不指定 `primary.key` 属性来创建一张日志表。

**Spark SQL**

```sql
CREATE TABLE my_log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
);
```

### 主键表

以下 SQL 语句通过在 `TBLPROPERTIES` 中指定 `primary.key` 来创建一张主键表。

**Spark SQL**

```sql
CREATE TABLE my_pk_table (
  shop_id BIGINT,
  user_id BIGINT,
  num_orders INT,
  total_amount INT
) TBLPROPERTIES (
  'primary.key' = 'shop_id,user_id',
  'bucket.num' = '4'
);
```

### 分区表

以下 SQL 语句在 Fluss 中创建一张分区日志表。

**Spark SQL**

```sql
CREATE TABLE my_part_log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING,
  dt STRING
) PARTITIONED BY (dt);
```

以下 SQL 语句在 Fluss 中创建一张分区主键表。

**Spark SQL**

```sql
CREATE TABLE my_part_pk_table (
  id INT,
  name STRING,
  pt STRING
) PARTITIONED BY (pt) TBLPROPERTIES (
  'primary.key' = 'id,pt'
);
```

> [!NOTE]
>
> 1. 目前，Fluss 仅支持 `STRING` 类型的分区字段。
> 2. 对于分区主键表，分区字段必须是主键的子集。

#### 多字段分区表

Fluss 也支持多字段分区。以下 SQL 语句创建一张多字段分区表：

**Spark SQL**

```sql
CREATE TABLE my_multi_part_table (
  id INT,
  name STRING,
  pt1 STRING,
  pt2 INT
) PARTITIONED BY (pt1, pt2);
```

### 表属性

创建表时可以指定以下表属性：

| 属性 | 是否必需 | 说明 |
| --- | --- | --- |
| primary.key | 可选 | Fluss 表的主键。多列之间使用逗号分隔（例如 `'col1,col2'`）。 |
| bucket.key | 可选 | Fluss 表的分布键（分桶键）。数据将根据分桶键的哈希值分布到各个桶中。必须是主键（不含分区键）的子集。若未指定，主键表默认使用主键（不含分区键），日志表默认采用随机分布。 |
| bucket.num | 可选 | Fluss 表的分桶数量。 |

你还可以通过 `TBLPROPERTIES` 传递其他自定义属性和 Fluss 存储选项：

**Spark SQL**

```sql
CREATE TABLE my_table (
  id INT,
  name STRING
) TBLPROPERTIES (
  'primary.key' = 'id',
  'bucket.num' = '4',
  'key1' = 'value1'
);
```

## 查看表结构

查看表的 Schema：

**Spark SQL**

```sql
DESC my_table;
```

## 列出表

列出当前数据库中的所有表：

**Spark SQL**

```sql
SHOW TABLES;
```

你也可以指定数据库并使用匹配模式：

**Spark SQL**

```sql
-- 列出指定数据库中的表
SHOW TABLES IN fluss;

-- 列出匹配指定模式的表
SHOW TABLES FROM fluss LIKE 'test_*';
```

## 删除表

要删除表，请执行：

**Spark SQL**

```sql
DROP TABLE my_table;
```

此操作会彻底删除该表在 Fluss 集群中的所有数据。

## 修改表

### SET 属性

`SET TBLPROPERTIES` 语句允许用户添加或修改表属性：

**Spark SQL**

```sql
ALTER TABLE my_table SET TBLPROPERTIES ('key1' = 'value1', 'key2' = 'value2');
```

### UNSET 属性

`UNSET TBLPROPERTIES` 语句允许用户移除表属性：

**Spark SQL**

```sql
ALTER TABLE my_table UNSET TBLPROPERTIES ('key1', 'key2');
```

> [!NOTE]
>
> 大多数以 `table.` 为前缀的表属性不允许修改。

## 列出分区

要列出分区表的所有分区，请执行：

**Spark SQL**

```sql
SHOW PARTITIONS my_part_table;
```

对于多字段分区表，可以使用带有部分分区过滤条件的 `SHOW PARTITIONS` 命令列出匹配的分区：

**Spark SQL**

```sql
-- 使用部分分区过滤条件列出分区
SHOW PARTITIONS my_multi_part_table PARTITION (pt1 = 'a');
```

## 添加分区

Fluss 支持向已有的分区表手动添加分区：

**Spark SQL**

```sql
-- 添加分区
ALTER TABLE my_multi_part_table ADD PARTITION (pt1 = 'b', pt2 = 1);

-- 如果分区不存在则添加
ALTER TABLE my_multi_part_table ADD IF NOT EXISTS PARTITION (pt1 = 'b', pt2 = 1);
```

## 删除分区

从分区表中删除分区：

**Spark SQL**

```sql
-- 删除分区
ALTER TABLE my_multi_part_table DROP PARTITION (pt1 = 'a', pt2 = 2);

-- 如果分区存在则删除
ALTER TABLE my_multi_part_table DROP IF EXISTS PARTITION (pt1 = 'a', pt2 = 2);
```

> [!NOTE]
>
> Spark 不支持按部分分区条件删除分区。删除分区时必须指定所有分区字段。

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
