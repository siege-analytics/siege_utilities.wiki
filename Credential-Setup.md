# Credential Setup

siege_utilities never hardcodes credentials. The `CredentialManager` resolves secrets through a fallback hierarchy, trying each backend in order until one succeeds.

## The Fallback Hierarchy

By default, credentials are resolved in this order:

1. **Local files** -- JSON credential files in known directories
2. **Environment variables** -- the standard approach for CI and containers
3. **1Password CLI** (`op`) -- secure storage, preferred when `siege_zsh` is available
4. **Apple Keychain** -- macOS only, via the `security` command
5. **Interactive prompt** -- last resort, asks the user

```python
from siege_utilities.config.credential_manager import CredentialManager

cm = CredentialManager()

# Tries each backend in order until one returns a value
api_key = cm.get_credential(
    service="google-analytics",
    username="my-project",
    field="client_secret",
)
```

If no backend has the credential, `CredentialNotFoundError` is raised with a per-backend attempt log telling you exactly what was tried and why each failed.

## Environment Variables

The simplest setup. Set variables before running your code:

```bash
# Database credentials
export POSTGRES_PASSWORD="your-password"
export POSTGRES_HOST="localhost"

# API keys
export CENSUS_API_KEY="your-census-key"
export GOOGLE_ANALYTICS_CLIENT_ID="your-client-id"
export GOOGLE_ANALYTICS_CLIENT_SECRET="your-client-secret"
```

The credential manager constructs environment variable names from the service and field names, trying `{SERVICE}_{FIELD}`, `{SERVICE}_{USERNAME}_{FIELD}`, and `{FIELD}_{SERVICE}` (all uppercased). For service `postgres` and field `password` it looks for `POSTGRES_PASSWORD`; there is no `SIEGE_` prefix.

## 1Password CLI Integration

The preferred approach when you have 1Password set up. Install the CLI:

```bash
# macOS
brew install 1password-cli

# Verify it works
op account list
```

The credential manager calls `op` to retrieve items from your vault:

```python
cm = CredentialManager(
    default_vault="Private",           # 1Password vault to search
    default_account="my-account",      # Optional: 1Password account shorthand
)

# Retrieves the "password" field from the "postgres-prod" item in your vault
db_password = cm.get_credential(
    service="postgres-prod",
    username="analyst",
    field="password",
)
```

You can override the vault and account per-call:

```python
api_key = cm.get_credential(
    service="census-api",
    username="default",
    field="api_key",
    vault="Work",
    account="work-account",
)
```

## siege_zsh Integration

`siege_zsh` is the Siege Analytics shell environment, and it is a *reference*
setup, not a runtime dependency. siege_utilities does not special-case or detect
it. What siege_zsh does is pre-populate the things the credential manager already
reads:

- Environment variables are exported by `siege_zsh` shell functions
- The 1Password CLI is configured and authenticated
- Credential files are placed where the manager looks for them

Because the credential manager just reads env vars, `op` state, and credential
files, it behaves identically with or without siege_zsh. There is no siege_zsh
code path in the library -- the fallback to env vars or prompts is the same
either way.

## Local Credential Files

The credential manager searches these directories for JSON credential files:

1. `./credentials/` (current working directory)
2. `~/.siege_utilities/credentials/` (user home)
3. Any paths configured in your user config

```python
cm = CredentialManager(
    credential_paths=["/path/to/extra/credentials"],
)
```

Credential files should be JSON with service-specific structure. For Google Analytics service accounts:

```python
from siege_utilities.config.credential_manager import (
    store_ga_service_account_from_file,
    get_ga_service_account_credentials,
)

# Store a service account JSON file
store_ga_service_account_from_file("/path/to/service-account.json")

# Later, retrieve it
creds = get_ga_service_account_credentials()
```

## Databricks Secret Scopes

When running on Databricks, use secret scopes instead of environment variables:

```python
from siege_utilities.databricks.secrets import (
    get_runtime_secret,
    put_secret,
    ensure_secret_scope,
    runtime_secret_exists,
)
from siege_utilities.databricks.auth import get_workspace_client

wc = get_workspace_client()

# Ensure the scope exists (the workspace client is required)
ensure_secret_scope("siege-analytics", wc)

# Store a secret (scope, key, value, workspace_client)
put_secret("siege-analytics", "census-api-key", "your-key", wc)

# Retrieve it (runtime read; no client needed inside a Databricks job)
api_key = get_runtime_secret("siege-analytics", "census-api-key")
```

See [[Databricks Guide]] for more on Databricks-specific credential management.

## Google Analytics Credentials

The credential manager has specialized support for Google Analytics:

```python
from siege_utilities.config.credential_manager import (
    store_ga_credentials_from_file,
    get_ga_credentials,
    get_google_service_account_from_1password,
    get_google_oauth_from_1password,
    create_temporary_service_account_file,
)

# Store OAuth credentials from a downloaded JSON file
store_ga_credentials_from_file("/path/to/client_secrets.json")

# Retrieve stored credentials
creds = get_ga_credentials()

# Or pull from 1Password directly
sa_creds = get_google_service_account_from_1password(item_title="GA Service Account")
oauth_creds = get_google_oauth_from_1password(item_title="GA OAuth")

# Create a temporary file from 1Password credentials (useful for libraries
# that require a file path rather than a dict). This returns a plain path
# string and does NOT clean up after itself -- the file holds an unencrypted
# private key, so you must delete it yourself when done.
import os

tmp_path = create_temporary_service_account_file(sa_creds)
try:
    # ... hand tmp_path to the library that needs a file path ...
    pass
finally:
    os.unlink(tmp_path)   # do not leave the service-account key on disk
```

## Checking Credential Status

See which backends are available and what credentials can be found:

```python
from siege_utilities.config.credential_manager import credential_status

status = credential_status()
# Returns a report of available backends and configured credentials
```

## Customizing Backend Priority

Change the order backends are tried:

```python
# Skip prompts entirely -- fail rather than ask
cm = CredentialManager(backend_priority=["1password", "env", "files"])

# Only use environment variables
cm = CredentialManager(backend_priority=["env"])
```

## Security Notes

- The credential manager redacts likely-secret values from log output (hex strings 32+ chars, JWTs, base64 tokens, anything after `token=`/`secret=`/`password=`)
- Credential files in `~/.siege_utilities/credentials/` should have restricted permissions (`chmod 600`)
- Never commit credential files to git. The `.gitignore` should exclude `credentials/` directories
