<!-- Source: https://fluss.apache.org/docs/table-design/merge-engines/first-row/ -->

# FirstRow 合并引擎

通过在表属性中设置 `'table.merge-engine' = 'first_row'`，用户可以为每个主键保留第一条写入的记录。该配置会生成仅包含插入（insert-only）的 Changelog，使下游 Flink 作业能够将主键表当作仅追加（append-only）的日志表处理。因此，不支持回撤（Retraction）/ Changelog 的下游转换算子——例如[窗口聚合（Window Aggregations）](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/window-agg/)和[区间连接（Interval Joins）](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/joins/#interval-joins)——都可以无缝应用。

该特性在流计算中替代日志去重场景时尤为有价值，可降低作业复杂度并提升整体效率。

> [!NOTE]
> 使用 `first_row` 合并引擎时存在以下限制：
> - 不支持 `UPDATE` 和 `DELETE` SQL 语句
> - 不支持部分列更新（Partial Update）
> - `UPDATE_BEFORE` 和 `DELETE` 类型的 Changelog 事件会被自动忽略

## 示例

**Flink SQL**

```sql
CREATE TABLE T (
    k  INT,
    v1 DOUBLE,
    v2 STRING,
    PRIMARY KEY (k) NOT ENFORCED
) WITH (
    'table.merge-engine' = 'first_row'
);

INSERT INTO T VALUES (1, 2.0, 't1');
INSERT INTO T VALUES (1, 3.0, 't2');

SELECT * FROM T WHERE k = 1;

-- 输出
-- +---+-----+------+
-- | k | v1  | v2   |
-- +---+-----+------+
-- | 1 | 2.0 | t1   |
-- +---+-----+------+
```
