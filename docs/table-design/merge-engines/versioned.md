<!-- Source: https://fluss.apache.org/docs/table-design/merge-engines/versioned/ -->

# Versioned 合并引擎

**Versioned 合并引擎**支持基于版本号或事件时间戳执行数据更新。它确保对给定主键仅保留版本号（或事件时间戳）最大的那一行。该机制对于乱序数据的去重或合并非常有用，同时能够保证与上游数据源的最终一致性。

通过设置 `'table.merge-engine' = 'versioned'`，用户可以根据配置的版本列更新数据。只有当新写入记录的指定字段值大于或等于已存储的值时，才会执行更新；如果新写入的值小于已存储的值或为 `NULL`，则不会发生更新。

该特性在流计算中替代[去重（Deduplication）](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/deduplication/)转换算子时尤为有价值，能够简化工作流、降低复杂度并提高整体效率。

> [!NOTE]
> 使用 `versioned` 合并引擎时，请注意以下限制：
> - **不支持 `UPDATE` 和 `DELETE` 语句。**
> - **不支持部分列更新（Partial Update）。**
> - **`UPDATE_BEFORE` 和 `DELETE` 类型的 Changelog 事件会被自动忽略。**

### 版本列（Version Column）

版本列是表中用于存储数据记录版本号（或事件时间戳）的列。启用 Versioned 合并引擎时，必须使用以下属性显式指定版本列：

```sql
'table.merge-engine' = 'versioned',
'table.merge-engine.versioned.ver-column' = '<column_name>'
```

版本列支持以下数据类型：

- `INT`
- `BIGINT`
- `TIMESTAMP`
- `TIMESTAMP(p)`（带精度）
- `TIMESTAMP_LTZ`（带本地时区的时间戳）
- `TIMESTAMP_LTZ(p)`（带本地时区和精度的时间戳）

## 示例：

**Flink SQL**

```sql
CREATE TABLE VERSIONED (
    a INT NOT NULL PRIMARY KEY NOT ENFORCED,
    b STRING, 
    ts BIGINT
 ) WITH (
    'table.merge-engine' = 'versioned',
    'table.merge-engine.versioned.ver-column' = 'ts'
);

INSERT INTO VERSIONED (a, b, ts) VALUES (1, 'v1', 1000);

-- 插入 ts < 1000 的数据，不会发生更新
INSERT INTO VERSIONED (a, b, ts) VALUES (1, 'v2', 999);
SELECT * FROM VERSIONED WHERE a = 1;
-- 输出
-- +---+-----+------+
-- | a | b   | ts   |
-- +---+-----+------+
-- | 1 | v1  | 1000 |
-- +---+-----+------+

-- 插入 ts > 1000 的数据，会执行更新
INSERT INTO VERSIONED (a, b, ts) VALUES (1, 'v3', 2000);
SELECT * FROM VERSIONED WHERE a = 1;
-- 输出
-- +---+-----+------+
-- | a | b   | ts   |
-- +---+-----+------+
-- | 1 | v3  | 2000 |
-- +---+-----+------+

-- 插入 ts = null 的数据，不会发生更新
INSERT INTO VERSIONED (a, b, ts) VALUES (1, 'v4', CAST(null as BIGINT));
SELECT * FROM VERSIONED WHERE a = 1;
-- 输出
-- +---+-----+------+
-- | a | b   | ts   |
-- +---+-----+------+
-- | 1 | v3  | 2000 |
-- +---+-----+------+
```
