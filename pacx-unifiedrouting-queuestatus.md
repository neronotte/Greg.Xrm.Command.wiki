List the agents in the queue provided. Optionally, you can specify a date in order to list agents status at that time. It uses the Dataverse environment selected using `pacx auth select`

## Aliases

```Console
pacx ur queueStatus
```

## Usage

## Arguments

| Long Name  | Short Name | Required? | Description                                                                    | Default value | Valid values |
|------------|------------|-----------|--------------------------------------------------------------------------------|---------------|--------------|
| `queue`    | `q`        | Y         | Queue name used to perform the query.                                          | -             | String       |
| `dateTime` | `t`        | N         | Date and time (local time) used to perform the query. Format dd/MM/yyyy HH:mm. | -             | String       |
