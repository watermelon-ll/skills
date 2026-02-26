---
name: odps-writer
description: 使用阿里云 MaxCompute（ODPS）语法帮助用户编写 SQL 语句。当用户需要编写 SQL 查询、建表、数据插入、数据分析，或者涉及到 MaxCompute、ODPS、大数据平台上的 SQL 开发时，请使用此 Skill。即使用户没有明确提到"MaxCompute"，只要涉及到编写 SQL 语句（如 SELECT、CREATE TABLE、INSERT、窗口函数、UDF 开发等），都应该优先使用此 Skill 来确保生成的 SQL 符合 MaxCompute 语法规范。
---

# MaxCompute SQL Helper

帮助用户基于阿里云 MaxCompute（ODPS）语法编写高质量的 SQL 语句。

## 核心原则

1. **所有生成的 SQL 必须遵循 MaxCompute 语法**，而非 MySQL、Oracle 或标准 SQL 语法
2. **注意 MaxCompute 与其他 SQL 方言的关键差异**，主动避免常见错误
3. **生成的 SQL 应包含必要的注释**，帮助用户理解逻辑

## MaxCompute SQL 关键差异（与 MySQL/标准 SQL 对比）

在编写 SQL 时，牢记以下 MaxCompute 特有行为，这些是用户最容易踩坑的地方：

### INSERT 语法差异
- `INSERT OVERWRITE` 后面**必须加 TABLE 关键字**：`INSERT OVERWRITE TABLE table_name ...`
- `INSERT INTO` 可以省略 TABLE 关键字：`INSERT INTO table_name ...`
- 不支持 `INSERT INTO ... SET col=val` 语法
- 源表与目标表的列对应关系取决于 SELECT 子句中列的顺序，而非列名匹配

### 分区表
- 分区表查询时**默认禁止全表扫描**，需要 `SET odps.sql.allow.fullscan=true;` 或在 WHERE 条件中指定分区
- 静态分区 INSERT 时，分区列**不能出现在 SELECT 子句中**
- PARTITION 值只能是常量，不能使用函数表达式
- 单表最多 6 级分区，最多 60000 个分区
- 分区列支持类型：STRING、TINYINT、SMALLINT、INT、BIGINT、VARCHAR（推荐 STRING）

### 数据类型
- 使用 2.0 数据类型需开启：`SET odps.sql.type.system.odps2=true;`
- 不支持 AUTO_INCREMENT
- DECIMAL 类型精度与 MySQL 不同
- STRING 类型最大 8 MB
- 复杂类型支持：ARRAY、MAP、STRUCT

### SELECT 限制
- 屏显结果最多 10000 行，不超过 10 MB
- 窗口函数只能出现在 SELECT 子句中，不能嵌套
- 窗口函数不能和同级别的聚合函数一起使用

### DDL 差异
- 建表支持 `CREATE TABLE ... LIKE` 复制表结构
- 支持 `CREATE TABLE ... AS SELECT` (CTAS) 创建表并写入数据
- 支持聚簇表（CLUSTERED BY）和 Range 聚簇表
- 支持 Transactional 表（Delta Table）
- 不支持 CREATE INDEX

## SQL 编写工作流

根据用户需求，按以下步骤编写 SQL：

1. **理解需求**：明确用户想要实现的数据处理目标
2. **查阅参考文档**：根据需求类型，阅读对应的参考文件获取详细语法
3. **编写 SQL**：使用 MaxCompute 语法生成 SQL，附带关键注释
4. **提醒注意事项**：指出可能的性能问题或常见陷阱

## 参考文档

根据具体需求，阅读以下参考文件获取详细语法和示例：

- **DDL 与 DML 语法**（建表、插入、查询等）：阅读 `references/sql-syntax.md`
- **内置函数**（字符串、日期、聚合、窗口函数等）：阅读 `references/functions.md`
- **UDF 开发指南**（Java/Python 自定义函数）：阅读 `references/udf-guide.md`

## 常用 SQL 模板

### 创建分区表

```sql
CREATE TABLE IF NOT EXISTS db_name.table_name (
    col1 STRING COMMENT '列1说明',
    col2 BIGINT COMMENT '列2说明',
    col3 DOUBLE COMMENT '列3说明'
)
COMMENT '表说明'
PARTITIONED BY (ds STRING COMMENT '日期分区 yyyymmdd')
LIFECYCLE 90;
```

### 插入分区数据

```sql
INSERT OVERWRITE TABLE target_table PARTITION (ds='20250101')
SELECT
    col1,
    col2,
    col3
FROM source_table
WHERE ds = '20250101';
```

### 动态分区写入

```sql
INSERT OVERWRITE TABLE target_table PARTITION (ds)
SELECT
    col1,
    col2,
    col3,
    ds
FROM source_table
WHERE ds >= '20250101';
```

### 窗口函数示例

```sql
SELECT
    user_id,
    order_amount,
    ds,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY order_amount DESC) AS rn,
    SUM(order_amount) OVER (PARTITION BY user_id ORDER BY ds ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cumulative_amount
FROM order_table
WHERE ds = '20250101';
```

### 多表 JOIN

```sql
SELECT
    a.user_id,
    a.user_name,
    b.order_id,
    b.order_amount
FROM user_table a
LEFT JOIN order_table b
ON a.user_id = b.user_id
WHERE a.ds = '20250101'
  AND b.ds = '20250101';
```

## 性能优化建议

在生成 SQL 时，主动考虑以下优化点：

1. **分区裁剪**：WHERE 条件中始终包含分区列过滤，避免全表扫描
2. **MAPJOIN**：小表 JOIN 大表时使用 `/*+ MAPJOIN(small_table) */` 提示
3. **数据倾斜**：GROUP BY 或 JOIN 键分布不均匀时，考虑使用 SKEWJOIN 或加随机数打散
4. **ZORDER BY**：对于多维过滤场景，写入时使用 ZORDER BY 优化查询性能
5. **避免 SELECT ***：明确列出所需字段，减少数据读取量
6. **合理使用子查询**：复杂逻辑拆分为 CTE（WITH AS）提高可读性
