/**
 * array_contains(array,value) 如果数组包含值，则返回TRUE
 * 在Hive中执行(mr)，value的类型必须和array数组的类型一致
 * 		比如：array类型为int数组，那么value类型必须为int，否则报错
 * 在Spark中执行，value类型与array类型可以不一致
 * 作用：判断数组是否包含传入的值
 */

-- 使用Spark执行，不会报错
SELECT array_contains(array('小王','小夏','小明'), 2) str;  -- false

-- 因为数组是数值类型，value是字符串非数值类型，所以不能转换为数字，返回null
SELECT array_contains(array(1,2,3,4), '还好') str;  -- 返回null
SELECT array_contains(array(1,2,3,4), '1.5') str;  -- true

-- spark会根据数组的类型处理value值，比如数组的类型为int，那么value也会转换为int，不会进行四舍五入，而是直接截断
SELECT array_contains(array(1,2,3,4), 1.5) str;  -- true
SELECT array_contains(array(1,2,3,4), 4.9) str;  -- true
SELECT array_contains(array(1,2,3,4), 5) str;  -- false
SELECT array_contains(array(1,2,3,4), 0.9) str;  -- false

-- spark
SELECT array_contains(array(1,2,3,4), 1) str; -- true

-- 使用MR执行报错：Argument type mismatch '2': "string" expected at function ARRAY_CONTAINS, but "int" is found
SELECT array_contains(array('小王','小夏','小明'), 2) str;

-- 使用MR执行：
SELECT array_contains(array('小王','小夏','小明'), '小张') str; -- false

-- 使用MR执行：
SELECT array_contains(array('小王','小夏','小明'), '小明') str; -- true