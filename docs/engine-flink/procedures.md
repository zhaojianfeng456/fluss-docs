<!-- Source: https://fluss.apache.org/docs/engine-flink/procedures/ -->

# Flink 存储过程（Procedures）

Fluss 提供了存储过程（Stored Procedures），用于通过 Flink SQL 执行运维和管理操作。所有存储过程均位于 `sys` 命名空间下，并可使用 `CALL` 语句调用。

## 可用的存储过程

您可以使用以下语句列出所有可用的存储过程：

**Flink SQL**

```sql
SHOW PROCEDURES;
```

## 访问控制存储过程

Fluss 提供了用于管理访问控制列表（ACL）的存储过程，以实现安全与授权管理。更多详情请参阅[安全](https://fluss.apache.org/docs/security/overview/)文档。

### add_acl

添加一条 ACL 条目，向主体（Principal）授予权限。

**语法：**

```sql
CALL [catalog_name.]sys.add_acl(
  resource => 'STRING',
  permission => 'STRING', 
  principal => 'STRING',
  operation => 'STRING',
  host => 'STRING'  -- optional, defaults to '*'
)
```

**参数：**

- `resource`（必需）：要授予权限的资源。可以是表示集群级权限的 `'CLUSTER'`，或是具体的资源名称（例如数据库名或表名）。
- `permission`（必需）：要授予的权限类型。有效值为 `'ALLOW'` 或 `'DENY'`。
- `principal`（必需）：要授予权限的主体，格式为 `'Type:Name'`（例如 `'User:Alice'`）。
- `operation`（必需）：要授予的操作类型。有效值包括 `'READ'`、`'WRITE'`、`'CREATE'`、`'DELETE'`、`'ALTER'`、`'DESCRIBE'`、`'CLUSTER_ACTION'`、`'IDEMPOTENT_WRITE'`。
- `host`（可选）：允许主体访问该资源的主机地址。默认为 `'*'`（所有主机）。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Grant read permission to user Alice from any host
CALL sys.add_acl(
  resource => 'CLUSTER',
  permission => 'ALLOW',
  principal => 'User:Alice',
  operation => 'READ',
  host => '*'
);

-- Grant write permission to user Bob from a specific host
CALL sys.add_acl(
  resource => 'my_database.my_table',
  permission => 'ALLOW',
  principal => 'User:Bob',
  operation => 'WRITE',
  host => '192.168.1.100'
);
```

### drop_acl

移除一条 ACL 条目以撤销权限。

**语法：**

```sql
CALL [catalog_name.]sys.drop_acl(
  resource => 'STRING',
  permission => 'STRING',
  principal => 'STRING', 
  operation => 'STRING',
  host => 'STRING'  -- optional, defaults to '*'
)
```

**参数：**

所有参数接受的值与 `add_acl` 相同。您可以使用 `'ANY'` 作为通配符来匹配多条记录以进行批量删除。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Remove a specific ACL entry
CALL sys.drop_acl(
  resource => 'CLUSTER',
  permission => 'ALLOW',
  principal => 'User:Alice',
  operation => 'READ',
  host => '*'
);

-- Remove all ACL entries for a specific user
CALL sys.drop_acl(
  resource => 'ANY',
  permission => 'ANY',
  principal => 'User:Alice',
  operation => 'ANY',
  host => 'ANY'
);
```

### list_acl

列出匹配指定过滤条件的 ACL 条目。

**语法：**

```sql
CALL [catalog_name.]sys.list_acl(
  resource => 'STRING',
  permission => 'STRING',  -- optional, defaults to 'ANY'
  principal => 'STRING',   -- optional, defaults to 'ANY'
  operation => 'STRING',   -- optional, defaults to 'ANY'
  host => 'STRING'         -- optional, defaults to 'ANY'
)
```

**参数：**

所有参数接受的值与 `add_acl` 相同。使用 `'ANY'` 作为通配符可匹配该参数的所有值。

**返回值：** 字符串数组，每个元素表示一条 ACL 条目，格式为：`resource="...";permission="...";principal="...";operation="...";host="..."`

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- List all ACL entries
CALL sys.list_acl(resource => 'ANY');

-- List all ACL entries for a specific user
CALL sys.list_acl(
  resource => 'ANY',
  principal => 'User:Alice'
);

-- List all read permissions
CALL sys.list_acl(
  resource => 'ANY',
  operation => 'READ'
);
```

## 集群配置存储过程

Fluss 提供了无需重启服务端即可动态管理集群配置的存储过程。

### get_cluster_configs

获取集群配置值。

**语法：**

```sql
-- Get multiple configurations
CALL [catalog_name.]sys.get_cluster_configs(config_keys => 'key1' [, 'key2', ...])

-- Get all cluster configurations
CALL [catalog_name.]sys.get_cluster_configs()
```

**参数：**

- `config_keys`（可选）：要获取的配置键名。如果省略，则返回所有集群配置。

**返回值：** 包含以下列的表：

- `config_key`：配置键名
- `config_value`：当前值
- `config_source`：配置来源（例如 `DYNAMIC_CONFIG`、`STATIC_CONFIG`）

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Get a specific configuration
CALL sys.get_cluster_configs(
  config_keys => 'kv.rocksdb.shared-rate-limiter.bytes-per-sec'
);

-- Get multiple configuration
CALL sys.get_cluster_configs(
  config_keys => 'kv.rocksdb.shared-rate-limiter.bytes-per-sec', 'datalake.format'
);

-- Get all cluster configurations
CALL sys.get_cluster_configs();
```

### set_cluster_configs

动态设置集群配置。

**语法：**

```sql
-- Set configuration values
CALL [catalog_name.]sys.set_cluster_configs(
  config_pairs => 'key1', 'value1' [, 'key2', 'value2' ...]
)
```

**参数：**

- `config_pairs`（必需）：配置项的键值对，参数个数必须为偶数。

**重要说明：**

- 更改在应用前会进行校验，并持久化存储在 ZooKeeper 中
- 更改会自动应用到所有服务端节点（CoordinatorServer 和 TabletServer）
- 更改在服务端重启后依然有效
- 并非所有配置都支持动态修改。服务端将拒绝无效的修改请求

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Set RocksDB rate limiter
CALL sys.set_cluster_configs(
  config_pairs => 'kv.rocksdb.shared-rate-limiter.bytes-per-sec', '200MB'
);

-- Set RocksDB rate limiter and datalake format
CALL sys.set_cluster_configs(
  config_pairs => 'kv.rocksdb.shared-rate-limiter.bytes-per-sec', '200MB', 'datalake.format','paimon'
);
```

### append_cluster_configs

动态向列表（list）类型或映射（map）类型的集群配置追加值。

**语法：**

```sql
-- Append collection configuration values
CALL [catalog_name.]sys.append_cluster_configs(
  config_pairs => 'key1', 'value1' [, 'key2', 'value2' ...]
)
```

**参数：**

- `config_pairs`（必需）：配置项的键值对，参数个数必须为偶数。

**重要说明：**

- `APPEND` 操作仅支持列表类型或映射类型的配置键
- 对于映射类型的配置，值必须使用 `map-key:map-value` 格式
- 追加已存在键的映射条目将被拒绝

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Add a SASL Plain credential
CALL sys.append_cluster_configs(
  config_pairs => 'security.sasl.plain.credentials', 'bob:bob-secret'
);
```

### subtract_cluster_configs

动态从列表（list）类型或映射（map）类型的集群配置中移除值。

**语法：**

```sql
-- Subtract collection configuration values
CALL [catalog_name.]sys.subtract_cluster_configs(
  config_pairs => 'key1', 'value1' [, 'key2', 'value2' ...]
)
```

**参数：**

- `config_pairs`（必需）：配置项的键值对，参数个数必须为偶数。

**重要说明：**

- `SUBTRACT` 操作仅支持列表类型或映射类型的配置键
- 对于列表类型的配置，`SUBTRACT` 会移除精确匹配的列表值
- 对于映射类型的配置，值必须使用 `map-key:map-value` 格式，但移除时仅按 `map-key` 进行匹配；提供的 `map-value` 在匹配时会被忽略
- 移除不存在的列表值或映射键是一个空操作（no-op）

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Remove user "bob" from the SASL Plain credentials map.
-- This removes the "bob" entry even if the stored secret is different.
CALL sys.subtract_cluster_configs(
  config_pairs => 'security.sasl.plain.credentials', 'bob:any-secret'
);
```

### reset_cluster_configs

动态重置集群配置。

**语法：**

```sql
-- reset configuration values
CALL [catalog_name.]sys.reset_cluster_configs(config_keys => 'key1' [, 'key2', ...])
```

**参数：**

- `config_keys`（必需）：要重置的配置键名。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Reset a specific configuration
CALL sys.reset_cluster_configs(
  config_keys => 'kv.rocksdb.shared-rate-limiter.bytes-per-sec'
);

-- Reset RocksDB rate limiter and datalake format
CALL sys.reset_cluster_configs(
  config_keys => 'kv.rocksdb.shared-rate-limiter.bytes-per-sec', 'datalake.format'
);
```

## 重均衡存储过程（Rebalance Procedures）

Fluss 提供了根据工作负载在集群中重新均衡分桶的存储过程。重均衡主要发生在以下场景：将现有的 TabletServer 从集群下线、向集群添加新的 TabletServer，以及针对负载不均的日常调整。

### add_server_tag

为集群中的 TabletServer 添加服务端标签（Server Tag）。例如，为 `tabletServer-0` 添加 `PERMANENT_OFFLINE` 标签表示 `tabletServer-0` 即将永久下线，在下一次重均衡期间，该节点上的所有分桶都需要迁移出去。

**语法：**

```sql
CALL [catalog_name.]sys.add_server_tag(
  tabletServers => 'STRING',
  serverTag => 'STRING'
)
```

**参数：**

- `tabletServers`（必需）：要添加标签的 TabletServer ID。可以是单个服务端 ID（例如 `'0'`）或以逗号分隔的多个 ID（例如 `'0,1,2'`）。
- `serverTag`（必需）：要添加到 TabletServer 的标签。有效值包括：
  - `'PERMANENT_OFFLINE'`：表示该 TabletServer 已永久下线并将被退役。下一次重均衡期间，该服务端上的所有分桶都将被迁出。
  - `'TEMPORARY_OFFLINE'`：表示该 TabletServer 暂时下线（例如进行升级）。分桶可能会暂时迁出，但服务端重新上线后可以迁回。

**返回值：** 如果操作成功完成，返回包含单个元素 `'success'` 的数组。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Add PERMANENT_OFFLINE tag to a single TabletServer
CALL sys.add_server_tag('0', 'PERMANENT_OFFLINE');

-- Add TEMPORARY_OFFLINE tag to multiple TabletServers
CALL sys.add_server_tag('1,2,3', 'TEMPORARY_OFFLINE');
```

### remove_server_tag

从集群中的 TabletServer 移除服务端标签。此操作通常在之前打过标签的 TabletServer 准备恢复正常服务时，或取消计划中的下线操作时使用。

**语法：**

```sql
CALL [catalog_name.]sys.remove_server_tag(
  tabletServers => 'STRING',
  serverTag => 'STRING'
)
```

**参数：**

- `tabletServers`（必需）：要移除标签的 TabletServer ID。可以是单个服务端 ID（例如 `'0'`）或以逗号分隔的多个 ID（例如 `'0,1,2'`）。
- `serverTag`（必需）：要从 TabletServer 移除的标签。有效值包括：
  - `'PERMANENT_OFFLINE'`：从 TabletServer 移除永久下线标签。
  - `'TEMPORARY_OFFLINE'`：从 TabletServer 移除临时下线标签。

**返回值：** 如果操作成功完成，返回包含单个元素 `'success'` 的数组。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Remove PERMANENT_OFFLINE tag from a single TabletServer
CALL sys.remove_server_tag('0', 'PERMANENT_OFFLINE');

-- Remove TEMPORARY_OFFLINE tag from multiple TabletServers
CALL sys.remove_server_tag('1,2,3', 'TEMPORARY_OFFLINE');
```

### add_server_tag_by_rack

在 CoordinatorServer 处理请求时，为属于指定机架（Rack）的 TabletServer 添加服务端标签。这是一个便捷操作，可在单次操作中解析当前机架成员并为匹配的 TabletServer ID 打上标签。

**语法：**

```sql
CALL [catalog_name.]sys.add_server_tag_by_rack(
  racks => 'STRING',
  serverTag => 'STRING'
)
```

**参数：**

- `racks`（必需）：目标机架标识符。可以是单个机架（例如 `'rack-0'`）或以逗号分隔的多个机架（例如 `'rack-0,rack-1'`）。
- `serverTag`（必需）：要添加到匹配 TabletServer 的标签。有效值包括：
  - `'PERMANENT_OFFLINE'`：表示该 TabletServer 已永久下线并将被退役。下一次重均衡期间，该服务端上的所有分桶都将被迁出。
  - `'TEMPORARY_OFFLINE'`：表示该 TabletServer 暂时下线（例如进行升级）。分桶可能会暂时迁出，但服务端重新上线后可以迁回。

**返回值：** 如果操作成功完成，返回包含单个元素 `'success'` 的数组。

**重要说明：**

- 仅对 CoordinatorServer 处理该操作时已在所请求机架中注册的 TabletServer 打标签。如果没有匹配的 TabletServer，操作将成功返回且不做任何更改。
- 该操作不会创建持久化的机架策略。之后注册到该机架的 TabletServer 不会继承该标签。
- 即使没有匹配的 TabletServer，调用者也必须具备集群的 `ALTER` 权限。
- 如果任意匹配的 TabletServer 已带有不同的标签，操作将失败，且所有标签均不生效。
- 在下线物理机架之前，请在外部调度器中隔离（cordon）该机架，以防止新的 TabletServer 被调度到该机架。此存储过程并非硬隔离机制，也不会主动迁移现有副本。添加 `PERMANENT_OFFLINE` 后，请触发重均衡并确认该机架上已无剩余分桶分配，再关闭其机器。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Add PERMANENT_OFFLINE tag to all TabletServers in rack-0
CALL sys.add_server_tag_by_rack('rack-0', 'PERMANENT_OFFLINE');

-- Add TEMPORARY_OFFLINE tag to all TabletServers in rack-0 and rack-1
CALL sys.add_server_tag_by_rack('rack-0,rack-1', 'TEMPORARY_OFFLINE');
```

### remove_server_tag_by_rack

在 CoordinatorServer 处理请求时，从属于指定机架的 TabletServer 移除服务端标签。

**语法：**

```sql
CALL [catalog_name.]sys.remove_server_tag_by_rack(
  racks => 'STRING',
  serverTag => 'STRING'
)
```

**参数：**

- `racks`（必需）：目标机架标识符。可以是单个机架（例如 `'rack-0'`）或以逗号分隔的多个机架（例如 `'rack-0,rack-1'`）。
- `serverTag`（必需）：要从匹配 TabletServer 移除的标签。有效值包括：
  - `'PERMANENT_OFFLINE'`：从 TabletServer 移除永久下线标签。
  - `'TEMPORARY_OFFLINE'`：从 TabletServer 移除临时下线标签。

**返回值：** 如果操作成功完成，返回包含单个元素 `'success'` 的数组。

**重要说明：**

- 仅考虑 CoordinatorServer 处理该操作时已在所请求机架中注册的 TabletServer。如果没有匹配的 TabletServer，操作将成功返回且不做任何更改。
- 即使没有匹配的 TabletServer，调用者也必须具备集群的 `ALTER` 权限。
- 如果任意匹配的 TabletServer 带有不同的标签，操作将失败，且所有标签均不会被移除。
- 已下线或已迁移到其他机架的带标签 TabletServer 不会被其原机架选中。请使用 `remove_server_tag` 并指定其 TabletServer ID 显式移除标签。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Remove PERMANENT_OFFLINE tag from all TabletServers in rack-0
CALL sys.remove_server_tag_by_rack('rack-0', 'PERMANENT_OFFLINE');

-- Remove TEMPORARY_OFFLINE tag from all TabletServers in rack-0 and rack-1
CALL sys.remove_server_tag_by_rack('rack-0,rack-1', 'TEMPORARY_OFFLINE');
```

### rebalance

触发一次重均衡操作，在集群中的 TabletServer 之间重新分布分桶。该存储过程有助于根据指定目标均衡工作负载，例如在集群中均匀分布副本（Replica）或主副本（Leader）。

**语法：**

```sql
CALL [catalog_name.]sys.rebalance(
  priorityGoals => 'STRING'
)
```

**参数：**

- `priorityGoals`（必需）：要实现的重均衡目标，以目标类型指定。可以是单个目标（例如 `'REPLICA_DISTRIBUTION'`）或以逗号分隔的多个目标（例如 `'RACK_AWARE,REPLICA_DISTRIBUTION,LEADER_DISTRIBUTION'`）。有效目标类型包括：
  - `'RACK_AWARE'`：确保同一分桶的副本分布在不同的机架上。当需要机架感知时，应将该目标置于首位，以防止出现不符合机架均衡的分配。
  - `'REPLICA_DISTRIBUTION'`：生成副本迁移任务，以确保每个 TabletServer 上的副本数量接近均衡。
  - `'LEADER_DISTRIBUTION'`：生成主副本角色切换和主副本迁移任务，以确保每个 TabletServer 上的主副本数量接近均衡。

**返回值：** 包含单个元素的数组，该元素为重均衡 ID（例如 `'rebalance-12345'`），可用于跟踪或取消重均衡操作。

**重要说明：**

- 可以按优先级顺序指定多个目标。系统将按指定顺序尝试达成这些目标。
- 当需要机架感知时，请将 `RACK_AWARE` 放在第一个目标位置，以确保后续目标遵循机架约束。
- 重均衡操作在后台异步运行。请使用返回的重均衡 ID 监控进度。
- 重均衡操作会遵循通过 `add_server_tag` 和 `add_server_tag_by_rack` 设置的服务端标签。例如，标记为 `PERMANENT_OFFLINE` 的服务端上的分桶将被迁出。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Trigger rebalance with rack-aware goal (recommended for multi-rack deployments)
CALL sys.rebalance('RACK_AWARE,REPLICA_DISTRIBUTION');

-- Trigger rebalance with replica distribution goal only
CALL sys.rebalance('REPLICA_DISTRIBUTION');

-- Trigger rebalance with multiple goals in priority order
CALL sys.rebalance('RACK_AWARE,REPLICA_DISTRIBUTION,LEADER_DISTRIBUTION');
```

### list_rebalance

查询重均衡操作的进度和状态。该存储过程允许您监控正在进行或已完成的重均衡操作，跟踪其进度并查看有关分桶迁移的详细信息。

**语法：**

```sql
-- List the most recent rebalance progress
CALL [catalog_name.]sys.list_rebalance()

-- List a specific rebalance progress by ID
CALL [catalog_name.]sys.list_rebalance(
  rebalanceId => 'STRING'
)
```

**参数：**

- `rebalanceId`（可选）：要查询的重均衡 ID。如果省略，则返回最近一次重均衡操作的进度。重均衡 ID 在调用 `rebalance` 存储过程时返回。

**返回值：** 字符串数组，包含：

- Rebalance ID：重均衡操作的唯一标识符
- Rebalance total status：重均衡的总体状态。可能的值包括：
  - `NOT_STARTED`：重均衡已创建但尚未开始
  - `REBALANCING`：重均衡正在进行中
  - `COMPLETED`：重均衡已成功完成
  - `FAILED`：重均衡失败
  - `CANCELED`：重均衡已被取消
- Rebalance progress：完成百分比（例如 `75.5%`）
- Rebalance detail progress for bucket：每个正在迁移的分桶的详细进度信息

如果未找到重均衡记录，则返回空行。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- List the most recent rebalance progress
CALL sys.list_rebalance();

-- List a specific rebalance progress by ID
CALL sys.list_rebalance('rebalance-12345');
```

### cancel_rebalance

取消正在进行的重均衡操作。当因运维需求或意外问题需要停止分桶重新分布时，可使用该存储过程终止进行中的重均衡。

**语法：**

```sql
-- Cancel the most recent rebalance operation
CALL [catalog_name.]sys.cancel_rebalance()

-- Cancel a specific rebalance operation by ID
CALL [catalog_name.]sys.cancel_rebalance(
  rebalanceId => 'STRING'
)
```

**参数：**

- `rebalanceId`（可选）：要取消的重均衡 ID。如果省略，则取消最近一次重均衡操作。重均衡 ID 在调用 `rebalance` 存储过程时返回。

**返回值：** 如果操作成功完成，返回包含单个元素 `'success'` 的数组。

**重要说明：**

- 仅可取消处于 `NOT_STARTED` 或 `REBALANCING` 状态的重均衡操作。
- 取消重均衡会停止分桶迁移，但已完成的分桶迁移不会回滚。
- 取消后，重均衡状态将变为 `CANCELED`。
- 您可以调用 `list_rebalance` 查看状态以确认取消结果。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Cancel the most recent rebalance operation
CALL sys.cancel_rebalance();

-- Cancel a specific rebalance operation by ID
CALL sys.cancel_rebalance('rebalance-12345');
```

## 分区存储过程

Fluss 提供了用于查看分区表分区级元数据的存储过程。

### list_partition_infos

列出分区表中每个分区的分区 ID、分区名称和分桶数。

对于分区表，`ALTER TABLE ... SET ('bucket.num' = N)` 仅更改新创建分区的分桶数；现有分区保持其原始分桶数。`SHOW CREATE TABLE` 显示的表级 `'bucket.num'` 仅是新分区的默认值，因此可使用此存储过程查看每个分区的实际分桶数。

**语法：**

```sql
-- List the partition id, partition name and bucket count of each partition
CALL [catalog_name.]sys.list_partition_infos(
  db => 'STRING',
  table_name => 'STRING'
)
```

**参数：**

- `db`（必需）：表所在的数据库名称。
- `table_name`（必需）：表名。

**返回值：** 每个分区返回一行，包含：

- `partition_id`：该分区在集群中的唯一标识符。
- `partition_name`：分区名称，例如按天分区时的 `2024-01`。
- `bucket_count`：该分区的分桶数。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- List the partitions of my_db.orders with their bucket counts
CALL sys.list_partition_infos('my_db', 'orders');
```

在对初始分桶数为 4 的表执行 `ALTER TABLE my_db.orders SET ('bucket.num' = '8')` 后的示例输出：

```sql
+I[1001, 2024-01, 4]
+I[1002, 2024-02, 4]
+I[1003, 2024-03, 8]
```

## KV Snapshot 租约（kv snapshot lease）

Fluss 提供了用于管理 KV Snapshot 租约的存储过程，允许您释放已租用的 KV Snapshot。

### drop_kv_snapshot_lease

释放指定 `leaseId` 下租用的 KV Snapshot。这通常用于处理租约残留场景：在作业异常终止（例如崩溃或强制取消）后，已注册的租约可能无法自动释放，需要手动清理。

**语法：**

```sql
CALL [catalog_name.]sys.drop_kv_snapshot_lease(
  leaseId => 'STRING'
)
```

**参数：**

- `leaseId`（必需）：要释放的 KV Snapshot 租约标识符。应与获取 KV Snapshot 时使用的租约 ID 一致。

**返回值：** 如果操作成功完成，返回包含单个元素 `'success'` 的数组。

**示例：**

**Flink SQL**

```sql
-- Use the Fluss catalog (replace 'fluss_catalog' with your catalog name if different)
USE fluss_catalog;

-- Drop KV snapshots leased under the given leaseId
CALL sys.drop_kv_snapshot_lease('test-lease-id');
```
