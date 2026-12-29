<!-- Source: https://fluss.apache.org/docs/maintenance/observability/logging/ -->

# 日志（Logging）

所有 Fluss 进程（CoordinatorServer/TabletServer）都会创建一个日志文本文件，记录该进程中发生的各类事件信息。这些日志能够深入反映 Fluss 的内部运行状态，可用于发现问题（以 WARN/ERROR 级别消息呈现）并辅助调试排查。

Fluss 的日志系统采用 [SLF4J](http://www.slf4j.org/) 日志接口，使你无需修改 Fluss 源代码即可使用任何支持 SLF4J 的日志框架。

默认情况下，底层日志框架使用 [Log4j 2](https://logging.apache.org/log4j/2.x/index.html)。

## 配置 Log4j 2

### Log4j 2 属性文件

Fluss 发行版在 `conf` 目录中自带以下 Log4j 属性文件，当启用 Log4j 2 时会自动使用：

- `log4j-console.properties`：当 CoordinatorServer/TabletServer 在前台运行（例如在 Kubernetes 中）时使用。
- `log4j.properties`：CoordinatorServer/TabletServer 默认使用。

Log4j 会定期扫描该文件的变更，并在必要时动态调整日志行为。默认每 30 秒检查一次，由 Log4j 属性文件中的 `monitorInterval` 设置控制。

### Log4j 2 配置项

可用的[日志相关配置选项](https://fluss.apache.org/docs/maintenance/configuration/)如下：

| 配置项 | 描述 | 默认值 |
| --- | --- | --- |
| env.log.dir | 保存 Fluss 日志的目录，必须为绝对路径。 | Fluss 主目录下的 `log` 文件夹。 |
| env.log.level | 根日志记录器（Root logger）级别。 | INFO |
| env.log.max | 保留的旧日志文件的最大数量。 | 10 |
| env.stdout-err.redirect-to-file | 是否将 ERROR 级别的 Fluss 日志重定向到另一个文件。 | false |

### 与 Log4j 1 的兼容性

Fluss 自带 [Log4j API 桥接库](https://logging.apache.org/log4j/log4j-2.2/log4j-1.2-api/index.html)，使依赖 Log4j 1 类的现有应用可以继续正常工作。

如果你有自定义的 Log4j 1 属性文件或依赖 Log4j 1 的代码，请参考 Log4j 官方的[兼容性指南](https://logging.apache.org/log4j/2.x/manual/compatibility.html)和[迁移指南](https://logging.apache.org/log4j/2.x/manual/migration.html)。

## 配置 Log4j 1

要在 Fluss 中使用 [Log4j 1](https://logging.apache.org/log4j/1.2/)，必须确保：

- classpath 中不包含 `org.apache.logging.log4j:log4j-core`、`org.apache.logging.log4j:log4j-slf4j-impl` 和 `org.apache.logging.log4j:log4j-1.2-api`。
- classpath 中包含 `log4j:log4j`、`org.slf4j:slf4j-log4j12`、`org.apache.logging.log4j:log4j-to-slf4j` 和 `org.apache.logging.log4j:log4j-api`。

对于 Fluss 发行版，这意味着你需要：

- 从 `lib` 目录中移除 `log4j-core`、`log4j-slf4j-impl` 和 `log4j-1.2-api` 的 jar 包；
- 将 `log4j`、`slf4j-log4j12` 和 `log4j-to-slf4j` 的 jar 包添加到 `lib` 目录；
- 将 `conf` 目录中的所有 Log4j 属性文件替换为兼容 Log4j 1 的版本。

在 IDE 中，这意味着你需要替换 `pom` 中定义的相应依赖，并可能需要为传递依赖这些库的其他依赖项添加 exclusion 排除规则。

## 配置 Logback

要在 Fluss 中使用 [Logback](https://logback.qos.ch/)，必须确保：

- classpath 中不包含 `org.apache.logging.log4j:log4j-slf4j-impl`；
- classpath 中包含 `ch.qos.logback:logback-core` 和 `ch.qos.logback:logback-classic`。

对于 Fluss 发行版，这意味着你需要：

- 从 `lib` 目录中移除 `log4j-slf4j-impl` 的 jar 包；
- 将 `logback-core` 和 `logback-classic` 的 jar 包添加到 `lib` 目录。

> [!NOTE]
>
> Fluss 当前使用 SLF4J 1.7.x，与 Logback 1.3.0 及更高版本**不兼容**。

Fluss 发行版在 `conf` 目录中自带以下 Logback 配置文件，当启用 Logback 时会自动使用：

- `logback-console.xml`：当 CoordinatorServer/TabletServer 在前台运行（例如在 Kubernetes 中）时使用。
- `logback.xml`：CoordinatorServer/TabletServer 默认使用。

在 IDE 中，这意味着你需要替换 `pom` 中定义的相应依赖，并可能需要为传递依赖这些库的其他依赖项添加 exclusion 排除规则。
