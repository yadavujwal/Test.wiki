SELECT *
FROM your_table,
     JSON_TABLE(
         json_column, 
         '$' COLUMNS (
             key_path VARCHAR2(1000) PATH '$.key',
             value_path VARCHAR2(1000) PATH '$.value'
         )
     ) jt
WHERE LENGTH(jt.value_path) = 0;