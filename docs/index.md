<!-- Source: https://fluss.apache.org/docs/ -->

# 什么是 Apache Fluss？

Apache Fluss（德语意为“河流”，发音 `/flus/`）是一个开源的、湖仓原生的流式存储系统，专为实时分析与 AI 场景打造。它允许应用程序以流的方式消费表的变更、按主键查询数据行，并通过湖仓集成访问历史数据。

Fluss 与 **Apache Flink** 和 **Apache Spark** 集成，支持亚秒级延迟的流式读写。其列式存储支持列裁剪（projection）与谓词下推（predicate pushdown）。数据组织为两种表类型：仅追加的**日志表（Log Tables）**与可更新的**主键表（PrimaryKey Tables）**。

Fluss 同时支撑了 **Lakestream**——**Streamhouse** 架构中共享的流湖一体表存储底座。了解存储与独立计算引擎如何协同工作，请参阅 [Streamhouse 与 Lakestream](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/)。![Apache Fluss 架构总览，展示数据源、Gateway、读取模式与湖仓集成](https://fluss.apache.org/assets/images/fluss-overview-light-7a467a36d95a25b0f1a5b6e5e83185f4.png)![Apache Fluss 架构总览，展示数据源、Gateway、读取模式与湖仓集成](https://fluss.apache.org/assets/images/fluss-overview-dark-feb4988d738e782c21a39c3204bcbeb3.png)

## 使用场景

Fluss 适用于通过流式消费、主键点查和湖仓访问来共享持续维护表数据的各类工作负载。具体可用的访问路径取决于表类型及集成方式。针对特定应用的索引、延迟或隔离需求，专用数据副本仍可能具有价值。

### 1. 面向机器学习推理与训练的实时特征存储

Fluss **主键表**可以通过键值点查（key-value lookup）对外提供持续维护的特征行，并通过流式读取对外暴露特征变更；湖仓分层（lake tiering）则支持历史数据访问。复用特征定义和已维护的结果有助于减少重复的数据管道；但训练与在线推理仍需显式定义数据新鲜度与时间点（point-in-time）语义。

### 2. 实时风控、欺诈检测与决策审计

应用程序可以消费表的实时变更并查询持续维护的实体数据，以支持实时决策。若需完整回溯某次决策，应用程序还需在合适的数据保留策略下记录输入数据、规则或模型版本以及决策结果。

### 3. 实时实体画像与 Customer 360

计算引擎可以对源表进行数据丰富（enrich），并发布可复用的实体画像。内置支持的合并引擎（Merge Engine）和部分列更新（partial update）有助于由多个生产者共同维护共享数据行。时间窗口和业务转换逻辑仍由负责生产的计算作业承担。

### 4. 面向 LLM 系统的 AI Agent 记忆与上下文工程

共享表可以为 AI 服务提供持续维护的上下文信息：

- **会话记忆（Session memory）**：对话日志
- **实体记忆（Entity memory）**：实时键值事实数据
- **行为记忆（Behavioral memory）**：流式特征
- **语义记忆（Semantic memory）**：通过受支持的 Lance 集成访问的数据

检索服务使用每张表及其集成所支持的访问路径。Prompt 构造、检索策略、决策日志记录以及任何额外索引仍由 AI 应用本身负责。

### 5. 实时运营分析

列式存储、列裁剪以及受支持的剪枝优化能够显著减少查询引擎需要读取的数据量。查询引擎可以访问 Fluss、已提交的湖仓数据，或通过受支持的联合读取（Union Read）集成同时访问两者。查询延迟与所读数据的新鲜度应当分开评估。

### 6. 结果可复用的流式 ETL

Flink 作业可以读取共享表、执行 Join 或聚合操作，并将持续维护的结果表发布给其他工作负载使用。Delta Join 和部分列更新等受支持的模式可以减少重复状态。窗口、定时器及中间执行状态在需要时仍保持为计算作业私有。

## 下一步

- [快速入门（QuickStart）](https://fluss.apache.org/docs/quickstart/flink/)：几分钟内快速上手 Fluss。
- [Fluss 架构](https://fluss.apache.org/docs/concepts/architecture/)：深入了解 Fluss 的系统架构。
- [表设计](https://fluss.apache.org/docs/table-design/overview/)：探索 Fluss 的表类型、分区和分桶机制。
- [Streamhouse 与 Lakestream](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/)：理解整体架构及其协同的流湖一体表存储底座。
- [开发指南](https://fluss.apache.org/community/dev/ide-setup/)：搭建开发环境并参与社区贡献。
