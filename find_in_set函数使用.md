/**
 * find_in_set(str,str_array) - 返回str_array中str的第一个匹配项，其中str_array是逗号分隔的字符串。
 * 如果任一参数为null，则返回null。如果第一个参数有逗号，则返回0。
 */

SET hive.exec.mode.local.auto=true;

-- 注：第二个参数用逗号隔开，尽量不要有空格

SELECT find_in_set('ab','abc,b,ab,c,ab,def') str;  -- 3

SELECT find_in_set('ab','abc,b,ae,c,af,def,ab') str;  -- 7

SELECT find_in_set('ab','abc,b,ae,c,af,def,abd') str;  -- 0

SELECT find_in_set('ab','abc b ae c af def ab') str;  -- 0 因为第二个参数没用逗号分隔