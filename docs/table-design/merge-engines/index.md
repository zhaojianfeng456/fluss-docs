<!-- Source: https://fluss.apache.org/docs/table-design/merge-engines/ -->

# 合并引擎（Merge Engines）

Fluss 中的**合并引擎（Merge Engine）**是专门用于高效处理和整合主键表数据更新的核心组件。它为用户提供了灵活定义新写入记录如何与具有相同主键的已有记录进行合并的能力。用户可以根据具体业务场景指定不同的合并引擎来自定义合并行为。

目前支持以下合并引擎：

1. [默认合并引擎（LastRow）](https://fluss.apache.org/docs/table-design/merge-engines/default/)
2. [FirstRow 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/first-row/)
3. [Versioned 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/versioned/)
4. [Aggregation 合并引擎](https://fluss.apache.org/docs/table-design/merge-engines/aggregation/)
