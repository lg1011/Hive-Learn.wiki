WITH t AS (
SELECT '武侯区' district, '成都市-武侯区' str
 UNION ALL
SELECT '锦江区' district, '成都市-锦江区' str
 UNION ALL
SELECT '双流区' district, '成都市-双流区' str
)

SELECT district,
       map_keys(str_to_map(concat_ws(',', collect_list(str)),',','-')) key,
       map_values(str_to_map(concat_ws(',',collect_list(str)),',','-')) value
  FROM t
 GROUP BY district;

district	key	value

武侯区	["成都市"]	["武侯区"]

锦江区	["成都市"]	["锦江区"]

双流区	["成都市"]	["双流区"]

WITH t AS (
SELECT '武侯区' district, '成都市-武侯区' str
 UNION ALL
SELECT '锦江区' district, '成都市-锦江区' str
 UNION ALL
SELECT '双流区' district, '成都市-双流区' str
)

SELECT district,
       map_keys(str_to_map(concat_ws(',', collect_list(str)),',','-'))[0] key,
       map_values(str_to_map(concat_ws(',',collect_list(str)),',','-'))[0] value
  FROM t
 GROUP BY district;

district key value

武侯区	成都市	武侯区

锦江区	成都市	锦江区

双流区	成都市	双流区
