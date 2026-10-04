Show the business unit hierarchy as a tree or nested JSON.

## Aliases

```Console
pacx security bu list
pacx security bu tree
```

## Usage

```Powershell
pacx security businessunit list
```

```Powershell
pacx security bu tree
```

```Powershell
pacx security bu list -f Json --nologo
```

Business units are grouped under their parents. JSON contains a BusinessUnits array of roots, each with Id, Name, ParentId and nested Children. Units whose parents are not visible are shown as roots.

## Arguments

| Long Name | Short Name | Required? | Description                                                      | Default value | Valid values |
|-----------|------------|-----------|------------------------------------------------------------------|---------------|--------------|
| `format`  | `f`        | N         | Tree or Json. Defaults to Tree. Use --nologo for JSON pipelines. | `Tree`        | Tree, Json   |
