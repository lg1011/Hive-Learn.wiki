/**
 * GROUPING SETS,CUBE,ROLLUP
 * 这几个分析函数通常用于OLAP中，不能累加，而且需要根据不同维度上钻和下钻的指标统计，比如，分小时、天、月的UV数。
 *
 * GROUPING SETS
 * 在一个GROUP BY查询中，根据不同的维度组合进行聚合，等价于将不同维度的GROUP BY结果集进行UNION ALL
 * 其中的 GROUPING_ID()，表示结果属于哪一个分组集合。
 *
 * CUBE
 * 根据GROUP BY的维度的所有组合进行聚合。
 *
 * ROLLUP
 * 是CUBE的子集，以最左侧的维度为主，从该维度进行层级聚合。
 *
 * 注：GROUPING_ID()是在spark中使用的，因为GROUPING__ID在spark中已过时；GROUPING__ID是在Hive中使用。
 */
-- GROUPING SETS spark语法

SET hive.exec.mode.local.auto=true;

WITH lgcookie AS (
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie1' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-12' p_date,'cookie7' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie6' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie1' cookieid
)

SELECT data_ym,
       p_date,
       count(distinct cookieid) as uv,
       GROUPING_ID() order_id
  FROM lgcookie
 GROUP BY data_ym,p_date
 GROUPING SETS (data_ym,p_date)
 ORDER BY order_id;

-- GROUPING SETS hive语法

SET hive.exec.mode.local.auto=true;

WITH lgcookie AS (
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie1' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-12' p_date,'cookie7' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie6' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie1' cookieid
)

SELECT data_ym,
       p_date,
       count(distinct cookieid) as uv,
       GROUPING__ID order_id
  FROM lgcookie
 GROUP BY data_ym,p_date
 GROUPING SETS (data_ym,p_date)
 ORDER BY order_id;

-- CUBE
SET hive.exec.mode.local.auto=true;

WITH lgcookie AS (
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie1' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-12' p_date,'cookie7' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie6' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie1' cookieid
)

SELECT data_ym,
       p_date,
       count(distinct cookieid) as uv,
       GROUPING_ID() order_id
  FROM lgcookie
 GROUP BY data_ym,p_date
 WITH CUBE
 ORDER BY order_id;

-- ROLLUP
SET hive.exec.mode.local.auto=true;

WITH lgcookie AS (
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie1' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-12' p_date,'cookie7' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie4' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-03' data_ym,'2015-03-10' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-12' p_date,'cookie5' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-13' p_date,'cookie6' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie3' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-15' p_date,'cookie2' cookieid
 UNION ALL
SELECT '2015-04' data_ym,'2015-04-16' p_date,'cookie1' cookieid
)

SELECT data_ym,
       p_date,
       count(distinct cookieid) as uv,
       GROUPING_ID() order_id
  FROM lgcookie
 GROUP BY data_ym,p_date
 WITH ROLLUP
 ORDER BY order_id;
