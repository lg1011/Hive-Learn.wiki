/**
 * hex：将字符串类型的数字、字符串或二进制转换为十六进制
 * unhex：将十六进制转换为二进制
 * decode：将二进制转化为UTF-8格式的字符串
 * unhex(str) - 将十六进制参数转换为二进制
 * 执行HEX(str)的反向操作。也就是说,它将参数中的每对十六进制数字解释为数字,并将其转换为数字的字节表示形式。
 * 该结果字符返回一个二进制字符串。
 * 
 * 示例：
 * > SELECT DECODE(UNHEX('4D7953514C'), 'UTF-8') from src limit 1;
 * 'MySQL'
 * 
 * 参数字符串中的字符必须是合法的十六进制
 * 数字：'0'..'9','A'..'F','a'..'f'。如果UNHEX()
 * 在参数中遇到任何非十六进制数字,则返回NULL。
 */

set hive.exec.mode.local.auto=true;

select hex('MySQL') str;
-- 结果如下：
4D7953514C

select unhex('4D7953514C') str;
-- 结果如下：
TXlTUUw=

select decode(unhex('4D7953514C'),'UTF-8') str;
-- 结果如下：
MySQL
