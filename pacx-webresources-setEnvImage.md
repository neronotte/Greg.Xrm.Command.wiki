Sets the image that will be shown in the top left corner of the title bar. This setting applies for all MDAs of a given environment.

## Aliases

```Console
pacx wr setLogo
pacx wr setOrgImage
```
## Arguments

| Long Name    | Short Name | Required? | Description                                                                                                        | Default value | Valid values |
|--------------|------------|-----------|--------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `name`       | `n`        | Y         | The unique name of the web resource to set as the organization image. Must be a .png or .jpg image up to 200x50px. | -             | String       |
| `cloneTheme` | `c`        | N         | If true, the theme will be cloned and the new image will be set as the organization image.                         | `False`       | true, false  |
