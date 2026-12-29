<!-- Source: https://fluss.apache.org/docs/engine-spark/writes/ -->

# Spark 数据写入

你可以使用 `INSERT INTO` 语句直接向 Fluss 表插入数据。Fluss 主键表支持 Upsert 语义（插入已存在主键的行会更新现有记录），而 Fluss 日志表仅接受追加（Append-only）写入。

## INSERT INTO

`INSERT INTO` 语句用于以批处理模式向 Fluss 表写入数据。它同时兼容主键表（用于 Upsert 数据）和日志表（用于追加数据）。

### 向日志表追加数据

#### 创建日志表

**Spark SQL**

```sql
CREATE TABLE log_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
);
```

#### 向日志表插入数据

**Spark SQL**

```sql
INSERT INTO log_table VALUES
  (600, 21, 601, 'addr1'),
  (700, 22, 602, 'addr2'),
  (800, 23, 603, 'addr3'),
  (900, 24, 604, 'addr4'),
  (1000, 25, 605, 'addr5');
```

### 向主键表执行 Upsert 写入

#### 创建主键表

**Spark SQL**

```sql
CREATE TABLE pk_table (
  order_id BIGINT,
  item_id BIGINT,
  amount INT,
  address STRING
) TBLPROPERTIES (
  'primary.key' = 'order_id',
  'bucket.num' = '1'
);
```

#### 插入数据

**Spark SQL**

```sql
INSERT INTO pk_table VALUES
  (600, 21, 601, 'addr1'),
  (700, 22, 602, 'addr2'),
  (800, 23, 603, 'addr3');
```

#### Upsert 更新数据

当插入具有相同主键的数据时，现有记录将被更新：

**Spark SQL**

```sql
-- 这将更新 order_id 为 700 和 800 的记录
INSERT INTO pk_table VALUES
  (700, 220, 602, 'addr2'),
  (800, 230, 603, 'addr3');
```

### 所有数据类型

Fluss Spark 连接器支持所有 Fluss 数据类型，包括嵌套类型。以下是写入各种数据类型的示例：

> [!NOTE]
>
> `MAP` 类型目前**暂不支持**写入操作。完整的 MAP 类型写入支持即将推出。

**Spark SQL**

```sql
CREATE TABLE all_types_table (
  bool_col BOOLEAN,
  tinyint_col BYTE,
  smallint_col SHORT,
  int_col INT,
  bigint_col BIGINT,
  float_col FLOAT,
  double_col DOUBLE,
  decimal_col DECIMAL(10, 2),
  decimal_large_col DECIMAL(38, 2),
  string_col STRING,
  ts_col TIMESTAMP,
  array_col ARRAY<FLOAT>,
  struct_col STRUCT<id: BIGINT, name: STRING>
);
```

**Spark SQL**

```sql
INSERT INTO all_types_table VALUES (
  true, 1, 10, 100, 1000, 12.3, 45.6,
  1234567.89, 12345678900987654321.12,
  'test',
  TIMESTAMP '2025-12-31 10:00:00',
  array(11.11, 22.22), struct(123, 'apache fluss')
);
```

## 另请参阅

- [Structured Streaming 流式写入](https://fluss.apache.org/docs/engine-spark/structured-streaming/#streaming-write)：了解如何向 Fluss 表进行持续的流式写入。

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
