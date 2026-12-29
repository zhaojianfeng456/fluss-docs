<!-- Source: https://fluss.apache.org/docs/streaming-lakehouse/overview/ -->

# Lakestream 概述

Fluss 为 Lakestream 架构基础提供了流表层（streaming table layer）与湖仓集成能力。通过 Apache Flink 分层作业维护数据湖层的表表示，受支持的读取端则利用记录的分层进度跨两层访问数据。相关定义与架构图请参阅 [Streamhouse 与 Lakestream](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/)。

## 元数据、分层与读取

以下三种机制确保两层之间保持协同：

1. **共享元数据**：用于标识表、定义其 Schema，并映射其物理表示及进度。流式分桶与数据湖分区之间需要建立明确的关系，但二者的物理布局不必完全一致。
2. **托管分层（Managed tiering）**：根据流式数据持续维护数据湖层的表表示。在 Fluss 中，[分层服务（Tiering Service）](https://fluss.apache.org/docs/streaming-lakehouse/tiering-service/)作为 Apache Flink 作业运行。它负责将数据写入并提交到数据湖，然后记录关联的流式进度。这属于存储层维护操作；业务逻辑转换则在计算引擎中独立运行。
3. **受支持的联合读取（Union Read）**：利用已提交的数据湖表示及其关联的流式进度，从 Fluss 中读取所需的增量数据。仅追加（append-only）读取必须避免因重叠而产生数据缺失或重复记录；可变表（mutable-table）读取还必须正确处理版本、更新和删除。

仅数据湖查询（lake-only query）只能看到已提交到数据湖的数据。而[联合读取（Union Read）](https://fluss.apache.org/docs/streaming-lakehouse/union-read/)通过理解两层协同机制的集成组件，跨两层访问相关数据。仅兼容数据湖的计算引擎并不会自动具备联合读取能力。具体的读取行为取决于表类型、数据湖格式、计算引擎及执行模式；该架构并不意味着所有表和引擎之间存在全局同步的单一快照。

## 支持的集成

应用程序的写入通过受支持的 Fluss 表接口进入系统，而分层服务负责维护数据湖表示。Schema 变更必须遵循受支持的 Fluss 工作流，以确保两层表示始终保持同步。

Fluss 支持与 [Paimon](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/paimon/)、[Iceberg](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/iceberg/)、[Hudi](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/hudi/) 和 [Lance](https://fluss.apache.org/docs/streaming-lakehouse/datalake-formats/lance/) 集成。请查阅你所部署版本以及所选数据湖格式与引擎的文档，以了解支持的表类型、读写能力及 Schema 演进支持情况。

## 快速开始

1. **体验 Lakestream**：按照 [Lakestream 快速入门](https://fluss.apache.org/docs/quickstart/lakehouse/)使用 Docker 进行体验。
2. **了解数据维护**：学习[分层服务](https://fluss.apache.org/docs/streaming-lakehouse/tiering-service/)如何维护数据湖表示。
3. **选择访问路径**：了解[联合读取（Union Read）](https://fluss.apache.org/docs/streaming-lakehouse/union-read/)与仅数据湖读取。
4. **部署**：按照[部署 Lakestream](https://fluss.apache.org/docs/install-deploy/deploying-streaming-lakehouse/) 指南完成部署。
