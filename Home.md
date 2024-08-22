SELECT jt.key, jt.value
FROM your_table,
     JSON_TABLE(
         json_column,
         '$' COLUMNS (
             NESTED PATH '$.keyvaluepairs[*]' 
             COLUMNS (
                 key VARCHAR2(1000) PATH '$.key',
                 value VARCHAR2(1000) PATH '$.value'
             )
         )
     ) jt;