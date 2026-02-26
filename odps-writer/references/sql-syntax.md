# MaxCompute SQL 语法参考

官方文档：https://help.aliyun.com/zh/maxcompute/user-guide/ddl-sql-1/

## 目录

1. [DDL - 建表语句](#ddl---建表语句)
2. [DDL - 修改表](#ddl---修改表)
3. [DDL - 删除表](#ddl---删除表)
4. [DML - SELECT 查询](#dml---select-查询)
5. [DML - INSERT 插入数据](#dml---insert-插入数据)
6. [DML - 动态分区](#dml---动态分区)
7. [集合操作](#集合操作)
8. [JOIN 操作](#join-操作)
9. [子查询与 CTE](#子查询与-cte)
10. [GROUPING SETS 多维聚合](#grouping-sets-多维聚合)

---

## DDL - 建表语句

### 创建内部表

```sql
CREATE [OR REPLACE] TABLE [IF NOT EXISTS] table_name (
    col_name data_type [NOT NULL] [DEFAULT default_value] [COMMENT 'col_comment'],
    col_name2 data_type ...
)
[COMMENT 'table_comment']
[PARTITIONED BY (pt_col data_type [COMMENT 'pt_comment'], ...)]
[LIFECYCLE days];
```

### 复制表结构

```sql
-- 只复制结构不复制数据
CREATE TABLE new_table LIKE existing_table;
```

### 通过查询建表 (CTAS)

```sql
CREATE TABLE new_table [LIFECYCLE days] AS
SELECT col1, col2 FROM existing_table WHERE condition;
```

### 创建分区表

```sql
CREATE TABLE IF NOT EXISTS sale_detail (
    shop_name     STRING,
    customer_id   STRING,
    total_price   DOUBLE
)
PARTITIONED BY (sale_date STRING, region STRING)
LIFECYCLE 365;
```

### 创建聚簇表

```sql
-- Hash 聚簇表
CREATE TABLE clustered_table (
    id BIGINT,
    name STRING,
    amount DOUBLE
)
CLUSTERED BY (id) SORTED BY (name ASC) INTO 1024 BUCKETS;

-- Range 聚簇表
CREATE TABLE range_clustered_table (
    id BIGINT,
    name STRING
)
RANGE CLUSTERED BY (id) SORTED BY (id) INTO 1024 BUCKETS;
```

### 创建 Transactional 表（Delta Table）

```sql
CREATE TABLE IF NOT EXISTS dt_table (
    pk BIGINT NOT NULL PRIMARY KEY,
    val BIGINT NOT NULL,
    name STRING
)
PARTITIONED BY (ds STRING)
TBLPROPERTIES ("transactional"="true");
```

### 创建外部表（访问 OSS 数据）

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS oss_table (
    col1 STRING,
    col2 BIGINT
)
STORED AS PARQUET
LOCATION 'oss://bucket_name/path/';
```

### LIFECYCLE 生命周期

表的生命周期以天为单位，从最后一次修改日期算起。到期后自动回收。

---

## DDL - 修改表

### 添加分区

```sql
ALTER TABLE table_name ADD [IF NOT EXISTS]
    PARTITION (ds='20250101')
    PARTITION (ds='20250102');
```

### 删除分区

```sql
ALTER TABLE table_name DROP [IF EXISTS] PARTITION (ds='20250101');
```

### 添加列

```sql
ALTER TABLE table_name ADD COLUMNS (
    new_col1 STRING COMMENT '新列1',
    new_col2 BIGINT COMMENT '新列2'
);
```

### 修改表注释

```sql
ALTER TABLE table_name SET COMMENT '新的表注释';
```

### 重命名表

```sql
ALTER TABLE old_name RENAME TO new_name;
```

### 修改表的生命周期

```sql
ALTER TABLE table_name SET LIFECYCLE 180;
```

### 修改列名/类型

```sql
ALTER TABLE table_name CHANGE COLUMN old_col_name new_col_name new_data_type COMMENT '注释';
```

---

## DDL - 删除表

```sql
DROP TABLE [IF EXISTS] table_name;
```

### 清空表数据（保留表结构）

```sql
TRUNCATE TABLE table_name;
```

---

## DML - SELECT 查询

### 基本语法

```sql
SELECT [ALL | DISTINCT] col1, col2, ...
FROM table_name
[WHERE condition]
[GROUP BY col1, col2, ...]
[HAVING condition]
[ORDER BY col [ASC|DESC]]
[LIMIT number];
```

### 查询分区表（必须指定分区或开启全表扫描）

```sql
-- 方式一：WHERE 条件指定分区
SELECT * FROM table_name WHERE ds = '20250101';

-- 方式二：开启全表扫描（仅当前 Session 有效）
SET odps.sql.allow.fullscan=true;
SELECT * FROM table_name;
```

### LIMIT 与 ORDER BY

```sql
-- ORDER BY 全局排序（结果在单个 Reduce 中排序，数据量大时慎用）
SELECT * FROM table_name ORDER BY col1 DESC LIMIT 100;

-- DISTRIBUTE BY + SORT BY（分组内排序，性能更好）
SELECT * FROM table_name DISTRIBUTE BY col1 SORT BY col2 DESC;

-- CLUSTER BY（等同于 DISTRIBUTE BY col SORT BY col）
SELECT * FROM table_name CLUSTER BY col1;
```

### Lateral View（配合 UDTF 展开数据）

```sql
SELECT a.user_id, t.item
FROM user_items a
LATERAL VIEW EXPLODE(SPLIT(a.item_list, ',')) t AS item;
```

---

## DML - INSERT 插入数据

### INSERT INTO（追加数据）

```sql
-- 基本用法
INSERT INTO table_name (col1, col2)
SELECT col1, col2 FROM source_table;

-- 插入常量值
INSERT INTO table_name (col1, col2, col3) VALUES
    ('value1', 100, 3.14),
    ('value2', 200, 6.28);
```

### INSERT OVERWRITE（覆写数据，注意必须加 TABLE）

```sql
INSERT OVERWRITE TABLE table_name PARTITION (ds='20250101')
SELECT col1, col2, col3
FROM source_table
WHERE ds = '20250101';
```

### 多路输出（一次读取多次写入）

```sql
FROM source_table
INSERT OVERWRITE TABLE target1 PARTITION (ds='20250101')
SELECT col1, col2 WHERE type = 'A'
INSERT OVERWRITE TABLE target2 PARTITION (ds='20250101')
SELECT col1, col3 WHERE type = 'B';
```

### 关键注意事项

- `INSERT OVERWRITE` 必须写 `INSERT OVERWRITE TABLE table_name`
- 静态分区 INSERT 时，分区列不能出现在 SELECT 子句中
- PARTITION 的值只能是常量，不能使用函数
- 列的映射依据 SELECT 的顺序，而非列名

---

## DML - 动态分区

动态分区根据 SELECT 结果中对应字段的值自动创建分区。

```sql
-- 动态分区写入：分区列需出现在 SELECT 的最后
INSERT OVERWRITE TABLE target_table PARTITION (ds, region)
SELECT
    col1,
    col2,
    ds,
    region
FROM source_table;

-- 混合分区（部分静态 + 部分动态）
INSERT OVERWRITE TABLE target_table PARTITION (ds='20250101', region)
SELECT
    col1,
    col2,
    region
FROM source_table
WHERE ds = '20250101';
```

---

## 集合操作

```sql
-- 并集（去重）
SELECT * FROM table_a
UNION
SELECT * FROM table_b;

-- 并集（不去重）
SELECT * FROM table_a
UNION ALL
SELECT * FROM table_b;

-- 交集
SELECT * FROM table_a
INTERSECT
SELECT * FROM table_b;

-- 差集
SELECT * FROM table_a
EXCEPT
SELECT * FROM table_b;
```

---

## JOIN 操作

### 支持的 JOIN 类型

```sql
-- INNER JOIN
SELECT a.*, b.* FROM table_a a JOIN table_b b ON a.id = b.id;

-- LEFT OUTER JOIN
SELECT a.*, b.* FROM table_a a LEFT JOIN table_b b ON a.id = b.id;

-- RIGHT OUTER JOIN
SELECT a.*, b.* FROM table_a a RIGHT JOIN table_b b ON a.id = b.id;

-- FULL OUTER JOIN
SELECT a.*, b.* FROM table_a a FULL JOIN table_b b ON a.id = b.id;

-- CROSS JOIN（笛卡尔积）
SELECT a.*, b.* FROM table_a a CROSS JOIN table_b b;

-- LEFT SEMI JOIN（存在性判断，只返回左表中匹配的行）
SELECT a.* FROM table_a a LEFT SEMI JOIN table_b b ON a.id = b.id;

-- LEFT ANTI JOIN（不存在性判断，只返回左表中不匹配的行）
SELECT a.* FROM table_a a LEFT ANTI JOIN table_b b ON a.id = b.id;
```

### MAPJOIN 优化（小表 JOIN 大表）

```sql
-- 使用 MAPJOIN hint，将小表加载到内存
SELECT /*+ MAPJOIN(b) */
    a.user_id,
    a.amount,
    b.user_name
FROM big_table a
JOIN small_table b ON a.user_id = b.user_id;
```

MAPJOIN 限制：
- LEFT JOIN 时，小表只能是右表
- RIGHT JOIN 时，小表只能是左表
- MAPJOIN 中小表总大小不超过 512 MB（可配置）

### SKEWJOIN 优化（数据倾斜）

```sql
SELECT /*+ SKEWJOIN(a) */
    a.*, b.*
FROM skewed_table a
JOIN normal_table b ON a.key = b.key;
```

---

## 子查询与 CTE

### 子查询

```sql
-- WHERE 中的子查询
SELECT * FROM orders
WHERE user_id IN (SELECT user_id FROM vip_users);

-- FROM 中的子查询
SELECT t.user_id, t.total
FROM (
    SELECT user_id, SUM(amount) AS total
    FROM orders
    GROUP BY user_id
) t
WHERE t.total > 1000;
```

### CTE（WITH AS，公用表表达式）

```sql
WITH
user_orders AS (
    SELECT user_id, COUNT(*) AS order_cnt, SUM(amount) AS total_amount
    FROM orders
    WHERE ds = '20250101'
    GROUP BY user_id
),
vip_users AS (
    SELECT user_id, user_name
    FROM users
    WHERE vip_level >= 3
)
SELECT
    v.user_id,
    v.user_name,
    o.order_cnt,
    o.total_amount
FROM vip_users v
JOIN user_orders o ON v.user_id = o.user_id
ORDER BY o.total_amount DESC
LIMIT 100;
```

---

## GROUPING SETS 多维聚合

```sql
-- GROUPING SETS
SELECT
    region,
    category,
    SUM(amount) AS total_amount
FROM sales
GROUP BY GROUPING SETS (
    (region, category),
    (region),
    (category),
    ()
);

-- 等效的 CUBE 写法
SELECT region, category, SUM(amount) AS total_amount
FROM sales
GROUP BY CUBE (region, category);

-- 等效的 ROLLUP 写法
SELECT region, category, SUM(amount) AS total_amount
FROM sales
GROUP BY ROLLUP (region, category);
```

---

## 数据类型速查

### 基本类型（2.0 版本）

| 类型 | 说明 | 示例 |
|------|------|------|
| TINYINT | 1字节整数 | 1Y |
| SMALLINT | 2字节整数 | 100S |
| INT | 4字节整数 | 1000 |
| BIGINT | 8字节整数 | 100000L |
| FLOAT | 4字节浮点 | 3.14 |
| DOUBLE | 8字节浮点 | 3.14159 |
| DECIMAL(p,s) | 精确小数 | DECIMAL(38,18) |
| STRING | 字符串(最大8MB) | 'hello' |
| VARCHAR(n) | 变长字符串 | VARCHAR(255) |
| BOOLEAN | 布尔值 | TRUE/FALSE |
| DATE | 日期 | DATE '2025-01-01' |
| DATETIME | 日期时间 | DATETIME '2025-01-01 00:00:00' |
| TIMESTAMP | 时间戳 | TIMESTAMP '2025-01-01 00:00:00.000' |
| BINARY | 二进制 | -- |

### 复杂类型

| 类型 | 说明 | 示例 |
|------|------|------|
| ARRAY\<T\> | 数组 | ARRAY('a','b','c') |
| MAP\<K,V\> | 键值对 | MAP('key1','val1','key2','val2') |
| STRUCT\<f:T,...\> | 结构体 | NAMED_STRUCT('name','Alice','age',30) |

### 类型版本开关

使用 2.0 数据类型（包含 TINYINT、SMALLINT、INT、FLOAT、VARCHAR、TIMESTAMP、BINARY）：
```sql
SET odps.sql.type.system.odps2=true;
```
