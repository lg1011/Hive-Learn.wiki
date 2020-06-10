/**
 * decode(bin，str) - 使用第二个参数字符集解码第一个参数字符集的
 * 可能选项是'US-ASCII'，'ISO-8859-1'，'UTF-8'，'UTF-16BE'， 'UTF-16LE'和'UTF-16'。
 * 如果任一参数为null，则结果也将为null
 *
 * encode(str，str) - 使用第二个参数字符集对第一个参数进行编码字符集的
 * 可能选项是“US-ASCII”，“ISO-8859-1”，“UTF-8”，“UTF-16BE”， 'UTF-16LE'和'UTF-16'。
 * 如果任一参数为null，则结果也将为null
 */

SET hive.exec.mode.local.auto=true;

SELECT decode(binary('我是谁'),'UTF-8');

binary将字符串转换为二进制
decode使用指定字符集解码二进制

注：编码和解码的字符集要一致，否则是乱码

SELECT decode(encode('我是谁', 'UTF-8'),'UTF-8') str;