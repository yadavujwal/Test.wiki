SELECT jt.key, jt.value
FROM your_table,
     JSON_TABLE(
         json_column,
         '$' COLUMNS (
             NESTED PATH '$' COLUMNS (
                 key VARCHAR2(1000) PATH 'lax $.*.key',
                 value VARCHAR2(1000) PATH 'lax $.*.value'
             )
         )
     ) jt;