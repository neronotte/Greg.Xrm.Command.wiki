List and inspect Dataverse security roles

## Commands

| Command                                                                        | Description                                                                                               |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| [**pacx security roles assign**](pacx-security-roles-assign)                   | Assign a security role directly to a user, a team, or both, skipping existing assignments.                |
| [**pacx security roles clear-privilege**](pacx-security-roles-clear-privilege) | Remove a privilege from a security role. Equivalent to set-privilege with --level null.                   |
| [**pacx security roles get-by-user**](pacx-security-roles-get-by-user)         | List the roles assigned to a user directly and through teams.                                             |
| [**pacx security roles get-privileges**](pacx-security-roles-get-privileges)   | Display a security role's table and miscellaneous privileges.                                             |
| [**pacx security roles list**](pacx-security-roles-list)                       | List the security roles defined in the environment (one row per role, business unit copies are excluded). |
| [**pacx security roles revoke**](pacx-security-roles-revoke)                   | Revoke a direct security role assignment from a user, a team, or both, skipping absent assignments.       |
| [**pacx security roles set-privilege**](pacx-security-roles-set-privilege)     | Set or remove a privilege on a security role, validating its supported access levels.                     |

