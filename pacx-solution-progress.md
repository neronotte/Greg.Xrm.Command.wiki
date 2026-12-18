Shows the progress of a solution import selected by recency and optional solution unique name.

## Usage

Monitor the latest solution import, refreshing every five seconds for up to 120 minutes:

```Powershell
pacx solution progress
```

Monitor the latest import of a specific solution for up to 30 minutes:

```Powershell
pacx solution progress --solution MySolution --max-async-wait-time 30
```

Show a single snapshot without waiting:

```Powershell
pacx solution progress -s MySolution -i
```

Show the penultimate import of a solution, with timestamps in UTC:

```Powershell
pacx solution progress --solution MySolution --skip 1 --utc --instant
```

Elapsed time is always shown as min(now, completed on) minus started on. Estimated remaining time is shown only while the import is in progress, using elapsed time and progress. Durations use [days.]hh:mm:ss format; unavailable estimates or invalid/missing start times are marked Not available.

Timestamps use local time by default, including the UTC offset; use --utc to show UTC instead. --skip defaults to 0 (latest import) and applies after the optional solution filter. The solution filter and skip are used only for initial selection; monitoring then tracks that import job by ID even if newer imports start. Estimated completion uses elapsed time and progress; it is unavailable at zero progress or before a valid start time. Monitoring stops when the import completes or reaches 100%. A timeout stops monitoring, not the Dataverse import. A completed import below 100% is reported as failed, including the errors from the import job data XML.

## Arguments

| Long Name             | Short Name | Required? | Description                                                                                                                         | Default value | Valid values |
|-----------------------|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `solution`            | `s`        | N         | Solution unique name. If omitted, shows imports across all solutions, not the configured default solution.                          | -             | String       |
| `instant`             | `i`        | N         | Queries import progress once and returns immediately instead of refreshing every five seconds.                                      | `False`       | true, false  |
| `max-async-wait-time` | `wt`       | N         | Maximum monitoring time in minutes. Cannot be specified with --instant true.                                                        | `120`         | Int32        |
| `skip`                | `skip`     | N         | Number of most recent imports to skip after filtering by solution. Use 1 for the penultimate import or 2 for the third most recent. | `0`           | Int32        |
| `utc`                 | `u`        | N         | Shows timestamps in UTC instead of local time.                                                                                      | `False`       | true, false  |
