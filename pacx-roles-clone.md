Clone a security role and its privileges, optionally changing its name, description, business unit and member privilege inheritance.

## Aliases

```Console
pacx roles copy
pacx role clone
pacx role copy
pacx security roles clone
pacx security roles copy
pacx security role clone
pacx security role copy
```

## Usage

Copy all privileges and their access levels, without copying user or team assignments:

```Powershell
pacx roles clone --role "Salesperson"
```

Override the name and description:

```Powershell
pacx roles copy -r "Salesperson" -n "Regional Sales" -d "Regional sales permissions"
```

Select a destination business unit, regardless of the record ownership across business units setting:

```Powershell
pacx role clone -r "Salesperson" -bu "Europe" -i TeamOnly
```

TeamOnly (0): Team privileges only. DirectUserAndTeam (1): Direct User (Basic) access level and Team privileges. Omitted description and inheritance are preserved from the source.

Automatic names are '<source> - Copy', then '<source> - Copy 2', and so on, continuing above existing copies across the environment. Long source names are shortened to keep the generated name within 100 characters.

## Arguments

| Long Name      | Short Name | Required? | Description                                                                                                                                           | Default value | Valid values                |
|----------------|------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|-----------------------------|
| `role`         | `r`        | Y         | Exact root role name or source role GUID. Managed roles can also be copied.                                                                           | -             | String                      |
| `name`         | `n`        | N         | New role name. If omitted, uses '<source> - Copy', with an increasing numeric suffix for subsequent copies.                                           | -             | String                      |
| `description`  | `d`        | N         | New description. If omitted, preserves the source description. Pass an empty value to clear it.                                                       | -             | String                      |
| `businessunit` | `bu`       | N         | Destination business unit GUID or exact name. Defaults to the source business unit, regardless of the record ownership across business units setting. | -             | String                      |
| `inheritance`  | `i`        | N         | TeamOnly (0) or DirectUserAndTeam (1). If omitted, preserves the source's member privilege inheritance.                                               | -             | TeamOnly, DirectUserAndTeam |
