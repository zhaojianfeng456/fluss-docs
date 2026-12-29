<!-- Source: https://fluss.apache.org/docs/maintenance/operations/rebalance/ -->

# 集群重均衡（Rebalance）

## 概述

Fluss 提供集群重均衡能力，可根据负载和集群拓扑变化在 TabletServer 之间重新分配分桶（bucket）。重均衡有助于保持最优的资源利用率，并确保整个集群的负载均衡分布。

重均衡主要应用于以下场景：

- **缩容（Scaling Down）**：将现有 TabletServer 从集群中下线
- **扩容（Scaling Up）**：向集群中添加新的 TabletServer
- **负载均衡（Load Balancing）**：针对 TabletServer 之间的负载不均进行日常调整

## 何时触发重均衡

在以下情况下，应考虑触发重均衡操作：

1. **服务器下线（Server Decommissioning）**：永久从集群中移除某台 TabletServer 之前
2. **服务器维护（Server Maintenance）**：因升级或维护需要临时将某台 TabletServer 下线之前
3. **集群扩容（Cluster Expansion）**：添加新的 TabletServer 后，将负载分布到新节点上
4. **负载不均（Load Imbalance）**：监控显示各 TabletServer 之间的副本或 Leader 分布不均时

## 重均衡工作流

典型的重均衡工作流包含以下步骤：

### 1. 标记服务器（可选但推荐）

在执行重均衡之前，为需要特殊处理的 TabletServer 打上标签：

```java
import org.apache.fluss.cluster.rebalance.ServerTag;

// 标记服务器用于永久下线
admin.addServerTag(Collections.singletonList(0), ServerTag.PERMANENT_OFFLINE).get();

// 标记服务器用于临时维护
admin.addServerTag(Arrays.asList(1, 2), ServerTag.TEMPORARY_OFFLINE).get();
```

服务器标签有助于重均衡算法做出合理决策：

- **PERMANENT_OFFLINE**：这些服务器上的所有分桶都会被迁出
- **TEMPORARY_OFFLINE**：分桶可能会被临时迁出，并在维护完成后有机会迁回

### 2. 触发重均衡

使用指定的优化目标发起重均衡操作：

```java
import org.apache.fluss.cluster.rebalance.GoalType;

// 使用机架感知和副本分布目标触发重均衡（多机架部署推荐）
List<GoalType> goals = Arrays.asList(
    GoalType.RACK_AWARE,
    GoalType.REPLICA_DISTRIBUTION
);
String rebalanceId = admin.rebalance(goals).get();
System.out.println("Rebalance started with ID: " + rebalanceId);

// 按优先级顺序指定多个目标触发重均衡
List<GoalType> multipleGoals = Arrays.asList(
    GoalType.RACK_AWARE,
    GoalType.REPLICA_DISTRIBUTION,
    GoalType.LEADER_DISTRIBUTION
);
String rebalanceId = admin.rebalance(multipleGoals).get();
```

可用的重均衡目标：

- **RACK_AWARE**：确保同一分桶的副本分布在不同的机架上。该目标对多机架部署的高可用性至关重要，可防止单个机架整体故障时发生数据丢失。
- **REPLICA_DISTRIBUTION**：确保每台 TabletServer 上的副本数量接近均衡。
- **LEADER_DISTRIBUTION**：确保每台 TabletServer 上的 Leader 副本数量接近均衡。

> [!TIP]
>
> 目标会按指定的顺序依次处理。使用 `RACK_AWARE` 时，请始终将其放在第一位，以确保后续目标（如 `REPLICA_DISTRIBUTION`）遵循机架约束。如果 `RACK_AWARE` 不是第一个目标，副本迁移可能会违反机架感知要求。

### 3. 监控进度

使用返回的重均衡 ID 跟踪重均衡操作进度：

