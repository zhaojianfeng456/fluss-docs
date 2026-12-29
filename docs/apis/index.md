<!-- Source: https://fluss.apache.org/docs/apis/ -->

# 简介

[Apache Fluss](https://fluss.apache.org/) 是一个专为实时分析构建的流式存储系统，作为 Lakehouse 架构的实时数据层。

本文档涵盖 [Java](https://fluss.apache.org/docs/apis/java/)、Rust、Python 和 C++ 的 **Fluss 客户端库**，这些客户端均在 [Apache Fluss](https://github.com/apache/fluss) 代码仓库中开发。通过这些客户端，你可以：

- **创建和管理**数据库、表和分区
- **写入**数据到日志表（仅追加）和主键表（upsert/delete）
- 通过日志扫描和主键查询**读取**数据
- 与更广泛的 Fluss 生态系统（包括 Lakehouse 快照）**集成**

## 前置条件

使用任何客户端库之前，你需要一个正在运行的 Fluss 集群。请参阅[部署本地集群](https://fluss.apache.org/docs/install-deploy/deploying-local-cluster/)指南以快速开始。

## 核心概念

- **日志表（Log table）** — 仅追加表（无主键）。记录一旦写入即不可变。适用于事件流、日志和审计追踪。
  - **Offset（偏移量）** — 记录在日志表分桶中的位置，用于跟踪读取进度。从 `EARLIEST_OFFSET` 开始可读取全部数据，或通过 `list_offsets` 获取当前最新偏移量以仅读取新记录。
- **主键表（Primary key / PK table）** — 带有主键的表。支持 upsert（更新插入）、delete（删除）和点查（point lookup）。
- **分桶（Bucket）** — 表内的并行度单元（类似于 Kafka 分区）。每张表包含一个或多个分桶，读取器按单个分桶进行订阅。
- **分区（Partition）** — 按列值（例如按日期或地区）组织数据的方式。每个分区包含各自的一组分桶。写入数据前必须显式创建分区。

## 客户端概览

|  | Rust | Python | C++ |
| --- | --- | --- | --- |
| **包** | crates.io 上的 [fluss-rs](https://crates.io/crates/fluss-rs) | 从源码构建（PyO3） | 从源码构建（CMake） |
| **异步运行时** | Tokio | asyncio | 同步（内部管理 Tokio 运行时） |
| **数据格式** | Arrow RecordBatch / GenericRow | PyArrow / Pandas / dict | Arrow RecordBatch / GenericRow |
| **日志表** | 读 + 写 | 读 + 写 | 读 + 写 |
| **主键表** | Upsert + Delete + Lookup | Upsert + Delete + Lookup | Upsert + Delete + Lookup |
| **分区表** | 读 + 写 | 读 + 写 | 读 + 写 |

## 本指南的组织结构

这些指南将逐步介绍安装、配置以及各类表的使用方法。Rust、Python 和 C++ 的代码示例并排展示；Java 客户端则拥有独立的完整指南。
