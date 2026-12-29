<!-- Source: https://fluss.apache.org/docs/engine-flink/lookups/ -->

# Flink 维表关联（Lookup Joins）

Flink 维表关联（Lookup Join）非常重要，因为它能够利用参考数据对流式数据进行高效、实时的维表补全，这是许多实时分析与处理场景中的常见需求。

## 维表查找（Lookup）

### 使用说明

- 使用主键表作为维表，且关联条件必须包含维表的所有主键。
- 为了获得更高的吞吐量，Fluss Lookup Join 默认采用异步模式。你可以通过设置 SQL Hint `'lookup.async' = 'false'` 将 Lookup Join 的模式更改为同步模式。

### 示例

1. 创建两张表。

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

**Flink SQL**

```sql
CREATE DATABASE my_db;
```

**Flink SQL**

```sql
USE my_db;
```

**Flink SQL**

```sql
CREATE TABLE `fluss_catalog`.`my_db`.`orders` (
  `o_orderkey` INT NOT NULL,
  `o_custkey` INT NOT NULL,
  `o_orderstatus` CHAR(1) NOT NULL,
  `o_totalprice` DECIMAL(15, 2) NOT NULL,
  `o_orderdate` DATE NOT NULL,
  `o_orderpriority` CHAR(15) NOT NULL,
  `o_clerk` CHAR(15) NOT NULL,
  `o_shippriority` INT NOT NULL,
  `o_comment` STRING NOT NULL,
  `o_dt` STRING NOT NULL,
  PRIMARY KEY (o_orderkey) NOT ENFORCED
);
```

**Flink SQL**

```sql
CREATE TABLE `fluss_catalog`.`my_db`.`customer` (
  `c_custkey` INT NOT NULL,
  `c_name` STRING NOT NULL,
  `c_address` STRING NOT NULL,
  `c_nationkey` INT NOT NULL,
  `c_phone` CHAR(15) NOT NULL,
  `c_acctbal` DECIMAL(15, 2) NOT NULL,
  `c_mktsegment` CHAR(10) NOT NULL,
  `c_comment` STRING NOT NULL,
  PRIMARY KEY (c_custkey) NOT ENFORCED
);
```

2. 执行 Lookup Join。

**Flink SQL**

```sql
CREATE TEMPORARY TABLE lookup_join_sink
(
   order_key INT NOT NULL,
   order_totalprice DECIMAL(15, 2) NOT NULL,
   customer_name STRING NOT NULL,
   customer_address STRING NOT NULL
) WITH ('connector' = 'blackhole');
```

**Flink SQL**

```sql
-- 异步模式下的 Lookup Join。
INSERT INTO lookup_join_sink
SELECT `o`.`o_orderkey`, `o`.`o_totalprice`, `c`.`c_name`, `c`.`c_address`
FROM 
(SELECT `orders`.*, proctime() AS ptime FROM `orders`) AS `o`
LEFT JOIN `customer`
FOR SYSTEM_TIME AS OF `o`.`ptime` AS `c`
ON `o`.`o_custkey` = `c`.`c_custkey`;
```

**Flink SQL**

```sql
-- 同步模式下的 Lookup Join。
INSERT INTO lookup_join_sink
SELECT `o`.`o_orderkey`, `o`.`o_totalprice`, `c`.`c_name`, `c`.`c_address`
FROM 
(SELECT `orders`.*, proctime() AS ptime FROM `orders`) AS `o`
LEFT JOIN `customer` /*+ OPTIONS('lookup.async' = 'false') */
FOR SYSTEM_TIME AS OF `o`.`ptime` AS `c`
ON `o`.`o_custkey` = `c`.`c_custkey`;
```

### 示例（分区表）

延续前面的示例，如果我们的维表是一张 Fluss 分区主键表，如下所示：

**Flink SQL**

```sql
CREATE TABLE `fluss_catalog`.`my_db`.`customer_partitioned` (
  `c_custkey` INT NOT NULL,
  `c_name` STRING NOT NULL,
  `c_address` STRING NOT NULL,
  `c_nationkey` INT NOT NULL,
  `c_phone` CHAR(15) NOT NULL,
  `c_acctbal` DECIMAL(15, 2) NOT NULL,
  `c_mktsegment` CHAR(10) NOT NULL,
  `c_comment` STRING NOT NULL,
  `dt` STRING NOT NULL,
  PRIMARY KEY (`c_custkey`, `dt`) NOT ENFORCED
) 
PARTITIONED BY (`dt`)
WITH (
    'table.auto-partition.enabled' = 'true',
    'table.auto-partition.time-unit' = 'year'
);
```

