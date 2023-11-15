Retrieves the list of solution components that depend from a given component

## Aliases

```Console
pacx solution component getdeps
pacx solution component get-dependencies
```
## Arguments

| Long Name     | Short Name | Required? | Description                                                | Default value | Valid values |
|---------------|------------|-----------|------------------------------------------------------------|---------------|--------------|
| `componentId` | `id`       | Y         | The GUID of the component to retrieve the dependencies for | -             | Guid         |
| `type`        | `t`        | Y         | The type of the component to retrieve the dependencies for | -             | Nullable`1   |
