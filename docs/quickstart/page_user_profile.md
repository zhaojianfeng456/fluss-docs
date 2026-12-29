<!-- Source: https://fluss.apache.org/docs/quickstart/page_user_profile/ -->

# 实时页面用户画像

本教程演示如何利用 Apache Fluss 的三大核心特性——**自增列（Auto-Increment Column）**、**聚合合并引擎（Aggregation Merge Engine）**以及内置的 **RoaringBitmap SQL 函数**——构建一套实时页面浏览（PV/UV）分析系统。你将学习如何将高基数的邮箱标识映射为紧凑的整型 UID，并直接在存储层累加各维度的页面浏览量（PV）计数与独立访客（UV）位图，从而让 Flink 作业完全保持无状态运行。

## 系统工作原理

![页面用户画像架构图](https://fluss.apache.org/assets/images/page_user_profile_light-4ab32f038a214351410ec1e4d75e433c.png)![页面用户画像架构图](https://fluss.apache.org/assets/images/page_user_profile_dark-07fd31dc08d9c3596b51ede410bbee59.png)

### 核心概念

- **身份映射（Identity Mapping）**：借助 Fluss 的自增列能力，传入的邮箱字符串会自动映射为紧凑的 `INT` 类型 UID，无需手动维护 ID 分配。
- **存储层聚合（Storage-Level Aggregation）**：借助聚合合并引擎（Aggregation Merge Engine），PV 计数求和与 UV 位图按位或（OR）合并操作均直接在 Fluss TabletServer 内部完成，Flink 端不保存任何聚合状态。
- **可组合位图（Composable Bitmaps）**：按维度存储小时级 RoaringBitmap，使 OLAP 查询层能够在任意维度和时间范围内自由上卷组合，同时确保不会重复计算用户。
- **内置位图函数（Built-in Bitmap Functions）**：`rb_build`、`rb_or_agg` 与 `rb_cardinality` 已原生注册在 FlussCatalog 中，无需引入外部 JAR 包或执行 `CREATE TEMPORARY FUNCTION`。

### 数据流转

1. **数据摄入**：原始页面浏览事件携带邮箱地址、渠道、城市和时间戳到达系统。
2. **ID 映射**：通过 Flink Lookup Join 查询 `user_dict` 将邮箱解析为 UID。若为新邮箱，`insert-if-not-exists` Hint 会指示 Fluss 自动生成一个新的 UID。
3. **存储层聚合**：对每条事件，`rb_build(ARRAY[d.uid])` 生成仅包含单个元素的位图并输出 PV 增量 1。聚合合并引擎在存储层按 `(channel, city, ymd, hh)` 桶对位图执行按位或合并并对 PV 求和——完全不需要窗口或 Flink 状态。
4. **多维上卷（Roll-up）**：OLAP 查询使用 `rb_or_agg` 将已存储的小时级位图跨任意维度求并集，无需去重扫描即可得到精确的 UV 计数。

## 前置条件

在开始之前，请确保你的机器上已安装 [Docker](https://docs.docker.com/engine/install/) 以及 [Docker Compose 插件](https://docs.docker.com/compose/install/linux/)。

## 环境准备

1. 创建工作目录并进入该目录。

```shell
mkdir fluss-page-user-profile
cd fluss-page-user-profile
```

2. 创建一个 `docker-compose.yml` 文件，内容如下：

```yaml
services:
  coordinator-server:
    image: apache/fluss:1.0.0
    command: coordinatorServer
    depends_on:
      - zookeeper
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: FLUSS://coordinator-server:9123
        remote.data.dir: /tmp/fluss/remote
    volumes:
      - fluss-remote-data:/tmp/fluss/remote
  tablet-server:
    image: apache/fluss:1.0.0
    command: tabletServer
    depends_on:
      - coordinator-server
    environment:
      - |
        FLUSS_PROPERTIES=
        zookeeper.address: zookeeper:2181
        bind.listeners: FLUSS://tablet-server:9123
        data.dir: /tmp/fluss/data
        remote.data.dir: /tmp/fluss/remote
    volumes:
      - fluss-remote-data:/tmp/fluss/remote
  zookeeper:
    restart: always
    image: zookeeper:3.9.2
  jobmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    ports:
      - "8083:8081"
    command: jobmanager
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        rest.address: jobmanager
        rest.port: 8081
    volumes:
      - fluss-remote-data:/tmp/fluss/remote
  taskmanager:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    depends_on:
      - jobmanager
    command: taskmanager
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        taskmanager.numberOfTaskSlots: 2
    volumes:
      - fluss-remote-data:/tmp/fluss/remote
  sql-client:
    image: apache/fluss-quickstart-flink:1.20-1.0.0
    command: ["/opt/flink/bin/sql-client.sh"]
    depends_on:
      - jobmanager
    environment:
      - |
        FLINK_PROPERTIES=
        jobmanager.rpc.address: jobmanager
        rest.address: jobmanager
        rest.port: 8081
    volumes:
      - fluss-remote-data:/tmp/fluss/remote

volumes:
  fluss-remote-data:
```

3. 启动所有服务。

```shell
docker compose up -d
```

4. 统计正在运行的常驻容器数量（排除交互式服务 `sql-client`）。

```shell
docker compose ps --status running --quiet \
  coordinator-server tablet-server zookeeper jobmanager taskmanager | wc -l
```

预期输出为 `5`。如果输出结果小于 `5`，说明有容器启动失败，请运行 `docker compose ps -a` 进行排查。`sql-client` 服务由于未附加交互式终端可能会退出，这属于正常现象，稍后我们会使用 `docker compose run sql-client` 启动一个新的 SQL 客户端容器。

> [!NOTE]
>
> 后续所有涉及 `docker compose` 的命令均应在包含 `docker-compose.yml` 文件的工作目录中执行。

## 进入 SQL Client

使用以下命令进入 Flink SQL Client：

```shell
docker compose run sql-client
```

### 创建 Fluss Catalog

在 SQL Client 中逐条执行以下语句。

> [!TIP]
>
> 请逐条执行 SQL 语句以避免出错。

```sql
CREATE CATALOG fluss_catalog WITH (
    'type' = 'fluss',
    'bootstrap.servers' = 'coordinator-server:9123'
);
```

```sql
USE CATALOG fluss_catalog;
```

> [!NOTE]
>
> 切换到 Fluss Catalog 后，所有 RoaringBitmap SQL 函数（`rb_build`、`rb_or_agg`、`rb_cardinality` 等）会立即生效，无需执行 `CREATE TEMPORARY FUNCTION` 语句。

### 创建用户字典表

创建 `user_dict` 表用于将邮箱地址映射为整型 UID。`auto-increment.fields` 属性指示 Fluss 为每个新出现的邮箱自动分配唯一的 `INT` 类型 UID。

```sql
CREATE TABLE user_dict (
    email STRING,
    uid   INT,
    PRIMARY KEY (email) NOT ENFORCED
) WITH (
    'auto-increment.fields' = 'uid'
);
```

### 创建页面用户画像表

使用**聚合合并引擎（Aggregation Merge Engine）**创建 `page_user_profile` 表。主键代表业务维度和时间桶——`(channel, city, ymd, hh)`。`uid` 仅作为访客标识保存在位图中，而非表主键。每一行直接在存储层累加 UV 位图与 PV 计数器。

```sql
CREATE TABLE page_user_profile (
    channel   STRING,
    city      STRING,
    ymd       STRING,
    hh        STRING,
    uv_bitmap BYTES,
    pv        BIGINT,
    PRIMARY KEY (channel, city, ymd, hh) NOT ENFORCED
) WITH (
    'table.merge-engine'   = 'aggregation',
    'fields.uv_bitmap.agg' = 'rbm32',
    'fields.pv.agg'        = 'sum'
);
```

> [!NOTE]
>
> `uv_bitmap` 存储每个 `(channel, city, ymd, hh)` 桶内所有访客 UID 的 [RoaringBitmap](https://roaringbitmap.org/)。Fluss 会将每条新写入的单元素位图按位或合并到已存储的位图中，确保同一桶内多次出现的用户只被计算一次。

### 摄入并处理数据

使用 Faker 连接器创建一张临时源表以模拟页面浏览事件。该源表以每秒 10 条事件的速率，在 3 个渠道、3 个城市以及最近 36 小时范围内，从有限的用户邮箱池中生成模拟数据。

```sql
CREATE TEMPORARY TABLE page_views (
    email      STRING,
    channel    STRING,
    city       STRING,
    event_time TIMESTAMP(3),
    ymd AS DATE_FORMAT(event_time, 'yyyyMMdd'),
    hh  AS DATE_FORMAT(event_time, 'HH'),
    proctime AS PROCTIME()
) WITH (
    'connector'                    = 'faker',
    'rows-per-second'              = '10',
    'fields.email.expression'      =
        'user#{number.numberBetween ''1'',''500''}@example.com',
    'fields.channel.expression'    =
        '#{Options.option ''app'',''web'',''mini_program''}',
    'fields.city.expression'       =
        '#{Options.option ''Amsterdam'',''Berlin'',''New York''}',
    'fields.event_time.expression' =
        '#{date.past ''36'',''HOURS''}'
);
```

现在启动数据处理管道。针对每条页面浏览事件，`rb_build(ARRAY[d.uid])` 构建一个仅包含该访客 UID 的单元素位图。Fluss 将其按位或合并到对应 `(channel, city, ymd, hh)` 桶的位图中，同时累加 PV 计数——所有操作均在存储层完成，Flink 端无状态。

```sql
INSERT INTO page_user_profile
SELECT
    e.channel,
    e.city,
    e.ymd,
    e.hh,
    rb_build(ARRAY[d.uid]) AS uv_bitmap,
    CAST(1 AS BIGINT)      AS pv
FROM page_views AS e
JOIN user_dict
/*+ OPTIONS('lookup.insert-if-not-exists' = 'true') */
FOR SYSTEM_TIME AS OF e.proctime AS d
ON e.email = d.email;
```

### 验证结果

提交作业后，由于 Flink DML 默认异步执行，命令提示符会立即返回。切换至批处理模式以执行上卷查询——`rb_or_agg` 作用于 Fluss 中预聚合的位图，不支持流式撤回（retraction）。

```sql
SET 'execution.runtime-mode' = 'batch';
```

```sql
SET 'sql-client.execution.result-mode' = 'tableau';
```

**按渠道上卷统计 UV 和 PV**（跨所有城市、日期和小时）：

```sql
SELECT
    channel,
    rb_cardinality(rb_or_agg(uv_bitmap)) AS uv,
    SUM(pv)                               AS pv
FROM page_user_profile
GROUP BY channel;
```

**输出：**

```text
+--------------+-----+------+
|      channel |  uv |   pv |
+--------------+-----+------+
|          app | 357 |  712 |
| mini_program | 352 |  698 |
|          web | 351 |  704 |
+--------------+-----+------+
3 rows in set
```

可以看到，**UV 始终小于 PV**——用户在不同时间桶中重复访问，而 Fluss 通过位图求并集准确完成了去重。

**按城市上卷统计 UV 和 PV**：

```sql
SELECT
    city,
    rb_cardinality(rb_or_agg(uv_bitmap)) AS uv,
    SUM(pv)                               AS pv
FROM page_user_profile
GROUP BY city;
```

**输出：**

```text
+-----------+-----+------+
|      city |  uv |   pv |
+-----------+-----+------+
| Amsterdam | 460 |  913 |
|    Berlin | 417 |  819 |
|  New York | 403 |  782 |
+-----------+-----+------+
3 rows in set
```

**按渠道进行按天上卷统计**：

```sql
SELECT
    channel,
    ymd,
    rb_cardinality(rb_or_agg(uv_bitmap)) AS uv,
    SUM(pv)                               AS pv
FROM page_user_profile
GROUP BY channel, ymd;
```

**输出：**

```text
+--------------+----------+-----+-----+
|      channel |      ymd |  uv |  pv |
+--------------+----------+-----+-----+
|          app | 20260821 |  59 |  78 |
|          app | 20260822 | 348 | 580 |
|          app | 20260823 | 115 | 152 |
| mini_program | 20260821 |  45 |  63 |
| mini_program | 20260822 | 321 | 547 |
| mini_program | 20260823 | 138 | 179 |
|          web | 20260821 |  48 |  65 |
|          web | 20260822 | 337 | 561 |
|          web | 20260823 | 109 | 148 |
+--------------+----------+-----+-----+
9 rows in set
```

这里的关键在于：如果某位用户在多天内都访问了 `app` 渠道，在按天上卷统计中每天计为 1 次，而在按渠道汇总统计中整体仍只计为 1 次。位图可在任意维度组合下正确合成而不会重复计数。

查看邮箱到 UID 的字典映射关系：

```sql
SELECT * FROM user_dict LIMIT 10;
```

**输出：**

```text
+---------------------+------+
|               email |  uid |
+---------------------+------+
|  user77@example.com | 1740 |
|   user1@example.com |  927 |
|   user9@example.com |  912 |
|   user3@example.com | 1525 |
| user201@example.com |   89 |
|  user15@example.com | 1371 |
| user302@example.com | 1657 |
|  user12@example.com |  234 |
|  user45@example.com |  891 |
|  user78@example.com | 1102 |
+---------------------+------+
10 rows in set
```

每个邮箱都已由 Fluss 自动分配了唯一且紧凑的 `INT` 类型 UID。

## 清理环境

输入 `exit;` 退出 SQL Client，然后停止并清理所有服务：

```shell
docker compose down -v
```

## 架构优势

- **无状态 Flink 作业**：Fluss 在存储层完成所有位图并集与 PV 求和计算。Flink 作业仅负责身份映射与事件转发——无需 `GROUP BY`、无需窗口聚合、无需维护 Flink 状态。
- **可组合位图**：按维度存储小时级 RoaringBitmap，支持跨渠道、城市、日期或任意组合的自由上卷查询，同时避免重复计数。
- **紧凑存储**：使用自增 `INT` UID 替代原始邮箱字符串，即使面对海量用户规模也能保持极小的位图体积。
- **精确去重计数**：RoaringBitmap 提供精确的去重统计结果，无需像 HyperLogLog 那样采用近似估算。
- **精确一次（Exactly-Once）语义保障**：Fluss Flink 连接器内置的 Undo Recovery 机制可确保故障恢复重放数据时不会导致重复计数。

## 下一步

如需查阅 FlussCatalog 中所有可用 RoaringBitmap SQL 函数（`rb_or_agg`、`rb_and`、`rb_contains`、`rb_to_array` 等）的完整参考，请参阅 [SQL 函数](https://fluss.apache.org/docs/engine-flink/sql-functions/) 文档。
