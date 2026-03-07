Creates an image column.

## Usage

```Powershell
# Creates a simple file column
pacx column create --type File -t tableName -n columnName

# specifies the max allowed size in KB (10 MB)
pacx column create --type File -t tableName -n columnName --maxSizeInKB 10240
pacx column create --type File -t tableName -n columnName -maxKb 10240

```

You can also specify if the image column should store only thumbnail-sized images using the `--canStoreOnlyThumbnailImage` option.

```Powershell
# Create image column that stores only thumbnail-sized images
pacx column create --type Image -t tableName -n columnName --storeOnlyThumbnailImage
pacx column create --type Image -t tableName -n columnName -thumb

```

To generate a thumbnail-sized image, Dataverse will crop and resize the image to a square shape according to the following rules:

- Images with at least one side larger than 144 pixels are cropped on center to 144x144.
- Images with both sides smaller than 144 are cropped square to their smallest side.

See [this article](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/image-column-data?tabs=sdk#resize-rules-for-thumbnail-sized-images) to get more info.

## Arguments

| Long Name                 | Short Name | Required? | Description                                                                                                                                                                                                                                                                                               | Default value | Valid values                                           |
|---------------------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------------------------------------------------|
| `table`                   | `t`        | Y         | The name of the entity for which you want to create an attribute                                                                                                                                                                                                                                          | -             | String                                                 |
| `name`                    | `n`        | Y         | The display name of the attribute.                                                                                                                                                                                                                                                                        | -             | String                                                 |
| `schemaName`              | `sn`       | N         | The schema name of the attribute. If not specified, is deducted from the display name                                                                                                                                                                                                                     | -             | String                                                 |
| `description`             | `d`        | N         | The description of the attribute.                                                                                                                                                                                                                                                                         | -             | String                                                 |
| `requiredLevel`           | `r`        | N         | The required level of the attribute.                                                                                                                                                                                                                                                                      | -             | None, SystemRequired, ApplicationRequired, Recommended |
| `audit`                   | `a`        | N         | Indicates whether the attribute is enabled for auditing (default: true).                                                                                                                                                                                                                                  | -             | true, false                                            |
| `maxSizeInKB`             | `maxKb`    | N         | For File or Image type columns indicates the maximum size in KB for the column. Do not provide a value if you want to stay with the default (32Mb for file columns, 10Mb for image columns). The value must be lower than 10485760 (1Gb) for file columns, and lower than 30720 (30Mb) for image columns. | -             | Int32                                                  |
| `storeOnlyThumbnailImage` | `thumb`    | N         | For Image type columns indicates if the column stores only thumbnail-sized images.                                                                                                                                                                                                                        | `False`       | Boolean                                                |
| `solution`                | `s`        | N         | The name of the unmanaged solution to which you want to add this attribute.                                                                                                                                                                                                                               | -             | String                                                 |
