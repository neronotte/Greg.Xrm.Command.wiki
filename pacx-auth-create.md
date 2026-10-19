Create and store authentication profiles on this computer. Can be also used to update an existing authentication profile.

## Usage

You have two alternative options to create an authentication profile:

- Providing a full Connection String
- Simply specifying an Environment URL

### Connection String

This is the preferred method for most users. Supports all authentication methods valid for your environment.
The valid options for the connection string definition are documented in this [Microsoft Learn article](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/xrm-tooling/use-connection-strings-xrm-tooling-connect)

```Powershell
auth create -n MyProfile -cs "AuthType=ClientSecret;Url=https://contosotest.crm.dynamics.com;ClientId={AppId};ClientSecret={ClientSecret}"
auth create -n MyProfile -cs "AuthType=Office365;Username=jsmith@contoso.onmicrosoft.com;Password=passcode;Url=https://contoso.crm.dynamics.com"
auth create -n MyProfile -cs "AuthType=OAuth;Username=jsmith@contoso.onmicrosoft.com;Password=passcode;Url=https://contosotest.crm.dynamics.com;AppId=51f81489-12ee-4a9e-aaae-a2591f45987d;RedirectUri=app://58145B91-0C36-4500-8554-080854F2AC97;LoginPrompt=Auto
```

### Environment URL

This is the preferred method for users who want to connect via OAuth. It will automatically use the OAuth flow to authenticate.

```Powershell
auth create -n MyProfile -env "https://contosotest.crm.dynamics.com"
```

### Client ID / Secret

This is the preferred method for non interactive authentications.

```Powershell
auth create -n MyProfile -env "https://contosotest.crm.dynamics.com" -id "1CF992AE-7203-4722-A53D-034D18C4593A"  -cs "REDACTED"
```

### How tokens are stored (OAuth profiles)

For interactive OAuth profiles PACX relies on the token cache of the Dataverse SDK (MSAL):

- Tokens are encrypted at rest using the OS secure storage: DPAPI on Windows, the Secret Service keyring on Linux, the Keychain on macOS. The cache file is `%LOCALAPPDATA%/Greg.Xrm.Command/tokenCache/msal_token_cache.bin` (on Linux it only marks the keyring entry and stays empty).
- Tokens are refreshed automatically, also while a long-running command is executing and across separate PACX commands. You sign in again only when the refresh token itself expires or is revoked.
- After the first sign-in PACX stores the signed-in user (`Username`) in the profile: the SDK needs it to find your account in the cache. A `Username` you specified yourself is never changed.
- Profiles created with older PACX versions ask you to sign in once after the upgrade; then they reuse the cache silently. The old plain-text token of the profile is deleted after that sign-in.
- SQL queries (`pacx data query` with a `SELECT` statement) authenticate to the TDS endpoint with the same, automatically refreshed token.

If no secure storage is available (e.g. headless Linux without a keyring), PACX warns you when the profile is created and keeps the previous behavior: the last access token is stored in plain text, readable only by your user, and it cannot be refreshed, so commands lasting longer than about one hour may fail. For unattended or headless scenarios prefer a Client ID / Secret or Certificate profile.

## Arguments

| Long Name       | Short Name | Required? | Description                                                                                                                                                                                         | Default value | Valid values |
|-----------------|------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|--------------|
| `name`          | `n`        | Y         | The name you want to give to this authentication profile (maximum 30 characters).                                                                                                                   | -             | String       |
| `environment`   | `env`      | N         | If you want to connect to your environment via OAuth or Client ID / Secret, specify the environment URL here.                                                                                       | -             | String       |
| `applicationId` | `id`       | N         | The Application ID (Client ID) to authenticate with when using Client ID/Secret.                                                                                                                    | -             | String       |
| `clientSecret`  | `s`        | N         | The Client Secret to authenticate with when using Client ID/Secret.                                                                                                                                 | -             | String       |
| `conn`          | `cs`       | N         | The [connection string](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/xrm-tooling/use-connection-strings-xrm-tooling-connect) that will be used to connect to the dataverse. | -             | String       |
