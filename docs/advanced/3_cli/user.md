---
description: How do I manage users using the Windmill CLI?
---

# Users management

## Listing users

The `wmill user list` command lists the users of the current workspace, with their username, email and role (`admin`, `operator` or `developer`). The CLI does not show custom [workspace roles](../../core_concepts/16_roles_and_permissions/index.mdx#workspace-roles): any role that cannot write code is listed as `operator`.
Add `--json` for machine-readable output.

```bash
wmill user list [--json]
```

Bare `wmill user` lists the users of the instance instead, and requires being a [superadmin](../../core_concepts/16_roles_and_permissions/index.mdx).

## Adding a user

The `wmill user add` command is used to add a new user to the remote server.

```bash
wmill user add <email:string> [password:string] [--superadmin] [--company <company:string>] [--name <name:string>]
```

### Arguments

| Argument   | Description                                    |
| ---------- | ---------------------------------------------- |
| `email`    | The email address of the user to be added.     |
| `password` | The password of the user to be added. Optional |

### Options

| Option         | Parameters | Description                                 |
| -------------- | ---------- | ------------------------------------------- |
| `--superadmin` |            | Specify to make the new user superadmin.    |
| `--company`    | `company`  | Specify to set the company of the new user. |
| `--name`       | `name`     | Specify to set the name of the new user.    |

### Examples

1. Create a new user with the email "example@example.com" and automatically generate a password:

```bash
wmill user add example@example.com
```

2. Create a new user with the email "example@example.com" and specify a password:

```bash
wmill user add example@example.com mypassword123
```

3. Create a new superadmin user with the email "example@example.com", a specified password, and additional information:

```bash
wmill user add example@example.com mypassword123 --superadmin --company "Acme Inc." --name "John Doe"
```

## Removing a user

The `wmill user remove` command is used to remove a user from the remote server.

```bash
wmill user remove <email:string>
```

### Arguments

| Argument | Description                                  |
| -------- | -------------------------------------------- |
| `email`  | The email address of the user to be removed. |

### Examples

1. Remove the user with the email "example@example.com"

```bash
wmill user remove example@example.com
```

## Creating a token

The wmill user create-token command allows you to create an authentication token for a user. This token can be used for subsequent authenticated requests to the API server.

```bash
wmill user create-token [--email <email:string> --password <password:string>] [--admin] [--superadmin]
```

There are two ways to create a token:

- Option 1: Specify email and password for authentication:
  Use the --email option to specify the email address of the user.
  Use the --password option to specify the password of the user.
  The command will exchange the provided credentials for a token with the API server and display the generated token.

- Option 2: Already logged in:
  If you are already logged in, you can run the command without providing email and password.
  The command will use your existing authentication credentials to create a token and display it.
  The token carries your [admin and superadmin rights](../../core_concepts/59_user_tokens/index.mdx#admin-rights) only if you pass `--admin` or `--superadmin`.

The command will display the generated token, which can be used for subsequent authenticated requests. Note that the token is not stored locally.

## Groups

The `wmill group` commands manage [workspace groups](../../core_concepts/8_groups_and_folders/index.mdx) and their members.

```bash
wmill group list
wmill group get <name>
wmill group create <name> [--summary <summary>]
wmill group delete <name>
wmill group add-user <group> <username>
wmill group remove-user <group> <username>
```

### Examples

```bash
# List all groups and create a new one
wmill group list
wmill group create data-team --summary "Data engineering"

# Manage membership
wmill group add-user data-team alice
wmill group remove-user data-team bob
```

## Audit logs

The `wmill audit` commands read from the workspace [audit log](../../core_concepts/14_audit_logs/index.mdx) ([Enterprise Edition](/pricing)).

```bash
wmill audit list [options]
wmill audit get <id>
```

### Options

| Option            | Description                                              |
| ----------------- | -------------------------------------------------------- |
| `--username`      | Filter by username.                                      |
| `--operation`     | Filter by operation (e.g. `scripts.create`).             |
| `--action-kind`   | Filter by action kind (`create`, `update`, `delete`, `execute`). |
| `--before`        | Return entries before this timestamp.                    |
| `--after`         | Return entries after this timestamp.                     |

### Examples

```bash
# Recent activity by a user
wmill audit list --username alice --after 2026-01-01

# Inspect a single event
wmill audit get 1234
```

## Tokens

The `wmill token` commands manage your own API [tokens](../../core_concepts/59_user_tokens/index.mdx).
`update-scopes` and `delete` identify a token by its prefix, the first 10 characters shown by `wmill token list`.

```bash
wmill token list [--json]
wmill token create [--label <label>] [--expiration <iso8601>] [--all-workspaces] [--admin] [--superadmin] [--scope <scope>...]
wmill token update-scopes <token_prefix> (--scope <scope>... | --clear)
wmill token delete <token_prefix>
```

`wmill token create` binds the token to the current workspace and leaves out your admin and superadmin rights unless you pass `--all-workspaces`, `--admin` or `--superadmin`.
A token bound to a workspace is refused on instance-level endpoints, so pass `--all-workspaces` for a token that runs instance commands.

`--scope` restricts the token to one [scope](../../core_concepts/59_user_tokens/index.mdx#scope-format), for example `jobs:run` or `scripts:read:f/folder/*`.
Repeat it for several scopes rather than separating them with commas.
`wmill token update-scopes` replaces all the scopes of a token with the `--scope` values given, and `--clear` removes every scope restriction instead; the token keeps its workspace binding and rights either way.

### Example

```bash
# Create a token for a CI job that can only run jobs, valid for one hour
TOKEN=$(wmill token create --label ci --expiration "$(date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%SZ)" --scope jobs:run)
...
wmill token delete "${TOKEN:0:10}"
```
