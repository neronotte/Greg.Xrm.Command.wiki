Lists solution history events, including imports, exports and uninstalls, newest first.

## Usage

Show the latest 50 solution history events across all solutions:

```Powershell
pacx solution history list
```

Show the next page of history for a solution:

```Powershell
pacx solution history list --solution MySolution --skip 50 --take 50
```

Export history as CSV or JSON without the PACX banner:

```Powershell
pacx solution history list --take 100 --format CSV --nologo
pacx solution history list -s MySolution -f Json --nologo
```

History is retrieved from the public msdyn_solutionhistory table, not the restricted solutionhistorydata API. Columns match the maker portal: Name, Start time, End time, Version, Publisher name, Operation, Suboperation, Result and Error code. Timestamps use local time with an explicit UTC offset. Records are ordered by start time descending; skip/take apply after the solution filter. Empty pages produce an empty JSON array or CSV headers only. CSV values that could be interpreted as spreadsheet formulas are escaped with an apostrophe.

## Arguments

| Long Name  | Short Name | Required? | Description                                                                                          | Default value | Valid values     |
|------------|------------|-----------|------------------------------------------------------------------------------------------------------|---------------|------------------|
| `solution` | `s`        | N         | Solution name to filter by. If omitted, includes all solutions, not the configured default solution. | -             | String           |
| `skip`     | `skip`     | N         | Number of most recent matching history records to skip.                                              | `0`           | Int32            |
| `take`     | `t`        | N         | Maximum number of matching history records to show.                                                  | `50`          | Int32            |
| `format`   | `f`        | N         | Output format: Table, CSV or Json. Use --nologo for CSV/JSON pipelines.                              | `Table`       | Table, CSV, Json |
