("total actual row count" OR "total expected row count") "file type TRANSACTION"
| rex "(The Total Actual Row Count for file type TRANSACTION is (?<actual_count>\d+) for Export Date (?<export_date>\d{4}-\d{2}-\d{2}))|(The Total Expected Row Count for file type TRANSACTION is (?<expected_count>\d+) for Export Date (?<export_date>\d{4}-\d{2}-\d{2}))"
| eval actual_count = if(isnotnull(actual_count), actual_count, 0)
| eval expected_count = if(isnotnull(expected_count), expected_count, 0)
| eval difference = abs(actual_count - expected_count)
| table export_date, actual_count, expected_count, difference