要对 Fluss 分区主键表执行 Lookup Join，需要在关联条件中指定主键（包含分区键）。

**Flink SQL**

```sql
INSERT INTO lookup_join_sink
SELECT `o`.`o_orderkey`, `o`.`o_totalprice`, `c`.`c_name`, `c`.`c_address`
FROM 
(SELECT `orders`.*, proctime() AS ptime FROM `orders`) AS `o`
LEFT JOIN `customer_partitioned`
FOR SYSTEM_TIME AS OF `o`.`ptime` AS `c`
ON `o`.`o_custkey` = `c`.`c_custkey` AND  `o`.`o_dt` = `c`.`dt`;
```

关于 Fluss 分区表的更多详情，请参阅 [分区表](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)。

## 前缀查找（Prefix Lookup）

### 使用说明

- 使用主键表作为维表，且关联条件必须是维表主键的一个前缀子集。
- 创建 Fluss 维表时，需要将分桶键（bucket key）设置为关联键（join key）。
- 为了获得更高的吞吐量，Fluss 前缀 Lookup Join 默认采用异步模式。你可以通过设置 SQL Hint `'lookup.async' = 'false'` 将前缀 Lookup Join 的模式更改为同步模式。

### 示例

1. 创建两张表。

**Flink SQL**

```sql
USE CATALOG fluss_catalog;
```

**Flink SQL**

```sql
CREATE DATABASE my_db;
```

**Flink SQL**

```sql
USE my_db;
```

**Flink SQL**

```sql
CREATE TABLE `fluss_catalog`.`my_db`.`orders_with_dt` (
  `o_orderkey` INT NOT NULL,
  `o_custkey` INT NOT NULL,
  `o_orderstatus` CHAR(1) NOT NULL,
  `o_totalprice` DECIMAL(15, 2) NOT NULL,
  `o_orderdate` DATE NOT NULL,
  `o_orderpriority` CHAR(15) NOT NULL,
  `o_clerk` CHAR(15) NOT NULL,
  `o_shippriority` INT NOT NULL,
  `o_comment` STRING NOT NULL,
  `o_dt` STRING NOT NULL,
  PRIMARY KEY (o_orderkey) NOT ENFORCED
);
```

**Flink SQL**

```sql
-- 主键为 (c_custkey, c_nationkey)
-- 分桶键为 (c_custkey)
CREATE TABLE `fluss_catalog`.`my_db`.`customer_with_bucket_key` (
  `c_custkey` INT NOT NULL,
  `c_name` STRING NOT NULL,
  `c_address` STRING NOT NULL,
  `c_nationkey` INT NOT NULL,
  `c_phone` CHAR(15) NOT NULL,
  `c_acctbal` DECIMAL(15, 2) NOT NULL,
  `c_mktsegment` CHAR(10) NOT NULL,
  `c_comment` STRING NOT NULL,
  PRIMARY KEY (`c_custkey`, `c_nationkey`) NOT ENFORCED
) WITH (
  'bucket.key' = 'c_custkey' 
);
```

2. 执行前缀查找。

**Flink SQL**

```sql
CREATE TEMPORARY TABLE prefix_lookup_join_sink
(
   order_key INT NOT NULL,
   order_totalprice DECIMAL(15, 2) NOT NULL,
   customer_name STRING NOT NULL,
   customer_address STRING NOT NULL
) WITH ('connector' = 'blackhole');
```

**Flink SQL**

```sql
-- 异步模式下的前缀 Lookup Join。
INSERT INTO prefix_lookup_join_sink
SELECT `o`.`o_orderkey`, `o`.`o_totalprice`, `c`.`c_name`, `c`.`c_address`
FROM 
(SELECT `orders_with_dt`.*, proctime() AS ptime FROM `orders_with_dt`) AS `o`
LEFT JOIN `customer_with_bucket_key`
FOR SYSTEM_TIME AS OF `o`.`ptime` AS `c`
ON `o`.`o_custkey` = `c`.`c_custkey`;

-- 关联键是维表主键的前缀集合。
```

**Flink SQL**

