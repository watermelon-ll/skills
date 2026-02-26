# MaxCompute UDF 开发指南

官方文档：https://help.aliyun.com/zh/maxcompute/user-guide/java-udfs

## 目录

1. [UDF 类型概述](#udf-类型概述)
2. [Java UDF 开发](#java-udf-开发)
3. [Java UDAF 开发](#java-udaf-开发)
4. [Java UDTF 开发](#java-udtf-开发)
5. [Python UDF 开发](#python-udf-开发)
6. [数据类型映射](#数据类型映射)
7. [注册与调用](#注册与调用)

---

## UDF 类型概述

| 类型 | 说明 | 输入输出关系 | 典型场景 |
|------|------|------------|---------|
| UDF | 标量函数 | 一行输入 → 一个输出值 | 字段转换、数据清洗 |
| UDAF | 聚合函数 | 多行输入 → 一个输出值 | 自定义聚合逻辑 |
| UDTF | 表值函数 | 一行输入 → 多行多列输出 | 数据展开、一行拆多行 |

---

## Java UDF 开发

### Maven 依赖

```xml
<dependency>
    <groupId>com.aliyun.odps</groupId>
    <artifactId>odps-sdk-udf</artifactId>
    <version>0.48.0-public</version>
    <scope>provided</scope>
</dependency>
```

### 代码结构

```java
package com.example.udf;

import com.aliyun.odps.udf.UDF;

public class MyFunction extends UDF {

    // 可选：初始化方法，在 evaluate 前调用一次
    public void setup(ExecutionContext ctx) throws UDFException {
        // 初始化资源
    }

    // 必须：核心逻辑，可以重载多个 evaluate 方法
    public String evaluate(String input) {
        if (input == null) {
            return null;
        }
        return input.toLowerCase();
    }

    // 可选：清理方法，在 evaluate 结束后调用
    public void close() throws UDFException {
        // 释放资源
    }
}
```

### 关键规则

- 继承 `com.aliyun.odps.udf.UDF` 类
- 实现一个或多个 `public evaluate()` 方法（非静态）
- 输入参数和返回值的数据类型首字母必须大写（使用包装类型，如 `String`、`Long`，不能用 `int`、`long`）
- NULL 值通过 Java 的 null 表示，Java Primitive Type 无法表示 NULL
- 可以重载多个 evaluate 方法，MaxCompute 根据调用参数类型自动匹配

### 示例：字符串截取函数

```java
package com.example.udf;

import com.aliyun.odps.udf.UDF;

public class SubStringUDF extends UDF {

    public String evaluate(String s, Long start, Long end) {
        if (s == null || start == null || end == null) {
            return null;
        }
        int st = start.intValue();
        int en = Math.min(end.intValue(), s.length());
        if (st < 0 || st >= s.length() || st >= en) {
            return null;
        }
        return s.substring(st, en);
    }

    public String evaluate(String s, Long start) {
        if (s == null || start == null) {
            return null;
        }
        int st = start.intValue();
        if (st < 0 || st >= s.length()) {
            return null;
        }
        return s.substring(st);
    }
}
```

---

## Java UDAF 开发

### 代码结构

```java
package com.example.udaf;

import com.aliyun.odps.io.LongWritable;
import com.aliyun.odps.io.Text;
import com.aliyun.odps.io.Writable;
import com.aliyun.odps.udf.Aggregator;
import com.aliyun.odps.udf.UDFException;
import com.aliyun.odps.udf.annotation.Resolve;

@Resolve("string->bigint")
public class CountNonNull extends Aggregator {

    // 创建聚合 Buffer
    @Override
    public Writable newBuffer() {
        return new LongWritable(0L);
    }

    // 遍历每一行输入数据，更新 Buffer
    @Override
    public void iterate(Writable buffer, Writable[] args) throws UDFException {
        if (args[0] != null) {
            LongWritable buf = (LongWritable) buffer;
            buf.set(buf.get() + 1);
        }
    }

    // 合并多个 Buffer（Map 端的部分聚合结果合并）
    @Override
    public void merge(Writable buffer, Writable partial) throws UDFException {
        LongWritable buf = (LongWritable) buffer;
        LongWritable par = (LongWritable) partial;
        buf.set(buf.get() + par.get());
    }

    // 输出最终结果
    @Override
    public Writable terminate(Writable buffer) throws UDFException {
        return (LongWritable) buffer;
    }
}
```

### UDAF 必须实现的方法

| 方法 | 说明 |
|------|------|
| `newBuffer()` | 创建聚合缓冲对象，用于存储中间结果 |
| `iterate(buffer, args)` | 处理每一行输入数据，将结果累积到 buffer |
| `merge(buffer, partial)` | 合并两个 buffer（分布式计算中合并部分结果） |
| `terminate(buffer)` | 从最终 buffer 中计算输出结果 |

---

## Java UDTF 开发

### 代码结构

```java
package com.example.udtf;

import com.aliyun.odps.udf.UDTF;
import com.aliyun.odps.udf.UDTFCollector;
import com.aliyun.odps.udf.annotation.Resolve;
import com.aliyun.odps.udf.UDFException;

@Resolve("string,string->string,string")
public class SplitKV extends UDTF {

    // 处理每一行输入，可以 forward 多次（输出多行）
    @Override
    public void process(Object[] args) throws UDFException {
        String input = (String) args[0];
        String delimiter = (String) args[1];

        if (input == null || delimiter == null) {
            return;
        }

        String[] pairs = input.split(delimiter);
        for (String pair : pairs) {
            String[] kv = pair.split("=");
            if (kv.length == 2) {
                // 输出一行
                forward(kv[0], kv[1]);
            }
        }
    }

    @Override
    public void close() throws UDFException {
        // 清理资源
    }
}
```

### UDTF 在 SQL 中的调用方式

```sql
-- 使用 LATERAL VIEW 展开
SELECT a.id, t.key, t.value
FROM my_table a
LATERAL VIEW my_split_kv(a.kv_str, ';') t AS key, value;
```

### @Resolve 注解

格式：`@Resolve("input_types->output_types")`

- 输入类型用逗号分隔：`string,bigint`
- 输出类型用逗号分隔：`string,string`
- STRUCT 类型必须使用 @Resolve 注解
- `*` 表示任意长度任意类型参数
- `any` 表示任意单个类型

---

## Python UDF 开发

### Python 3 UDF 示例

```python
# udf_lower.py
from odps.udf import annotate

@annotate("string->string")
class MyLower(object):
    def evaluate(self, s):
        if s is None:
            return None
        return s.lower()
```

### Python 3 UDTF 示例

```python
# udtf_explode.py
from odps.udf import annotate
from odps.udf import BaseUDTF

@annotate("string->string")
class Exploder(BaseUDTF):
    def process(self, arg):
        if arg is None:
            return
        props = arg.split(',')
        for p in props:
            self.forward(p.strip())
```

### Python 数据类型映射

| MaxCompute | Python |
|-----------|--------|
| BIGINT | int |
| STRING | str |
| DOUBLE | float |
| BOOLEAN | bool |
| DECIMAL | decimal.Decimal |
| ARRAY | list |
| MAP | dict |

---

## 数据类型映射

### Java Type 映射

| MaxCompute Type | Java Type | Java Writable Type |
|----------------|-----------|-------------------|
| TINYINT | java.lang.Byte | ByteWritable |
| SMALLINT | java.lang.Short | ShortWritable |
| INT | java.lang.Integer | IntWritable |
| BIGINT | java.lang.Long | LongWritable |
| FLOAT | java.lang.Float | FloatWritable |
| DOUBLE | java.lang.Double | DoubleWritable |
| DECIMAL | java.math.BigDecimal | BigDecimalWritable |
| BOOLEAN | java.lang.Boolean | BooleanWritable |
| STRING | java.lang.String | Text |
| VARCHAR | com.aliyun.odps.data.Varchar | VarcharWritable |
| BINARY | com.aliyun.odps.data.Binary | BytesWritable |
| DATE | java.sql.Date | DateWritable |
| DATETIME | java.util.Date | DatetimeWritable |
| TIMESTAMP | java.sql.Timestamp | TimestampWritable |
| ARRAY | java.util.List | -- |
| MAP | java.util.Map | -- |
| STRUCT | com.aliyun.odps.data.Struct | -- |

---

## 注册与调用

### 上传 JAR 资源

```sql
-- 通过 odpscmd 上传
ADD JAR my_udf.jar;
```

### 注册函数

```sql
-- 注册 Java UDF
CREATE FUNCTION my_lower AS 'com.example.udf.Lower' USING 'my_udf.jar';

-- 注册 Python UDF
CREATE FUNCTION my_lower AS 'udf_lower.MyLower' USING 'udf_lower.py';

-- 注册时引用多个资源
CREATE FUNCTION my_func AS 'com.example.MyFunc'
USING 'my_func.jar, config.txt, lookup_table';
```

### 调用自定义函数

```sql
-- 直接调用
SELECT my_lower('HELLO WORLD');

-- 在查询中使用
SELECT user_id, my_lower(user_name) AS lower_name
FROM users
WHERE ds = '20250101';

-- 跨项目调用
SELECT other_project:my_func(col1) FROM my_table;
```

### 管理函数

```sql
-- 查看所有函数
SHOW FUNCTIONS;

-- 查看函数详情
DESC FUNCTION my_lower;

-- 删除函数
DROP FUNCTION my_lower;
```
