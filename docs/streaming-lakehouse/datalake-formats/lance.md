<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/lance/ -->

# Lance

## 简介

[Lance](https://lancedb.github.io/lance/) 是一种面向机器学习与 AI 应用优化的现代数据表格式。要将 Fluss 与 Lance 集成，必须启用湖仓存储并将 Lance 配置为湖仓存储。更多详情请参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。

## 依赖

Apache Fluss 已将 Lance 数据湖连接器发布至 Maven Central：

| 组件 | Jar |
| --- | --- |
| Fluss Lance 数据湖连接器 | [fluss-lake-lance-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-lance/1.0.0/fluss-lake-lance-1.0.0.jar) |

Maven 坐标：

```xml
<dependency>
  <groupId>org.apache.fluss</groupId>
  <artifactId>fluss-lake-lance</artifactId>
  <version>1.0.0</version>
</dependency>
```

请使用[验证说明](https://fluss.apache.org/downloads/#verifying-downloads)校验下载的 JAR 包。

## 将 Lance 配置为湖仓存储

### 在集群配置中配置 Lance

要将 Lance 配置为湖仓存储，必须在 `server.yaml` 中添加以下配置：

```yaml
# Lance 配置
datalake.format: lance

# 目前 Lance 存储后端仅支持本地文件系统以及 AWS S3（及兼容 S3 协议）等对象存储
# 如需使用 S3 作为 Lance 存储后端，请指定以下属性
datalake.lance.warehouse: s3://<bucket>
datalake.lance.endpoint: <endpoint>
datalake.lance.allow_http: true
datalake.lance.access_key_id: <access_key_id>
datalake.lance.secret_access_key: <secret_access_key>

# 使用本地文件系统作为 Lance 存储后端时，只需指定以下属性
# datalake.lance.warehouse: /tmp/lance
```

当创建或修改表并设置 `'table.datalake.enabled' = 'true'` 选项时，Fluss 会自动在路径 `<warehouse_path>/<database_name>/<table_name>.lance` 下创建对应的 Lance 表。该 Lance 表的 Schema 与 Fluss 表的 Schema 一致。

**Flink SQL**

```sql
USE CATALOG fluss_catalog;

CREATE TABLE fluss_order_with_lake (
    `order_id` BIGINT,
    `item_id` BIGINT,
    `amount` INT,
    `address` STRING
) WITH (
     'table.datalake.enabled' = 'true',
     'table.datalake.freshness' = '30s'
);
```

### 启动到 Lance 的分层服务

接下来，必须启动数据湖分层服务以将 Fluss 的数据分层写入 Lance。相关操作指南可参阅[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/)。虽然该文档以 Paimon 为例，但其流程同样适用于 Lance。

所需 JAR 包请遵循以下指南：

- 将 Fluss Flink 连接器 JAR 放入 `${FLINK_HOME}/lib`；请选择与你的 Flink 版本匹配的连接器（参阅[依赖](https://fluss.apache.org/docs/engine-flink/getting-started/#dependencies)）。对于 Flink 1.20，请使用 [fluss-flink-1.20-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-flink-1.20/1.0.0/fluss-flink-1.20-1.0.0.jar)。
- 如果你使用 [Amazon S3](http://aws.amazon.com/s3/)、[Aliyun OSS](https://www.aliyun.com/product/oss) 或 [HDFS（Hadoop 分布式文件系统）](https://hadoop.apache.org/docs/stable/) 作为 Fluss 的[远程存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/)，请下载对应的 Fluss 文件系统 JAR（参阅[文件系统](https://fluss.apache.org/docs/maintenance/tiered-storage/filesystems/overview/)）并一并放入 `${FLINK_HOME}/lib`。
- 将 [fluss-lake-lance-1.0.0.jar](https://repo1.maven.org/maven2/org/apache/fluss/fluss-lake-lance/1.0.0/fluss-lake-lance-1.0.0.jar) 放入 `${FLINK_HOME}/lib`。

启动 Flink 分层作业时，请确保传入 Lance 特定的配置参数：

```shell
<FLINK_HOME>/bin/flink run /path/to/fluss-flink-tiering-1.0.0.jar \
    --fluss.bootstrap.servers localhost:9123 \
    --datalake.format lance \
    --datalake.lance.warehouse s3://<bucket> \
    --datalake.lance.endpoint <endpoint> \
    --datalake.lance.allow_http true \
    --datalake.lance.secret_access_key <secret_access_key> \
    --datalake.lance.access_key_id <access_key_id>
```

> **注意**：Fluss v0.8 仅支持将日志表分层写入 Lance。

> **注意**：Lance 连接器依赖 Arrow Java 库，而后者会使用堆外内存（off-heap memory）。为避免 Flink TaskManager 出现 `java.lang.OutOfMemoryError: Direct buffer memory` 错误，请在 `<FLINK_HOME>/conf/config.yaml` 中将 `taskmanager.memory.task.off-heap.size` 调大至至少 `'512m'`（例如 `taskmanager.memory.task.off-heap.size: 512m`）。根据实际工作负载和数据规模，你可能需要将其进一步调高（例如 `'1g'`）。

随后，数据湖分层服务会持续将数据从 Fluss 分层写入 Lance。参数 `table.datalake.freshness` 控制 Fluss 向 Lance 表写入数据的频率，默认数据新鲜度为 3 分钟。

你也可以在创建启用数据湖的 Fluss 表时，通过在 Fluss 表属性子句中使用 `lance.` 前缀来指定 Lance 表属性。

**Flink SQL**

```sql
CREATE TABLE fluss_order_with_lake (
    `order_id` BIGINT,
    `item_id` BIGINT,
    `amount` INT,
    `address` STRING
 ) WITH (
     'table.datalake.enabled' = 'true',
     'table.datalake.freshness' = '30s',
     'lance.max_row_per_file' = '512'
);
```

例如，你可以指定 `max_row_per_file` 属性来控制 Fluss 向 Lance 分层写入数据时的写入行为。

## 使用 Lance 生态工具读取

由于从 Fluss 分层到 Lance 的数据以标准 Lance 表的形式存储，你可以使用任何支持 Lance 的工具进行读取。以下是使用 [pylance](https://pypi.org/project/pylance/) 的示例：

**Lance Python**

```python
import lance
ds = lance.dataset("<warehouse_path>/<database_name>/<table_name>.lance")
```

## 数据类型映射

Lance 内部以 Arrow 格式存储数据。与 Lance 集成时，Fluss 会自动在 Fluss 数据类型与 Lance 数据类型之间进行转换。
下表展示了 [Fluss 数据类型](https://fluss.apache.org/docs/table-design/data-types/)与 Lance 数据类型的映射关系：

| Fluss 数据类型 | Lance 数据类型 |
| --- | --- |
| BOOLEAN | Bool |
| TINYINT | Int8 |
| SMALLINT | Int16 |
| INT | Int32 |
| BIGINT | Int64 |
| FLOAT | Float32 |
| DOUBLE | Float64 |
| DECIMAL | Decimal128 |
| STRING | Utf8 |
| CHAR | Utf8 |
| DATE | Date |
| TIME | Time |
| TIMESTAMP | Timestamp |
| TIMESTAMP WITH LOCAL TIMEZONE | Timestamp |
| BINARY | FixedSizeBinary |
| BYTES | Binary |
| ARRAY<t> | List (or FixedSizeList) |

## 数组（Array）类型支持

Fluss 支持 `ARRAY<t>` 数据类型，这在机器学习与 AI 应用中尤为实用（例如存储向量嵌入）。将数据分层写入 Lance 时，Fluss 会自动将 `ARRAY` 列转换为 Lance 的 List 类型（对于固定维度数组则为 FixedSizeList）。

### 数组类型的应用场景

数组类型特别适用于以下场景：

- **向量嵌入（Vector Embeddings）**：存储由机器学习模型生成的嵌入向量（如文本嵌入、图像嵌入）
- **多维特征**：为推荐系统或分析场景存储特征向量
- **时间序列数据**：存储数值型数据点序列
- **批处理**：将一组相关数值集合存储在一起

### 创建包含数组列的表

你可以创建一个包含数组列的 Fluss 表，并将其分层写入 Lance：

**Flink SQL**

```sql
CREATE TABLE product_embeddings (
    product_id BIGINT,
    product_name STRING,
    embedding ARRAY<FLOAT>,
    tags ARRAY<STRING>,
    PRIMARY KEY (product_id) NOT ENFORCED
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s'
);
```

### 向量嵌入示例

以下是在推荐系统中结合 Fluss 与 Lance 存储向量嵌入的完整示例：

**Flink SQL**

```sql
USE CATALOG fluss_catalog;

-- 创建用于存储商品嵌入向量的表
CREATE TABLE product_vectors (
    product_id BIGINT,
    product_name STRING,
    category STRING,
    embedding ARRAY<FLOAT>,
    created_time TIMESTAMP
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '1min',
    'lance.max_row_per_file' = '1024'
);

-- 插入带有嵌入向量的示例数据
INSERT INTO product_vectors VALUES
(1, 'Laptop', 'Electronics', ARRAY[0.23, 0.45, 0.67, 0.12, 0.89], CURRENT_TIMESTAMP),
(2, 'Phone', 'Electronics', ARRAY[0.21, 0.43, 0.65, 0.15, 0.87], CURRENT_TIMESTAMP),
(3, 'Book', 'Media', ARRAY[0.78, 0.32, 0.11, 0.54, 0.23], CURRENT_TIMESTAMP);
```

### 从 Lance 读取数组数据

数据分层写入 Lance 后，即可利用 Lance 的向量检索能力执行相似度搜索：

**使用向量检索的 Lance Python 示例**

```python
import lance
import numpy as np

# 连接到 Lance 数据集
ds = lance.dataset("s3://my-bucket/my_database/product_vectors.lance")

# 读取全部数据
df = ds.to_table().to_pandas()
print(df)

# 执行向量相似度检索
# 查询向量（例如搜索词的嵌入向量）
query_vector = np.array([0.22, 0.44, 0.66, 0.13, 0.88])

# 使用 Lance 的向量索引搜索相似商品
results = ds.to_table(
    nearest={
        "column": "embedding",
        "q": query_vector,
        "k": 5
    }
).to_pandas()

print("Top 5 similar products:")
print(results[['product_id', 'product_name', 'category']])
```

### 定长数组的高级用法

为了在使用向量嵌入时获得最佳性能，可以使用定长数组：

**Flink SQL**

```sql
CREATE TABLE image_embeddings (
    image_id BIGINT,
    image_url STRING,
    embedding ARRAY<FLOAT>,
    metadata ROW<width INT, height INT, format STRING>
) WITH (
    'table.datalake.enabled' = 'true',
    'table.datalake.freshness' = '30s'
);
```

### 最佳实践

在 Lance 中使用数组列时，建议遵循以下最佳实践：

1. **固定维度**：保持所有行的嵌入维度一致，以获得更优性能
2. **数据类型**：根据精度需求，为数值型嵌入选择 `FLOAT` 或 `DOUBLE`
3. **批次大小**：根据嵌入向量大小和查询模式调整 `lance.max_row_per_file`
4. **新鲜度**：结合业务场景合理设置 `table.datalake.freshness`（在延迟与写入效率之间取得平衡）

### 性能考量

- Lance 使用 Arrow 列式格式高效存储数组
- 定长数组（所有元素长度相同）的存储效率更高
- Lance 支持向量索引，可在数组列上实现快速相似度检索
- 对于高维嵌入向量（例如 1024 维以上），建议增加 Flink TaskManager 的堆外内存
