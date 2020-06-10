/**
 * 解析json对象
 * get_json_object(string json_string, string path)
 * 第一个参数填写json对象变量
 * 第二个参数使用$表示json变量标识，然后用 . 或 [] 读取对象或数组；如果输入的json字符串无效，那么返回NULL。 
 * 每次只能返回一个数据项。
 */
-- get_json_object

SET hive.exec.mode.local.auto=true;

SELECT get_json_object(str,'$.owner') owner,  -- 单层值
       get_json_object(str,'$.store.bicycle.price'),  -- 多层值
       get_json_object(str,'$.store.fruit[0]')  -- 数组
  FROM (
SELECT '{"store":{"fruit":[{"weight":8,"type":"apple"}, {"weight":9,"type":"pear"}], "bicycle":{"price":19.95,"color":"red"}}, "email":"amy@only_for_json_udf_test.net", "owner":"amy" }' str
) logs;

/**
 * json数据就是直接把key当成字段，直接把key作为json_tuple方法的参数即可，
 * 这种解析json对象比较简单，如json_tuple(s.json, 'IP') 就是取json中字段IP的值，
 * 但是，为什么原来是一条记录怎么解析成2条记录了呢，问题如下
 * posexplode(split(regexp_replace(regexp_replace(j1.j1_customEvent,'\\}\\,\\{','\\}\\|\\|\\{'),'\\[|\\]',''), 
 * '\\|\\|')) j2 as j2_customEvents_pos, j2_customEvent_json
 * 我把json array的格式通过替换变成了 {json1} || {json2} ， 这种格式再根据 || 来拆开，形成了一个有两个元素的数组
 * 注意：hive转义符需要写两个 \
 * 接着 posexplode 在把数组变成(pos, json) 的键值对，pos记录了元素的位置，json就是实际的json数据，
 * 这样一条数据就变成了两条了，这点要注意，数据量因为这种操作，成倍的增加
 */

-- json_tuple

SET hive.exec.mode.local.auto=true;

SELECT j1.owner,j1.store FROM (
SELECT '{"store":{"fruit":[{"weight":8,"type":"apple"}, {"weight":9,"type":"pear"}], "bicycle":{"price":19.95,"color":"red"}}, "email":"amy@only_for_json_udf_test.net", "owner":"amy" }' str
) logs 
lateral view json_tuple(str, 'owner', 'store') j1 AS owner,store;

-- 解析json

SET hive.exec.mode.local.auto=true;

SELECT j1.ip,j1.appName,j2.customEvent_json FROM (
SELECT '{"IP": "192.168.1.1","appName": "sichuan_yunyingyong","customEvent": [{"eventName": "xx1","du": "xx","timestamp": "1480521763049","eventParams": {"ContentID": "yixiuge","account": "13856976635","networkType": "WIFI","result": "0","type": "11"}},{"eventName": "xx2","du": "xx","timestamp": "1480521763049","eventParams": {"ContentID": "yixiuge","account": "13856976636","networkType": "WIFI","result": "0","type": "11"}}]}' str
) logs 
lateral view json_tuple(str, 'IP', 'appName', 'customEvent') j1 AS ip,appName,customEvent
lateral view posexplode(split(regexp_replace(regexp_replace(j1.customEvent,'\\}\\,\\{','\\}\\|\\|\\{'),'\\[|\\]',''), '\\|\\|')) j2 as customEvent_pos, customEvent_json;

-- 结果如下

ip					appname							customevent_json
192.168.1.1	sichuan_yunyingyong	{"eventName":"xx1","du":"xx","timestamp":"1480521763049","eventParams":{"ContentID":"yixiuge","account":"13856976635","networkType":"WIFI","result":"0","type":"11"}}
192.168.1.1	sichuan_yunyingyong	{"eventName":"xx2","du":"xx","timestamp":"1480521763049","eventParams":{"ContentID":"yixiuge","account":"13856976636","networkType":"WIFI","result":"0","type":"11"}}
