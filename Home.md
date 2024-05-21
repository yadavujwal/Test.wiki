index="cfs_mpt_visa_icdw_exporter_hec_36177" ("total actual row count" OR "total expected row count") "file type TRANSACTION"
| rex "The Total (?<type>\w+) Row Count for file type TRANSACTION is (?<count>\d+) where Export Date is (?<export_date>\d{4}-\d{2}-\d{2})"
| eval actual_count = if(type="actual", count, 0)
| eval expected_count = if(type="expected", count, 0)
| stats sum(actual_count) as total_actual, sum(expected_count) as total_expected by export_date
| eval difference = abs(total_actual - total_expected)
| where difference != 0
| table export_date, total_actual, total_expected, difference