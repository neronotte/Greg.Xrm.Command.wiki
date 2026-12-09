Lists environment variable definitions, optionally filtered to a solution.

## Usage

List environment variable definitions in the current environment:

```Powershell
pacx envvar list
```

Filter definitions to a solution:

```Powershell
pacx envvar list --solution MySolution
```

## Arguments

| Long Name  | Short Name | Required? | Description                                      | Default value | Valid values |
|------------|------------|-----------|--------------------------------------------------|---------------|--------------|
| `solution` | `s`        | N         | Filter to definitions included in this solution. | -             | String       |
