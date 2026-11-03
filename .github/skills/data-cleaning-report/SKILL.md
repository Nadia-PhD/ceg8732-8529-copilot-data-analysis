---
name: data-cleaning-report
description: Use when the user asks for a cleaning report, or a record of what changed, after cleaning an engineering dataset
---

# Data Cleaning Report

Produce a short report in this order:

1. Source: file name, licence, date retrieved
2. Before: rows, columns, data types, missing values per column
3. Issues found: duplicates, gaps longer than the expected time step, impossible values (for example negative flow), unit inconsistencies, and the CRS if the data is spatial
4. Actions taken: one line per action with the number of rows affected
5. After: rows, columns, remaining known problems
6. Checks still needed by a human: at least two, for example compare one value with the source by hand

Use a markdown table for steps 2 and 5. Never claim the data are clean; say what was checked.