```java
import org.apache.fluss.cluster.rebalance.RebalanceProgress;
import org.apache.fluss.cluster.rebalance.RebalanceStatus;

// 查询指定重均衡任务的进度
Optional<RebalanceProgress> progress = admin.listRebalanceProgress(rebalanceId).get();

if (progress.isPresent()) {
    RebalanceProgress p = progress.get();
    System.out.println("Rebalance ID: " + p.rebalanceId());
    System.out.println("Status: " + p.status());
    System.out.println("Progress: " + (p.progress() * 100) + "%");
    
    // 检查重均衡是否完成
    if (p.status() == RebalanceStatus.COMPLETED) {
        System.out.println("Rebalance completed successfully!");
    }
}

// 查询最近一次重均衡任务的进度（不传 rebalanceId）
Optional<RebalanceProgress> latestProgress = admin.listRebalanceProgress(null).get();
```

重均衡状态说明：

- **NOT_STARTED**：重均衡任务已创建但尚未开始
- **REBALANCING**：重均衡正在进行中
- **COMPLETED**：重均衡已成功完成
- **FAILED**：重均衡执行失败
- **CANCELED**：重均衡已被取消
- **TIMEOUT**：重均衡任务超时（例如 ISR 未能在超时时间内收敛）

### 4. 取消重均衡（如有需要）

如有必要，可以取消正在进行的重均衡操作：

```java
// 取消指定的重均衡任务
admin.cancelRebalance(rebalanceId).get();

// 取消最近一次重均衡任务
admin.cancelRebalance(null).get();
```

**注意事项：**

- 仅处于 `NOT_STARTED` 或 `REBALANCING` 状态的重均衡操作可以被取消
- 已完成的分桶迁移不会被回滚
- 取消后，重均衡状态将变为 `CANCELED`

### 5. 移除服务器标签（完成后）

重均衡完成且维护结束后，移除服务器标签以恢复正常运行：

```java
// 为重新上线的服务器移除标签
admin.removeServerTag(Arrays.asList(1, 2), ServerTag.TEMPORARY_OFFLINE).get();
```

## 使用 Java 客户端

以下完整示例演示了如何使用 Java 客户端执行重均衡工作流：

```java
import org.apache.fluss.client.admin.Admin;
import org.apache.fluss.cluster.rebalance.GoalType;
import org.apache.fluss.cluster.rebalance.RebalanceProgress;
import org.apache.fluss.cluster.rebalance.RebalanceStatus;
import org.apache.fluss.cluster.rebalance.ServerTag;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

public class RebalanceExample {
    public static void main(String[] args) throws Exception {
        Admin admin = // ... 创建 admin 客户端
        
        try {
            // 步骤 1：标记待下线服务器
            System.out.println("Tagging server 0 for permanent offline...");
            admin.addServerTag(Collections.singletonList(0), ServerTag.PERMANENT_OFFLINE).get();
            
            // 步骤 2：触发重均衡
            System.out.println("Triggering rebalance...");
            List<GoalType> goals = Arrays.asList(
                GoalType.RACK_AWARE,
                GoalType.REPLICA_DISTRIBUTION,
                GoalType.LEADER_DISTRIBUTION
            );
            String rebalanceId = admin.rebalance(goals).get();
            System.out.println("Rebalance started with ID: " + rebalanceId);
            
            // 步骤 3：监控进度
            boolean isComplete = false;
            while (!isComplete) {
                Thread.sleep(5000); // 每 5 秒轮询一次
                
                Optional<RebalanceProgress> progress = admin.listRebalanceProgress(rebalanceId).get();
                if (progress.isPresent()) {
                    RebalanceProgress p = progress.get();
                    System.out.printf("Status: %s, Progress: %.2f%%\n", 
                        p.status(), p.progress() * 100);
                    
                    if (RebalanceStatus.FINAL_STATUSES.contains(p.status())) {
                        isComplete = true;
                        System.out.println("Rebalance finished with status: " + p.status());
                    }
                }
            }
            
            // 步骤 4：验证完成状态
            Optional<RebalanceProgress> finalProgress = admin.listRebalanceProgress(rebalanceId).get();
            if (finalProgress.isPresent() && 
                finalProgress.get().status() == RebalanceStatus.COMPLETED) {
                System.out.println("Rebalance completed successfully!");
            }
            
        } catch (Exception e) {
            System.err.println("Rebalance failed: " + e.getMessage());
            // 出错时可选取消重均衡
            // admin.cancelRebalance(rebalanceId).get();
        } finally {
            admin.close();
        }
    }
}
```

## 使用 Flink 存储过程

