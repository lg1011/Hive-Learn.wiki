// CUME_DIST 小于等于当前值的行数/分组内总行数
// 注：序列函数不支持WINDOW子句

WITH emp AS (
SELECT 'd1' dept, 'user1' userid, 1000 sal
 UNION ALL
SELECT 'd1' dept, 'user2' userid,2000 sal
 UNION ALL
SELECT 'd1' dept, 'user3' userid,3000 sal
 UNION ALL
SELECT 'd2' dept, 'user4' userid,4000 sal
 UNION ALL
SELECT 'd2' dept, 'user5' userid,5000 sal
)

SELECT dept,
       userid,
       sal,
       cume_dist() over(order by sal) rn1,
       cume_dist() over(partition by dept order by sal) rn2
  FROM emp