```sql
-- 同步模式下的前缀 Lookup Join。
INSERT INTO prefix_lookup_join_sink
SELECT `o`.`o_orderkey`, `o`.`o_totalprice`, `c`.`c_name`, `c`.`c_address`
FROM 
(SELECT `orders_with_dt`.*, proctime() AS ptime FROM `orders_with_dt`) AS `o`
LEFT JOIN `customer_with_bucket_key` /*+ OPTIONS('lookup.async' = 'false') */
FOR SYSTEM_TIME AS OF `o`.`ptime` AS `c`
ON `o`.`o_custkey` = `c`.`c_custkey`;
```

### 示例（分区表）

延续前面的前缀查找示例，如果我们的维表是一张 Fluss 分区主键表，如下所示：

**Flink SQL**

```sql
-- 主键为 (c_custkey, c_nationkey, dt)
-- 分桶键为 (c_custkey)
CREATE TABLE `fluss_catalog`.`my_db`.`customer_partitioned_with_bucket_key` (
  `c_custkey` INT NOT NULL,
  `c_name` STRING NOT NULL,
  `c_address` STRING NOT NULL,
  `c_nationkey` INT NOT NULL,
  `c_phone` CHAR(15) NOT NULL,
  `c_acctbal` DECIMAL(15, 2) NOT NULL,
  `c_mktsegment` CHAR(10) NOT NULL,
  `c_comment` STRING NOT NULL,
  `dt` STRING NOT NULL,
  PRIMARY KEY (`c_custkey`, `c_nationkey`, `dt`) NOT ENFORCED
) 
PARTITIONED BY (`dt`)
WITH (
    'bucket.key' = 'c_custkey',
    'table.auto-partition.enabled' = 'true',
    'table.auto-partition.time-unit' = 'year'
);
```

要对 Fluss 分区主键表执行前缀查找，前缀查找关联键的模式为 `主键的前缀子集（不含分区键）` + `分区键`。

**Flink SQL**

```sql
INSERT INTO prefix_lookup_join_sink
SELECT `o`.`o_orderkey`, `o`.`o_totalprice`, `c`.`c_name`, `c`.`c_address`
FROM 
(SELECT `orders_with_dt`.*, proctime() AS ptime FROM `orders_with_dt`) AS `o`
LEFT JOIN `customer_partitioned_with_bucket_key`
FOR SYSTEM_TIME AS OF `o`.`ptime` AS `c`
ON `o`.`o_custkey` = `c`.`c_custkey` AND  `o`.`o_dt` = `c`.`dt`;

-- 关联键是维表主键的前缀集合（不含分区键）+ 分区键。
```

