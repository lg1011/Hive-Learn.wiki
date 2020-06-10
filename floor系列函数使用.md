/**
 * floor(x): 查找小于等于x的最大整数
 * floor_day(param) - 返回一天的时间戳粒度，param需要是一个时间戳值
 * floor_hour(param) - 返回一小时的时间戳粒度，param需要是一个时间戳值
 * floor_minute(param) - 返回一分钟时间戳粒度，param需要是一个时间戳值
 * floor_month(param) - 返回一个月的时间戳粒度，param需要是一个时间戳值
 * floor_quarter(param) - 返回四分之一粒度，param需要是一个时间戳值
 * floor_second(param) - 返回一秒钟的时间戳粒度，param需要是一个时间戳值
 * floor_week(param) - 返回一周的时间戳粒度，param需要是一个时间戳值
 * floor_year(param) - 返回一年的时间戳粒度，param需要是一个时间戳值
 * 
 * 注：只有floor是spark和hive共有的。其他的都是hive特有，且hive需要为2.x版本才支持。
 */

SET hive.exec.mode.local.auto=true;

SELECT floor(10.9) str; -- 10
SELECT floor_day(cast('2020-04-10 10:30:30' AS TIMESTAMP)) str;  -- 2020-04-10 00:00:00.000
SELECT floor_hour(cast('2020-04-10 21:30:30' AS TIMESTAMP)) str;  -- 2020-04-10 21:00:00.000
SELECT floor_minute(cast('2020-04-10 21:50:30' AS TIMESTAMP)) str;  -- 2020-04-10 21:50:00.000
SELECT floor_month(cast('2020-04-10 21:50:30' AS TIMESTAMP)) str;  -- 2020-04-01 00:00:00.000
SELECT floor_quarter(cast('2020-04-10 21:50:30' AS TIMESTAMP)) str;  -- 2020-04-01 00:00:00.000
SELECT floor_second(cast('2020-04-10 21:50:30' AS TIMESTAMP)) str;  -- 2020-04-10 21:50:30.000
SELECT floor_week(cast('2020-04-10 21:50:30' AS TIMESTAMP)) str;  -- 2020-04-06 00:00:00.000
SELECT floor_year(cast('2020-04-10 21:50:30' AS TIMESTAMP)) str;  -- 2020-01-01 00:00:00.000