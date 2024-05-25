earliest=-20m@m latest=now ("total actual row count" OR "total expected row count") "file type TRANSACTION"
| rex "The Total (?<type>\w+) Row Count for file type TRANSACTION is (?<count>\d+) for Export Date (?<export_date>\d{4}-\d{2}-\d{2})"
| eval actual_occurrence = if(type == "Actual", true(), false())
| eval expected_occurrence = if(type == "Expected", true(), false())
| eval actual_count = if(type == "Actual", count, 0)
| eval expected_count = if(type == "Expected", count, 0)
| stats sum(actual_count) as total_actual, sum(expected_count) as total_expected, max(actual_occurrence) as actual_occurred, max(expected_occurrence) as expected_occurred by export_date
| eval difference = abs(total_actual - total_expected)
| where difference != 0 AND actual_occurred AND expected_occurred