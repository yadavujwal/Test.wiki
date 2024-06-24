DELETE FROM your_table
WHERE updt_ts < '2018-06-17 00:00:00'
   OR updt_ts >= '2018-06-18 00:00:00';