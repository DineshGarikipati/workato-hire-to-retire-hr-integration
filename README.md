# Hire-to-Retire HR Integration (Workato)

An end-to-end HR integration built on Workato. Employee records are read from an HR REST API, validated, synced to Salesforce and Oracle, and sent to a payroll vendor as a nightly CSV file over SFTP.

This is an independent learning project, built against a mock HR API, a Salesforce developer org, a local Oracle database (through a Workato on-prem agent) and a local SFTP server.

## Flow

```
HR REST API
    |
    v
HR001  Poll and orchestrate (every 15 min)
    |-- calls --> HR002  Validate and sync one employee (recipe function)
    |                 |--> Salesforce Contact (upsert by external ID)
    |                 |--> Oracle PAYROLL_EMPLOYEES (upsert, via on-prem agent)
    |-- writes status and message back to the HR API
    |-- one summary alert email for bad-data records

HR003  Retry failed syncs (hourly)      --> calls HR002 again for retryable failures
HR004  Nightly payroll file (11 pm IST) --> Oracle -> CSV -> SFTP
```

## Recipes

| Recipe | Trigger | What it does |
|---|---|---|
| HR001 Poll and orchestrate | Schedule, 15 min | Gets employees from the HR API, loops over them, calls HR002 for each, writes the result back to the source, and emails one summary of failed records. |
| HR002 Sync Employee (function) | Recipe function call | Validates one employee, upserts the Salesforce Contact and the Oracle payroll row, and returns status, message and the Salesforce ID. |
| HR003 Retry Failed Sync | Schedule, hourly | Re-reads the source, picks records that failed for a temporary reason, and calls HR002 again. Bad-data failures are skipped. |
| HR004 Nightly Payroll File | Schedule, nightly | Selects payroll rows from Oracle, composes a CSV and uploads it to SFTP with the date in the file name. |

## Design decisions

- **One reusable function.** All validation and writes live in HR002, so the poll (HR001) and the retry (HR003) run exactly the same logic.
- **Validate before any write.** Email format, allowed country codes, and a department to cost-centre lookup table. A record that fails is returned with a reason and nothing is written.
- **Upserts, not inserts.** Salesforce is keyed on an external ID and Oracle on EMPLOYEE_ID, so a rerun updates rows instead of creating duplicates.
- **Retry only what a retry can fix.** Validation failures (bad email, bad country, unmatched department) are never retried. They go into one alert email instead.
- **Status written back to the source.** Each employee record carries integrationStatus and integrationMessage, so the source system shows what happened.
- **No personal data in alerts.** The alert email lists employee IDs and failure reasons only.
- **Least privilege.** The Oracle service account has SELECT, INSERT and UPDATE on the one table it needs. No DELETE, no admin rights.
- **Config outside recipes.** Project properties hold environment values such as the Salesforce account ID and the retry limit.
- **Traceability.** Every function call carries a correlation ID.

## Naming conventions

- Recipes: `REC | HR00n | Purpose | Type`
- Connections: `CON | System | ENV | Purpose`
- Lookup tables: `LKP | Name`
- Data tables: `DT | Name`

## Test data and results

Six employees, chosen to hit every path:

| Employee | Case | Result |
|---|---|---|
| E2001 | Valid, active | Synced |
| E2002 | Valid, active | Synced |
| E1990 | Valid, terminated | Synced, flagged inactive |
| E2003 | Department not in lookup table | Failed validation |
| E2004 | Country code not allowed | Failed validation |
| E2005 | Malformed email | Failed validation |

The retry path was proven by marking one synced record as failed with a temporary reason and running HR003: it was retried and came back as success, while the three bad-data records were skipped.

## Problems found and fixed

| Problem | Cause | Fix |
|---|---|---|
| Hire date one day early in Oracle and in the payroll file | Date was written as midnight India time and stored in UTC (18:30 the previous day) | Write the date as midnight UTC at the source |
| Every loop iteration processed the first employee | Fields were mapped from the HTTP step, not the loop step | Map from the loop item |
| Write-back returned 400 | The source records had no id value, so the URL had no record to update | Added the id field to the source data |
| Oracle upsert refused | Service account had no INSERT privilege | Granted SELECT, INSERT, UPDATE on the one table |
| Alert email formula failed | Formula used the field label, not the stored field name | Use the name shown in the step output |

## Lessons

1. A green job is not a correct job. Open the output and read the data.
2. Decide what is retryable before writing the retry.
3. Fix the data at the source, not in the report.

## Status

Built and tested end to end in December 2026. The Workato recipe export (RLCM package) will be added to this repository.

## Author

Dinesh Garikipati, Workato developer, Hyderabad. [GitHub profile](https://github.com/DineshGarikipati)
