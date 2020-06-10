/**
 * NTILE(n)，用于将分组数据按照顺序切分成n片，返回当前切片值
 * NTILE不支持ROWS BETWEEN，
 * 比如 NTILE(2) OVER(PARTITION BY cookieid ORDER BY createtime ROWS BETWEEN 3 PRECEDING AND CURRENT ROW)
 * 如果切片不均匀，默认增加第一个切片的分布
 *
 * 注：序列函数不支持WINDOW子句
 */
-- 添加本地执行模式，提高执行效率
SET hive.exec.mode.local.auto=true;

WITH lgcookie AS (
SELECT 'cookie1' cookieid,'2015-04-10' createtime,1 pv
 UNION ALL
SELECT 'cookie1' cookieid,'2015-04-11' createtime,5 pv
 UNION ALL
SELECT 'cookie1' cookieid,'2015-04-12' createtime,7 pv
 UNION ALL
SELECT 'cookie1' cookieid,'2015-04-13' createtime,3 pv
 UNION ALL
SELECT 'cookie1' cookieid,'2015-04-14' createtime,2 pv
 UNION ALL
SELECT 'cookie1' cookieid,'2015-04-15' createtime,4 pv
 UNION ALL
SELECT 'cookie1' cookieid,'2015-04-16' createtime,4 pv
 UNION ALL
SELECT 'cookie2' cookieid,'2015-04-10' createtime,2 pv
 UNION ALL
SELECT 'cookie2' cookieid,'2015-04-11' createtime,3 pv
 UNION ALL
SELECT 'cookie2' cookieid,'2015-04-12' createtime,5 pv
 UNION ALL
SELECT 'cookie2' cookieid,'2015-04-13' createtime,6 pv
 UNION ALL
SELECT 'cookie2' cookieid,'2015-04-14' createtime,3 pv
 UNION ALL
SELECT 'cookie2' cookieid,'2015-04-15' createtime,9 pv
 UNION ALL
SELECT 'cookie2' cookieid,'2015-04-16' createtime,7 pv
)

SELECT cookieid,
       createtime,
       pv,
       ntile(2) over(partition by cookieid order by createtime) rn1, -- 分组内将数据分成2片
       ntile(3) over(partition by cookieid order by createtime) rn2, -- 分组内将数据分成3片
       ntile(4) over(order by createtime) rn3, -- 将所有数据分成4片
       ntile(3) over(partition by cookieid order by pv desc) rn4  -- 统计一个cookieid，pv最多的前1/3天
  FROM lgcookie
 ORDER BY cookieid,createtime;
