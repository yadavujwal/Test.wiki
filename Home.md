SELECT jt.key, jt.value
FROM your_table,
     JSON_TABLE(your_json_column, '$' COLUMNS (
         key VARCHAR2(100) PATH '$.key',
         value VARCHAR2(100) PATH '$.value'
     )) jt
WHERE jt.value IS NULL OR jt.value = '';