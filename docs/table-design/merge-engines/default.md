<!-- Source: https://fluss.apache.org/docs/table-design/merge-engines/default/ -->

# 默认合并引擎（LastRow）

## 概览

**默认合并引擎（Default Merge Engine）**表现为 LastRow 合并引擎，为给定主键保留最新写入的记录。它支持所有操作：`INSERT`、`UPDATE`、`DELETE`。此外，默认合并引擎还支持[部分列更新（Partial Update）](https://fluss.apache.org/docs/table-design/table-types/pk-table/#partial-update)，为指定的更新列保留最新值。如果在创建主键表时未在表属性中显式定义 `'table.merge-engine'` 属性，将自动应用默认合并引擎。

## 示例

**Flink SQL**

```sql
CREATE TABLE T (
    k  INT,
    v1 DOUBLE,
    v2 STRING,
    PRIMARY KEY (k) NOT ENFORCED
);

-- 插入
INSERT INTO T(k, v1, v2) VALUES (1, 1.0, 't1');
INSERT INTO T(k, v1, v2) VALUES (1, 1.0, 't2');
SELECT * FROM T WHERE k = 1;
-- 输出：
+----+-----+----+
| k  | v1  | v2 |
+----+-----+----+
| 1  | 1.0 | t2 |
+----+-----+----+

-- 更新
INSERT INTO T(k, v1, v2) VALUES (2, 2.0, 't2');
-- 切换到批模式以执行更新操作，因为 UPDATE 语句目前仅在批模式下受支持
SET execution.runtime-mode = batch;
UPDATE T SET v1 = 4.0 WHERE k = 2;
SELECT * FROM T WHERE k = 2;
 -- 输出：
+----+-----+----+
| k  | v1  | v2 |
+----+-----+----+
| 2  | 4.0 | t2 |
+----+-----+----+

-- 部分列更新
INSERT INTO T(k, v1) VALUES (3, 3.0); -- 将 v1 设为 3.0
SELECT * FROM T WHERE k = 3;
-- 输出：
+----+-----+------+
| k  | v1  | v2   |
+----+-----+------+
| 3  | 3.0 | null |
+----+-----+------+
INSERT INTO T(k, v2) VALUES (3, 't3'); -- 将 v2 设为 't3'
SELECT * FROM T WHERE k = 3;
-- 输出：
+----+-----+----+
| k  | v1  | v2 |
+----+-----+----+
| 3  | 3.0 | t3 |
+----+-----+----+
 
-- 删除
DELETE FROM T WHERE k = 2;
-- 切换回流模式
SET execution.runtime-mode = streaming;
SELECT * FROM T;
-- 输出：
+----+-----+----+
| k  | v1  | v2 |
+----+-----+----+
| 1  | 1.0 | t2 |
+----+-----+----+
| 3  | 3.0 | t3 |
+----+-----+----+
```
