Display a security role's table and miscellaneous privileges.

## Aliases

```Console
pacx security role get-privileges
pacx security roles get
pacx security role get
pacx security roles getPrivileges
pacx security role getPrivileges
```

## Usage

Inspect a role's assigned privileges (functional format is the default):

```Powershell
pacx security roles get-privileges -r "Salesperson"
```

Filter tables by a case-insensitive LIKE contains search. claim includes new_claims and new_claimresponse. A table filter suppresses miscellaneous privileges:

```Powershell
pacx security roles get -r "Salesperson" -t claim --show All -f c
```

Show tables with NO assigned privilege, plus unassigned miscellaneous privileges:

```Powershell
pacx security roles getPrivileges -r "Salesperson" -s Unassigned
```

Filter by action or technical privilege name:

```Powershell
pacx security roles get-privileges -r "Salesperson" -p Read -f number
```

| --format / -f                      | Layout        | Levels                                                |
|------------------------------------|---------------|-------------------------------------------------------|
| c, compact                         | CRWDATaS      | 0, 1, 2, 3, 4                                         |
| n, number                          | Standard grid | 0, 1, 2, 3, 4                                         |
| t, tech, technical                 | Standard grid | None, Basic, Local, Deep, Global                      |
| f, func, functional (default)      | Standard grid | None, User, Business Unit, Parent Child, Organization |
| jt, jsontech, jsontechnical        | JSON object   | None, Basic, Local, Deep, Global                      |
| jf, json, jsonfunc, jsonfunctional | JSON object   | None, User, Business Unit, Parent Child, Organization |
| jn, jsonnumeric                    | JSON object   | 0, 1, 2, 3, 4 (JSON numbers)                          |

JSON formats emit an object keyed by technical privilege names, with no command progress, role heading or result summary. Shared privileges appear once; unsupported or filtered-out actions are omitted. Table filters also suppress miscellaneous entries in JSON. Unknown depths are null.

```Powershell
pacx security roles get-privileges -r "Salesperson" --show All -f json
```

Compact positions are Create, Read, Write, Delete, Append, Append To, Assign, Share (CRWDATaS). A blank is an unsupported action; 0/None is an available but unassigned privilege; - is excluded by the privilege filter. Numeric depths follow RoleEditor, not the SDK enum. Format names are case-insensitive. The obsolete --compact flag is not accepted.

## Arguments

| Long Name   | Short Name | Required? | Description                                                                                                                                                      | Default value | Valid values              |
|-------------|------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|---------------------------|
| `role`      | `r`        | Y         | Exact root role name or GUID. Managed and unmanaged roles can be inspected.                                                                                      | -             | String                    |
| `table`     | `t`        | N         | Show tables whose logical, schema or display name contains this text (LIKE contains, case-insensitive). Hides miscellaneous privileges.                          | -             | String                    |
| `privilege` | `p`        | N         | Filter by technical privilege name or table action name (contains, case-insensitive).                                                                            | -             | String                    |
| `show`      | `s`        | N         | Assigned: tables with any granted privilege; All: all tables; Unassigned: tables with none. Also filters miscellaneous assignments.                              | `Assigned`    | Assigned, All, Unassigned |
| `format`    | `f`        | N         | c/compact, n/number, t/tech/technical, f/func/functional; JSON: jt/jsontech/jsontechnical, jf/json/jsonfunc/jsonfunctional, jn/jsonnumeric. Default: functional. | -             | String                    |
