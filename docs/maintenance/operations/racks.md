<!-- Source: https://fluss.apache.org/docs/maintenance/operations/racks/ -->

# 跨机架均衡副本（Balancing Replicas Across Racks）

机架感知（rack awareness）功能旨在将同一分桶的多个副本分布在不同的机架（rack）上。这将 Fluss 提供的数据保护保障从单台服务器故障扩展到整个机架故障，从而显著降低单个机架上所有 TabletServer 同时宕机时的数据丢失风险。

要指定某个 TabletServer 所属的机架，可以设置 `tablet-server.rack` 配置项：

**conf/server.yaml**

```yaml
tablet-server.rack: RACK1
```

> [!NOTE]
>
> 仅当所有存活的 TabletServer 都上报了 `tablet-server.rack` 值时，机架感知分配才会生效。如果任意一台存活的 TabletServer 缺少机架信息，新建的表和分区将回退至非机架感知分配。这使得可以通过滚动重启逐步添加机架配置，但在过渡期间创建的副本分配不保证跨机架分布，也不会在之后自动重新调整。

创建表时会遵循机架约束，确保副本尽可能分散在多个机架上。具体而言，每个分桶的副本将跨越“可用机架数”与 `table.replication.factor` 二者的较小值（即 `min(#racks, table.replication.factor)`），从而最大化副本的跨机架分布。

将副本分配到 TabletServer 的算法可确保无论 TabletServer 在各机架间如何分布，每台 TabletServer 上的 Leader 副本数量保持一致，有助于维持系统的吞吐均衡。

但是，如果各机架分配的 TabletServer 数量不相等，副本分布将会不均匀：TabletServer 数量较少的机架将承担更多副本，导致更高的存储占用和更多的复制资源消耗。因此，强烈建议为每个机架配置相同数量的 TabletServer，以确保最优的资源利用率和均衡的负载均衡分布。
