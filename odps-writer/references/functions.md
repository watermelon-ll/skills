# MaxCompute 内置函数参考

官方文档：https://help.aliyun.com/zh/maxcompute/user-guide/overview-35

## 目录

1. [字符串函数](#字符串函数)
2. [日期函数](#日期函数)
3. [数学函数](#数学函数)
4. [聚合函数](#聚合函数)
5. [窗口函数](#窗口函数)
6. [条件与转换函数](#条件与转换函数)
7. [复杂类型函数](#复杂类型函数)
8. [其他常用函数](#其他常用函数)

---

## 字符串函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `CONCAT(s1, s2, ...)` | 拼接字符串 | `CONCAT('a', 'b', 'c')` → `'abc'` |
| `CONCAT_WS(sep, s1, s2, ...)` | 用分隔符拼接 | `CONCAT_WS('-', '2025', '01', '01')` → `'2025-01-01'` |
| `SUBSTR(s, start[, len])` | 截取子串（start从1开始） | `SUBSTR('hello', 2, 3)` → `'ell'` |
| `LENGTH(s)` | 字符串长度 | `LENGTH('hello')` → `5` |
| `TOLOWER(s)` | 转小写 | `TOLOWER('ABC')` → `'abc'` |
| `TOUPPER(s)` | 转大写 | `TOUPPER('abc')` → `'ABC'` |
| `TRIM(s)` | 去除两端空格 | `TRIM(' hi ')` → `'hi'` |
| `LTRIM(s)` | 去除左端空格 | `LTRIM(' hi')` → `'hi'` |
| `RTRIM(s)` | 去除右端空格 | `RTRIM('hi ')` → `'hi'` |
| `REPLACE(s, old, new)` | 替换字符串 | `REPLACE('hello', 'l', 'r')` → `'herro'` |
| `SPLIT(s, sep)` | 分割字符串，返回 ARRAY | `SPLIT('a,b,c', ',')` → `['a','b','c']` |
| `REGEXP_EXTRACT(s, pattern, idx)` | 正则提取 | `REGEXP_EXTRACT('100-200', '(\\d+)-(\\d+)', 1)` → `'100'` |
| `REGEXP_REPLACE(s, pattern, rep)` | 正则替换 | `REGEXP_REPLACE('abc123', '[0-9]', '')` → `'abc'` |
| `REGEXP_COUNT(s, pattern)` | 正则匹配次数 | `REGEXP_COUNT('abcabc', 'a')` → `2` |
| `INSTR(s, sub)` | 查找子串首次出现位置 | `INSTR('hello', 'lo')` → `4` |
| `REVERSE(s)` | 反转字符串 | `REVERSE('abc')` → `'cba'` |
| `LPAD(s, len, pad)` | 左填充 | `LPAD('5', 3, '0')` → `'005'` |
| `RPAD(s, len, pad)` | 右填充 | `RPAD('5', 3, '0')` → `'500'` |
| `SPACE(n)` | 生成n个空格 | `SPACE(3)` → `'   '` |
| `REPEAT(s, n)` | 重复字符串n次 | `REPEAT('ab', 3)` → `'ababab'` |
| `GET_JSON_OBJECT(json, path)` | 从 JSON 中提取值 | `GET_JSON_OBJECT('{"k":"v"}', '$.k')` → `'v'` |
| `JSON_TUPLE(json, k1, k2, ...)` | 提取多个 JSON 键值（UDTF） | 配合 LATERAL VIEW 使用 |
| `CHAR_MATCHCOUNT(s1, s2)` | 两字符串匹配字符数 | -- |
| `KEYVALUE(s, split1, split2, key)` | 从 KV 字符串中取值 | `KEYVALUE('a:1;b:2', ';', ':', 'b')` → `'2'` |
| `TO_JSON(expr)` | 转为 JSON 字符串 | -- |
| `NVL(expr, default)` | 空值替换 | `NVL(NULL, 'default')` → `'default'` |

---

## 日期函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `GETDATE()` | 当前时间戳 | `GETDATE()` → `2025-01-01 12:00:00` |
| `CURRENT_TIMESTAMP` | 当前时间戳 | 同 GETDATE() |
| `NOW()` | 当前时间戳 | 同 GETDATE() |
| `DATEADD(date, delta, unit)` | 日期加减 | `DATEADD(GETDATE(), 1, 'dd')` 加1天 |
| `DATEDIFF(date1, date2, unit)` | 日期差值 | `DATEDIFF('2025-01-10', '2025-01-01', 'dd')` → `9` |
| `DATEPART(date, unit)` | 提取日期字段 | `DATEPART('2025-01-15', 'mm')` → `1` |
| `DATE_FORMAT(date, fmt)` | 日期格式化 | `DATE_FORMAT('2025-01-01', 'yyyymmdd')` → `'20250101'` |
| `TO_DATE(s, fmt)` | 字符串转日期 | `TO_DATE('20250101', 'yyyymmdd')` |
| `TO_CHAR(date, fmt)` | 日期转字符串 | `TO_CHAR(GETDATE(), 'yyyymmdd')` |
| `FROM_UNIXTIME(ts)` | Unix时间戳转日期 | `FROM_UNIXTIME(1704067200)` |
| `UNIX_TIMESTAMP(date)` | 日期转Unix时间戳 | `UNIX_TIMESTAMP('2025-01-01 00:00:00')` |
| `ADD_MONTHS(date, n)` | 增加n个月 | `ADD_MONTHS('2025-01-31', 1)` |
| `LAST_DAY(date)` | 当月最后一天 | `LAST_DAY('2025-01-15')` → `'2025-01-31'` |
| `YEAR(date)` | 提取年份 | `YEAR('2025-01-01')` → `2025` |
| `MONTH(date)` | 提取月份 | `MONTH('2025-01-01')` → `1` |
| `DAY(date)` | 提取日 | `DAY('2025-01-15')` → `15` |
| `HOUR(datetime)` | 提取小时 | `HOUR('2025-01-01 13:00:00')` → `13` |
| `MINUTE(datetime)` | 提取分钟 | -- |
| `WEEKDAY(date)` | 星期几（周一=0） | `WEEKDAY('2025-01-01')` |
| `ISDATE(s, fmt)` | 判断是否为有效日期 | `ISDATE('20250101', 'yyyymmdd')` → `TRUE` |

### 日期格式化占位符

| 占位符 | 含义 | 示例 |
|--------|------|------|
| `yyyy` | 4位年 | 2025 |
| `yy` | 2位年 | 25 |
| `mm` | 2位月 | 01 |
| `dd` | 2位日 | 15 |
| `hh` | 2位时(24h) | 13 |
| `mi` | 2位分 | 30 |
| `ss` | 2位秒 | 45 |

---

## 数学函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `ABS(n)` | 绝对值 | `ABS(-5)` → `5` |
| `CEIL(n)` / `CEILING(n)` | 向上取整 | `CEIL(3.2)` → `4` |
| `FLOOR(n)` | 向下取整 | `FLOOR(3.8)` → `3` |
| `ROUND(n[, d])` | 四舍五入 | `ROUND(3.456, 2)` → `3.46` |
| `TRUNC(n[, d])` | 截断小数 | `TRUNC(3.456, 2)` → `3.45` |
| `MOD(a, b)` | 取模 | `MOD(10, 3)` → `1` |
| `POW(a, b)` / `POWER(a, b)` | 幂运算 | `POW(2, 3)` → `8` |
| `SQRT(n)` | 平方根 | `SQRT(9)` → `3` |
| `LOG(base, n)` | 对数 | `LOG(2, 8)` → `3` |
| `LN(n)` | 自然对数 | `LN(2.718)` → `~1` |
| `LOG2(n)` | 以2为底的对数 | `LOG2(8)` → `3` |
| `LOG10(n)` | 以10为底的对数 | `LOG10(100)` → `2` |
| `EXP(n)` | e的n次方 | `EXP(1)` → `2.718...` |
| `RAND([seed])` | 随机数 [0, 1) | `RAND()` |
| `GREATEST(v1, v2, ...)` | 最大值 | `GREATEST(1, 3, 2)` → `3` |
| `LEAST(v1, v2, ...)` | 最小值 | `LEAST(1, 3, 2)` → `1` |
| `SIGN(n)` | 符号函数 | `SIGN(-5)` → `-1` |
| `CONV(n, from, to)` | 进制转换 | `CONV('ff', 16, 10)` → `'255'` |
| `BIN(n)` | 转二进制字符串 | `BIN(10)` → `'1010'` |
| `HEX(n)` | 转十六进制 | `HEX(255)` → `'FF'` |

---

## 聚合函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `COUNT(*)` / `COUNT(expr)` | 计数 | `COUNT(DISTINCT user_id)` |
| `SUM(expr)` | 求和 | `SUM(amount)` |
| `AVG(expr)` | 平均值 | `AVG(score)` |
| `MAX(expr)` | 最大值 | `MAX(price)` |
| `MIN(expr)` | 最小值 | `MIN(price)` |
| `STDDEV(expr)` | 标准差 | `STDDEV(score)` |
| `STDDEV_SAMP(expr)` | 样本标准差 | -- |
| `VARIANCE(expr)` | 方差 | `VARIANCE(score)` |
| `VAR_SAMP(expr)` | 样本方差 | -- |
| `COLLECT_LIST(expr)` | 收集为数组（含重复） | `COLLECT_LIST(item)` |
| `COLLECT_SET(expr)` | 收集为数组（去重） | `COLLECT_SET(item)` |
| `WM_CONCAT(sep, expr)` | 字符串聚合 | `WM_CONCAT(',', name)` → `'a,b,c'` |
| `MEDIAN(expr)` | 中位数 | `MEDIAN(score)` |
| `PERCENTILE(expr, p)` | 百分位数（精确） | `PERCENTILE(score, 0.5)` |
| `PERCENTILE_APPROX(expr, p)` | 百分位数（近似） | `PERCENTILE_APPROX(score, 0.99)` |
| `ANY_VALUE(expr)` | 任意值（非确定性） | `ANY_VALUE(name)` |
| `APPROX_DISTINCT(expr)` | 近似去重计数 | `APPROX_DISTINCT(user_id)` |

---

## 窗口函数

### 基本语法

```sql
function_name([DISTINCT] expr, ...)
OVER (
    [PARTITION BY col1, col2, ...]
    [ORDER BY col [ASC|DESC] [NULLS {FIRST|LAST}], ...]
    [frame_clause]
)
```

### frame_clause 窗口帧

```sql
-- 行模式
ROWS BETWEEN start AND end
-- 范围模式
RANGE BETWEEN start AND end

-- start/end 可选值：
--   UNBOUNDED PRECEDING  -- 分区起始行
--   n PRECEDING           -- 前 n 行
--   CURRENT ROW           -- 当前行
--   n FOLLOWING            -- 后 n 行
--   UNBOUNDED FOLLOWING   -- 分区末尾行
```

### 排名函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `ROW_NUMBER()` | 行号（无并列） | 1, 2, 3, 4 |
| `RANK()` | 排名（有并列，跳过） | 1, 2, 2, 4 |
| `DENSE_RANK()` | 排名（有并列，不跳） | 1, 2, 2, 3 |
| `NTILE(n)` | 等分为n组 | NTILE(4) 分为4组 |
| `PERCENT_RANK()` | 百分比排名 | (rank-1)/(rows-1) |
| `CUME_DIST()` | 累积分布值 | -- |

### 偏移函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `LAG(expr, offset[, default])` | 前 offset 行的值 | `LAG(amount, 1, 0)` |
| `LEAD(expr, offset[, default])` | 后 offset 行的值 | `LEAD(amount, 1, 0)` |
| `FIRST_VALUE(expr)` | 窗口内第一个值 | `FIRST_VALUE(amount)` |
| `LAST_VALUE(expr)` | 窗口内最后一个值 | `LAST_VALUE(amount)` |
| `NTH_VALUE(expr, n)` | 窗口内第n个值 | `NTH_VALUE(amount, 2)` |

### 聚合窗口函数

所有聚合函数均可作为窗口函数使用：

```sql
SELECT
    user_id,
    amount,
    ds,
    -- 累计求和
    SUM(amount) OVER (PARTITION BY user_id ORDER BY ds ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cum_sum,
    -- 移动平均（近7天）
    AVG(amount) OVER (PARTITION BY user_id ORDER BY ds ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS avg_7d,
    -- 分组内最大值
    MAX(amount) OVER (PARTITION BY user_id) AS max_amount,
    -- 分组内计数
    COUNT(*) OVER (PARTITION BY user_id) AS total_cnt
FROM orders;
```

### 窗口函数使用限制

- 只能出现在 SELECT 子句中
- 不能嵌套窗口函数
- 不能和同级别的聚合函数一起使用（可以放在子查询中）

---

## 条件与转换函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `IF(cond, true_val, false_val)` | 条件表达式 | `IF(score>=60, '及格', '不及格')` |
| `CASE WHEN ... THEN ... ELSE ... END` | 多条件分支 | 见下方 |
| `COALESCE(v1, v2, ...)` | 返回第一个非空值 | `COALESCE(name, 'unknown')` |
| `NVL(expr, default)` | 空值替换 | `NVL(age, 0)` |
| `NULLIF(a, b)` | a=b时返回NULL | `NULLIF(a, 0)` |
| `CAST(expr AS type)` | 类型转换 | `CAST('123' AS BIGINT)` |
| `TYPEOF(expr)` | 返回表达式类型 | `TYPEOF(123)` → `'BIGINT'` |
| `DECODE(expr, v1, r1, v2, r2, ..., default)` | 值匹配 | `DECODE(status, 1, '有效', 0, '无效', '未知')` |

### CASE WHEN 示例

```sql
SELECT
    user_id,
    CASE
        WHEN age < 18 THEN '未成年'
        WHEN age < 30 THEN '青年'
        WHEN age < 50 THEN '中年'
        ELSE '老年'
    END AS age_group
FROM users;
```

---

## 复杂类型函数

### ARRAY 函数

| 函数 | 说明 |
|------|------|
| `ARRAY(v1, v2, ...)` | 创建数组 |
| `SIZE(arr)` | 数组长度 |
| `arr[index]` | 按下标取值（从0开始） |
| `ARRAY_CONTAINS(arr, val)` | 数组是否包含值 |
| `SORT_ARRAY(arr)` | 数组排序 |
| `EXPLODE(arr)` | 展开数组为多行（UDTF） |
| `POSEXPLODE(arr)` | 展开数组并返回下标（UDTF） |

### MAP 函数

| 函数 | 说明 |
|------|------|
| `MAP(k1, v1, k2, v2, ...)` | 创建 Map |
| `MAP_KEYS(map)` | 返回所有 Key 的数组 |
| `MAP_VALUES(map)` | 返回所有 Value 的数组 |
| `SIZE(map)` | Map 元素个数 |
| `map[key]` | 按 Key 取值 |
| `EXPLODE(map)` | 展开 Map 为多行 |

### STRUCT 函数

| 函数 | 说明 |
|------|------|
| `NAMED_STRUCT(n1, v1, n2, v2, ...)` | 创建命名 Struct |
| `STRUCT(v1, v2, ...)` | 创建匿名 Struct |
| `struct.field_name` | 按字段名取值 |

---

## 其他常用函数

| 函数 | 说明 | 示例 |
|------|------|------|
| `UUID()` | 生成 UUID | `UUID()` |
| `MD5(s)` | MD5 哈希 | `MD5('hello')` |
| `SHA1(s)` / `SHA(s)` | SHA1 哈希 | `SHA1('hello')` |
| `SHA2(s, bits)` | SHA2 哈希 | `SHA2('hello', 256)` |
| `CRC32(s)` | CRC32 校验值 | `CRC32('hello')` |
| `BASE64(binary)` | Base64 编码 | `BASE64(CAST('hello' AS BINARY))` |
| `UNBASE64(s)` | Base64 解码 | `UNBASE64('aGVsbG8=')` |
| `TRANS_ARRAY(n, sep, k1, k2, ...)` | 将一行转为多行（UDTF） | -- |
