Get the agent status with the primary email/domain name provided. Optionally, you can specify a date in order to get agent status at that time. It uses the Dataverse environment selected using `pacx auth select`

## Aliases

```Console
pacx ur status
```

## Usage

## Arguments

| Long Name           | Short Name | Required? | Description                                                                    | Default value | Valid values |
|---------------------|------------|-----------|--------------------------------------------------------------------------------|---------------|--------------|
| `agentPrimaryEmail` | `a`        | Y         | Agent primary email (or domain name) used to perform the query.                | -             | String       |
| `dateTime`          | `t`        | N         | Date and time (local time) used to perform the query. Format dd/MM/yyyy HH:mm. | -             | String       |
