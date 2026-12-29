<!-- Source: https://fluss.apache.org/docs/maintenance/tiered-storage/overview/ -->

# 概述

借助分层存储，Fluss 允许您独立扩展计算资源和存储资源，提供更好的客户端隔离性，并加快运维维护速度。

Fluss 根据数据的访问模式、性能要求和成本考量，将数据组织到不同的存储层中。

如需深入了解 Fluss 如何组织其存储层级，请参阅博客文章：

- [Fluss Storage Hierarchy](https://fluss.apache.org/blog/fluss-storage-hierarchy/)

Fluss 确保近期数据存储在本地以获得更高的读写性能，而历史数据存储在[远程存储](https://fluss.apache.org/docs/maintenance/tiered-storage/remote-storage/)中以降低成本。

此外，由于 Fluss 的原生数据格式针对实时读写进行了优化，不可避免地对批处理分析不够友好，因此 Fluss 还引入了[湖仓存储](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/)，以广为人知的开放数据湖格式存储数据，从而提供更优的分析性能。目前支持的格式包括 Paimon、Iceberg、Hudi 和 Lance。未来还将支持更多种类的数据湖，敬请期待！

整体分层存储架构如下图所示：![Tiered Storage](https://fluss.apache.org/assets/images/tiered-storage-light-4b7e097811005d8d66e36e46b351ab32.png)![Tiered Storage](https://fluss.apache.org/assets/images/tiered-storage-8691e40034303325cc16893aff612f94.png)
