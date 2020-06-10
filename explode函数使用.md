/**
 * explode(a)一般用于行转列
 * explode(a) - 将数组a的元素分成多行，或将map的元素分成多个行和列
 * 
 * lateral view一般用于多行转换
 * lateral view用于和json_tuple，parse_url_tuple，split, explode等UDTF一起使用，
 * 它能够将一行数据拆成多行数据，在此基础上可以对拆分后的数据进行聚合。
 */

-- explode将数组元素分成多行

SET hive.exec.mode.local.auto=true;

SELECT explode(array("数学","语文","英语")) str;

或者如下：这个只能spark执行

SET hive.exec.mode.local.auto=true;

WITH a AS (
SELECT array("数学","语文","英语") str
)

SELECT class
  FROM a LATERAL VIEW explode(str) as class;

或者如下：这个只能spark执行

SET hive.exec.mode.local.auto=true;

SELECT class
  FROM (
SELECT array("数学","语文","英语") str
)a LATERAL VIEW explode(str) as class;

-- explode将map对象分成多个行和列，只能spark执行

SET hive.exec.mode.local.auto=true;

WITH a AS (
SELECT str_to_map("数学=85;语文=90",';','=') str
)

SELECT class,grade
  FROM a LATERAL VIEW explode(str) as class,grade;

-- 或者如下，只能spark执行

SET hive.exec.mode.local.auto=true;

SELECT class,grade
  FROM (SELECT str_to_map("数学=85;语文=90",';','=') str) a LATERAL VIEW explode(str) as class,grade;