关于 Fluss 分区表的更多详情，请参阅 [分区表](https://fluss.apache.org/docs/table-design/data-distribution/partitioning/)。

## 查找 Shuffle（Lookup Shuffle）

对于 Flink 2.2，可以通过标准的 Flink Lookup Hint 启用自定义查找 Shuffle：

**Flink SQL**

```sql
SELECT /*+ LOOKUP('table' = 'c', 'shuffle' = 'true') */ *
FROM Orders AS o
JOIN Customers FOR SYSTEM_TIME AS OF o.proc_time AS c
ON o.customer_id = c.id;
```

随后，Fluss 会按照与其分桶路由一致的方式对查找探测流（probe stream）进行分区。与独立于 Fluss tablet 分发查找键相比，这可以提高查找缓存（lookup cache）的局部性并减少 RPC 扇出（fan-out）。

- 当分桶数与 lookup subtask 数量能够互相整除时，Fluss 会保持直接的分桶亲和性：每个分桶映射到一个 subtask，或映射到大小相等且互不相交的 subtask 子集。
- 否则，Fluss 会使用加权逻辑槽位（weighted logical slots）。完整的归一化查找键会在其分桶内选择一个槽位，而逻辑槽位会被均匀地分配给各个 subtask。这既保证了路由的确定性，又限制了分桶扇出，同时均衡了各个 subtask 的预期负载。
- 分区表与非分区表采用相同的策略。分区键包含在归一化查找键中，因此相同的查找键会被一致地路由。当分桶数少于 subtask 数量或使用加权逻辑槽位时，一个 `(partition, bucket)` tablet 可能会被多个 subtask 访问。

分桶自定义 Shuffle 适用于带有分桶键的哈希分布表。没有分桶键的表将使用 Flink 默认的查找分发策略。Fluss Catalog 表会自动暴露解析后的 `bucket.num`，即使在表 DDL 中省略了 `bucket.num` 也是如此。

## 不存在时插入（Insert If Not Exists）

### 概述

在执行 Lookup Join 时，如果查找键在维表中没有匹配到任何现有行，默认行为是跳过关联（对于 `LEFT JOIN`，维表侧返回 `NULL`）。通过启用 `lookup.insert-if-not-exists` 选项，当未找到匹配项时，Fluss 会自动插入一条包含查找键值的新行，并将该新插入的行作为关联结果返回。

此特性与 [自增列（Auto-Increment Columns）](https://fluss.apache.org/docs/table-design/table-types/pk-table/#auto-increment-column) 结合使用时尤其有用，可以在流处理过程中动态构建字典表。一个典型用例是将高基数的字符串标识符（如用户 ID、设备 ID）映射为紧凑的整数 ID，以便进行高效的下游聚合，例如 [基于 RoaringBitmap 的去重计数](https://fluss.apache.org/docs/table-design/merge-engines/aggregation/)。

### 使用说明

- 仅支持主键查找。不支持结合 `insert-if-not-exists` 使用前缀查找。
- 除主键列和自增列外，维表不得包含其他非空（non-nullable）列。这是因为 Fluss 在自动插入时无法为这些列填充值。
- 通过 SQL Hint 启用：`/*+ OPTIONS('lookup.insert-if-not-exists' = 'true') */`。

### 示例

以下示例演示了如何在 Lookup Join 期间自动构建 UID 字典表。

1. 创建一张包含自增列的字典表。

**Flink SQL**

```sql
CREATE TABLE uid_mapping (
  uid VARCHAR NOT NULL,
  uid_int32 INT,
  PRIMARY KEY (uid) NOT ENFORCED
) WITH (
  'auto-increment.fields' = 'uid_int32',
  'bucket.num' = '1'
);
```

2. 启用 `insert-if-not-exists` 执行 Lookup Join。当首次遇到某个 `uid` 时，Fluss 会自动将其插入 `uid_mapping` 并分配一个自增的 `uid_int32` 值。

**Flink SQL**

```sql
-- 流表 ods_events 中的 UID 会自动注册到字典表 uid_mapping 中，
-- 并且每次查找都会返回对应的整数 ID uid_int32
SELECT
  ods.country,
  ods.prov,
  ods.city,
  ods.ymd,
  ods.uid,
  dim.uid_int32
FROM ods_events AS ods
JOIN uid_mapping /*+ OPTIONS('lookup.insert-if-not-exists' = 'true') */
  FOR SYSTEM_TIME AS OF ods.proctime AS dim
  ON dim.uid = ods.uid;
```

假设 `ods_events` 包含以下数据：

| country | prov | city | ymd | uid |
| --- | --- | --- | --- | --- |
| CN | Beijing | Haidian | 2025-01-01 | user_a |
| CN | Shanghai | Pudong | 2025-01-02 | user_b |
| US | California | LA | 2025-01-03 | user_a |
| JP | Tokyo | Shibuya | 2025-01-04 | user_c |

关联结果将为：

| country | prov | city | ymd | uid | uid_int32 |
| --- | --- | --- | --- | --- | --- |
| CN | Beijing | Haidian | 2025-01-01 | user_a | 1 |
| CN | Shanghai | Pudong | 2025-01-02 | user_b | 2 |
| US | California | LA | 2025-01-03 | user_a | 1 |
| JP | Tokyo | Shibuya | 2025-01-04 | user_c | 3 |

- `user_a` 首次出现时获得 `uid_int32 = 1`；第二次出现时复用相同的值。
- `user_b` 和 `user_c` 各自获得一个新的自增 ID。

作业运行后，`uid_mapping` 字典表包含以下内容：

| uid | uid_int32 |
| --- | --- |
| user_a | 1 |
| user_b | 2 |
| user_c | 3 |

## Lookup 选项

Fluss Lookup Join 支持多种配置选项。有关更多详细信息，请参阅 [Connector Options](https://fluss.apache.org/docs/engine-flink/options/#lookup-options) 页面。

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速开始](https://fluss.apache.org/docs/quickstart/flink/)
- [路线图](https://fluss.apache.org/roadmap/)
- [下载](https://fluss.apache.org/downloads/)
- [博客](https://fluss.apache.org/blog/)

社区

- [用户案例](https://fluss.apache.org/user-stories/)
- [GitHub](https://github.com/apache/fluss)
- [Slack](https://join.slack.com/t/apache-fluss/shared_invite/zt-473vgmvjr-cmIma~_iAA4cN02o5u2pDQ)
- [欢迎](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)

资源

- [演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [发布版本](https://github.com/apache/fluss/releases)

Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称以及羽毛徽标均为 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。提及的所有其他标志可能是其各自所有者的商标或注册商标。
