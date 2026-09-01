Lists plugin steps associated with a plugin assembly, plugin type, table, or solution.

## Usage

The plugin list command allows you to view all plugin steps associated with a specific plugin assembly, plugin type, table, or solution. You must specify exactly one filter parameter.

### Required Filter Options

You must specify exactly one of the following options, or omit all to use the default solution:

- `--assembly` (or `-a`): Show all steps for a specific plugin assembly (accepts assembly name or GUID)
- `--class` (or `-c`): Show all steps for a specific plugin type (accepts plugin type name, partial name for fuzzy search, or GUID)
- `--table` (or `-t`): Show all steps registered for a specific table
- `--solution` (or `-s`): Show all steps from assemblies in a specific solution
- No parameters: Show all steps from assemblies in the current default solution


### Optional Parameters

You can optionally modify the command behavior with the following options:

- `--showInternalPlugins` (or `-all`): Include internal system plugin steps in the results (default is to exclude these steps)
- `--format` (or `-f`): Specify the output format (default is Table)

### Output Formats

Choose how to display the results:

- `Table`: Display results in a formatted table (default)
- `Json`: Display results as JSON for programmatic processing


### Usage Examples

**List all steps for a plugin assembly:**

```powershell
# List all steps in the MyPluginAssembly
pacx plugin list --assembly MyPluginAssembly

# Or using assembly GUID
pacx plugin list --assembly 12345678-1234-5678-9abc-123456789012
```


**List all steps for a specific plugin type:**

```powershell
# List all steps for Account_OnPreCreate_ValidateFields plugin type
pacx plugin list --class Account_OnPreCreate_ValidateFields

# Or using plugin type GUID
pacx plugin list --class 87654321-4321-8765-cba9-210987654321
```


**List all steps for a specific table:**

```powershell
# List all steps registered for the account table
pacx plugin list --table account
```


**List all steps for a specific solution:**

```powershell
# List all steps from assemblies in MyCustomSolution
pacx plugin list --solution MyCustomSolution
```


**List all steps from the default solution:**

```powershell
# List all steps from assemblies in the current default solution
pacx plugin list
```


**Fuzzy search for plugin types:**

```powershell
# List all steps for plugin types containing 'Account'
pacx plugin list --class Account
```


**Get results in JSON format:**

```powershell
# List all steps for a table in JSON format
pacx plugin list --table contact --format Json
```


**Include internal system plugin steps:**

```powershell
# List all steps including internal system stages
pacx plugin list --table account --showInternalPlugins

# Or using short form
pacx plugin list --table account --all
```


### Output Information

For each plugin step, the following information is displayed:

- **Assembly**: The plugin assembly containing the step
- **Plugin Type**: The plugin class that executes the step
- **Message**: The message that triggers the step (e.g., Create, Update, Delete)
- **Table**: The primary table the step is registered for (empty for global messages)
- **Stage**: The pipeline stage (PreValidation, PreOperation, PostOperation)
- **Mode**: The execution mode (Sync or Async)
- **Rank**: The execution order within the same stage (lower numbers execute first)
- **Status**: Whether the step is Active or Inactive
- **Images**: Pre/Post image configuration ("pre", "post", "pre/post", or empty)
- **In Solution**: Only shown when using solution-based filtering - indicates if the step itself is a component of the specified solution


If you specify `--format JsonFull`, also the following items are displayed:

- **Filtering Attributes**: The filter attributes for the step (if any)
- **Images**: Detailed pre/post image configuration including attributes and entity aliases


### Sorting Logic

When filtering by table (`--table`), results are sorted by:

- 1. **Message** (alphabetically)
- 2. **Mode** (Sync steps first, then Async steps)
- 3. **Stage** (PreValidation, PreOperation, PostOperation)
- 4. **Rank** (execution order within the same stage)
- 5. **Plugin Type Name** (alphabetically)


### Important Notes

- Filter parameters are mutually exclusive - specify only one at a time
- Plugin type search supports partial matching - be specific if multiple matches are found
- Table filtering shows all plugin steps for that table across all assemblies and plugin types
- Solution filtering shows steps from assemblies that are components of the specified solution
- When no filter is specified, the current default solution is used automatically
- The 'In Solution' column only appears when using solution-based filtering
- The command shows both active and inactive plugin steps
- By default, only user-manageable plugin steps are shown (PreValidation, PreOperation, PostOperation stages)
- Use `--showInternalPlugins` or `--all` to include internal system plugin steps from all stages

## Arguments

| Long Name             | Short Name | Required? | Description                                                                                                                                                     | Default value | Valid values          |
|-----------------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|-----------------------|
| `assembly`            | `a`        | N         | Name or GUID of the plugin assembly to filter steps by.                                                                                                         | -             | String                |
| `class`               | `c`        | N         | Name or GUID of the plugin type to filter steps by. Names support partial matching for fuzzy search.                                                            | -             | String                |
| `table`               | `t`        | N         | Name of the table to filter steps by (e.g., account, contact). Shows all plugin steps registered for this table.                                                | -             | String                |
| `solution`            | `s`        | N         | Name of the solution to filter steps by. Shows all plugin steps from assemblies in the specified solution. If not specified, uses the current default solution. | -             | String                |
| `showInternalPlugins` | `all`      | N         | Include internal system plugin steps (all stages). By default, only user-manageable stages are shown (PreValidation, PreOperation, PostOperation).              | `False`       | true, false           |
| `format`              | `f`        | N         | Output format for the results.                                                                                                                                  | `Table`       | Table, Json, JsonFull |