针对重均衡操作，Fluss 提供了便捷的 Flink 存储过程，可直接从 Flink SQL 调用。以下存储过程的详细文档请参阅[重均衡存储过程](https://fluss.apache.org/docs/next/engine-flink/procedures/#rebalance-procedures)：

- **add_server_tag**：重均衡前标记服务器
- **remove_server_tag**：重均衡后移除标签
- **rebalance**：触发重均衡操作
- **list_rebalance**：监控重均衡进度
- **cancel_rebalance**：取消正在进行的重均衡

Flink SQL 示例：

```sql
-- 标记服务器用于永久下线
CALL sys.add_server_tag('0', 'PERMANENT_OFFLINE');

-- 使用机架感知目标触发重均衡（推荐）
CALL sys.rebalance('RACK_AWARE,REPLICA_DISTRIBUTION,LEADER_DISTRIBUTION');

-- 监控进度
CALL sys.list_rebalance();

-- 如有需要则取消
CALL sys.cancel_rebalance();
```

## 最佳实践

### 机架感知的目标排序

当集群为了高可用而跨多个机架部署时，请始终将 `RACK_AWARE` 放在重均衡请求的**第一个**目标位置。这可以确保：

1. 重均衡算法首先满足机架分布约束
2. 后续目标（如 `REPLICA_DISTRIBUTION` 和 `LEADER_DISTRIBUTION`）仅考虑保持机架感知的迁移方案
3. 不会出现同一分桶的多个副本落在同一个机架上的情况

**多机架部署推荐的目标顺序：**

```java
List<GoalType> goals = Arrays.asList(
    GoalType.RACK_AWARE,           // 第一：确保机架分布
    GoalType.REPLICA_DISTRIBUTION, // 第二：均衡副本数量
    GoalType.LEADER_DISTRIBUTION   // 第三：均衡 Leader 数量
);
```

**Flink SQL 示例：**

```sql
-- 正确：将 RACK_AWARE 放在首位以确保机架均衡分配
CALL sys.rebalance('RACK_AWARE,REPLICA_DISTRIBUTION,LEADER_DISTRIBUTION');

-- 错误：可能产生非机架均衡的分配结果
-- CALL sys.rebalance('REPLICA_DISTRIBUTION,RACK_AWARE');  -- 请勿这样使用！
```

> [!WARNING]
>
> 如果未将 `RACK_AWARE` 放在首位，前面目标生成的副本迁移可能会违反机架感知约束。`RACK_AWARE` 目标仅校验并约束迁移操作，不会撤销先前目标已经生成的迁移。

### 通用最佳实践

1. **提前规划**：在触发重均衡前合理标记服务器，以引导算法决策
2. **监控进度**：定期检查重均衡状态，确保操作顺利进行
3. **避开高峰期**：尽量在业务低峰期安排重均衡操作，以减少对业务的影响
4. **单任务限制**：Fluss 集群同一时间仅支持运行一个活跃的重均衡任务
5. **先备份**：在生产环境中执行重大拓扑变更前，请确保数据已做好备份
6. **目标优先级**：按优先级排列重均衡目标，系统会按顺序尝试达成这些目标
7. **服务器标签**：维护场景下使用 `TEMPORARY_OFFLINE`，以便维护完成后分桶可以迁回
8. **机架感知优先**：多机架部署中，始终将 `RACK_AWARE` 作为第一个目标

## 故障排查

### 重均衡启动失败

如果重均衡无法启动：

- 检查是否已有另一个重均衡任务正在进行中
- 确认所有 TabletServer 均健康且网络可达
- 确认指定的服务器 ID 在集群中存在

### 重均衡耗时过长

如果重均衡耗时超出预期：

- 检查 TabletServer 之间的网络带宽
- 检查 TabletServer 的磁盘 I/O 性能
- 监控集群负载与资源利用率
- 考虑取消任务并减少目标数量后重试

### 重均衡卡在 REBALANCING 状态

如果重均衡似乎卡住：

- 检查 TabletServer 日志中是否存在错误
- 验证服务器之间的网络连通性
- 使用 `list_rebalance` 查看详细的分桶迁移进度
- 如有必要，取消并重新启动重均衡操作
