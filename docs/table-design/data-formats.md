<!-- Source: https://fluss.apache.org/docs/table-design/data-formats/ -->

# 数据格式（Data Formats）

在 Fluss 中，数据格式主要定义了**数据的存储与访问方式**。每种格式都旨在平衡存储效率、读取性能和查询能力。

本页介绍 Fluss 中可用的数据格式，并提供根据工作负载特征选择合适格式的指导。

### 如何理解 Fluss 中的数据格式

从宏观层面看，数据格式决定了：

- 数据在磁盘上的布局方式（列式 vs 行式）
- 数据扫描、过滤或列裁剪的效率
- 工作负载更偏向流式扫描还是按键访问

Fluss 中的数据格式决定了以下权衡：

- CPU 与 I/O 的权衡
- 重扫描（Scan-heavy）与重点查（Lookup-heavy）工作负载
- 分析型与操作型访问模式

---

## 日志格式（Log Format）与 KV 格式（KV Format）

在 Fluss 中，存储格式根据数据访问方式的不同分为两种用途：

- **日志格式（Log Format）**专为按写入顺序读取数据而设计，常用于流式工作负载、仅追加表以及 Changelog 类数据。
- **KV 格式（KV Format）**专为按键访问数据而设计，适用于查询通过键查找或更新值且只需每个键最新值的场景。

ARROW 可用作日志格式，而 COMPACTED 同时支持日志格式和 KV 格式。

## ARROW 格式（默认）

### 概览

ARROW 是 Fluss 中的**默认日志格式**。它采用列式布局存储数据，按列而非按行组织信息。这种布局非常适合分析型和流式工作负载。

### 核心特性

- **列裁剪（Column Pruning）**：仅读取查询所需的列
- **谓词下推（Predicate Pushdown）**：在存储层高效应用过滤条件
- **Arrow 生态集成**：兼容基于 Arrow 的数据处理框架

### 适用场景

ARROW 推荐用于：

- 仅访问部分列的分析型查询
- 需要选择性列读取的流式工作负载
- 查询模式多样的通用表
- 能够受益于谓词下推的工作负载

### ARROW 的权衡

ARROW 在以下工作负载中效率较低：

- 始终需要读取所有列
- 主要按键访问单行数据

---

## COMPACTED 格式

### 概览

COMPACTED 采用**行式格式**，专注于降低存储空间占用和 CPU 开销。它针对查询通常访问整行而非个别列的工作负载进行了优化。

### 核心特性

- **更低的存储开销**：变长编码最大程度减少磁盘占用
- **更低的 CPU 开销**：当所有列一起访问时效率更高
- **行式访问**：针对整行读取进行优化
- **键值支持**：可配置用于基于键的访问模式

### 适用场景

COMPACTED 推荐用于：

- 查询通常选择所有列的表
- 大型向量或 Embedding 表
- 预聚合结果或物化视图
- 宽表（反规范化表或 Join 结果表）
- 相比选择性列访问更注重存储效率的工作负载

---

## 配置

要为日志数据启用 COMPACTED 格式，请设置 `table.log.format` 选项：

```sql
CREATE TABLE my_table (
  id BIGINT,
  data STRING,
  PRIMARY KEY (id) NOT ENFORCED
) WITH (
  'table.log.format' = 'COMPACTED'
);
```

### 结合 WAL Changelog 镜像使用 COMPACTED

对于只需要**每个键最新值**的键值类工作负载，可以同时为日志和 KV 数据使用 COMPACTED 格式，并结合 WAL Changelog 镜像模式：

```sql
CREATE TABLE kv_table (
  key STRING,
  value STRING,
  PRIMARY KEY (key) NOT ENFORCED
) WITH (
  'table.log.format' = 'COMPACTED',
  'table.kv.format' = 'COMPACTED',
  'table.changelog.image' = 'WAL'
);
```

### COMPACTED 的权衡

以下情况不推荐使用 COMPACTED：

- 查询只需读取表中的少数几列
- 需要应用过滤条件以减少读取的数据量
- 分析型工作负载需要灵活访问单个列
- 必须保留历史变更或完整 Changelog 数据

## ARROW 与 COMPACTED 对比

| 特性 | ARROW | COMPACTED |
| --- | --- | --- |
| 物理布局 | 列式 | 行式 |
| 典型访问模式 | 带列裁剪与过滤的扫描 | 整行读取或按键点查 |
| 列裁剪 | ✅ 支持 | ❌ 不支持 |
| 谓词下推 | ✅ 支持 | ❌ 不支持 |
| 存储效率 | 良好 | 优秀 |
| CPU 效率 | 选择性读取更优 | 整行读取更优 |
| 日志格式 | ✅ 支持 | ✅ 支持 |
| KV 格式 | ❌ 不支持 | ✅ 支持 |
| 最适用场景 | 分析型工作负载 | 状态表 / 物化数据 |
