---
description: How do I manage workspaces using the Windmill CLI?
---

# Workspace management

Windmill CLI can be used on several workspaces from several instances. For how multi-workspace setups fit into a team collaboration workflow, see the [collaboration and deployment stages](../23_canonical_deployment_setups/index.mdx) guide, in particular [stage 4](../23_canonical_deployment_setups/index.mdx#stage-4--add-multi-workspace-promotion).

## List workspaces

You can list all the workspaces registered locally on your machine with:

```bash
wmill workspace
```

The currently selected workspace will be <ins>underlined</ins>.

### Listing remote workspaces

`wmill workspace list` queries the currently selected remote server and shows every workspace the authenticated user has access to — regardless of whether each workspace is registered locally. This is useful to discover workspaces you could add with `wmill workspace add`.

```bash
wmill workspace list
```

## Adding a workspace

<video
    className="border-2 rounded-xl object-cover w-full h-full"
    autoPlay
    muted
    src="/videos/cli_add_workspace.mp4"
    controls
/>
<br/>

The wmill CLI is capable of handling working with many remotes & workspaces.
Each combination of remote & workspace is registered with together with a name
locally using:

```bash
wmill workspace add [workspace_name] [workspace_id] [remote]
```

You can login to the workspace with a token or directly from browser.
A browser login creates a [token](../../core_concepts/59_user_tokens/index.mdx) that expires after 30 days by default; to replace it, [sign in again](#sign-in-again).
The browser login opens the Windmill UI on the remote, so pass `--token` when the remote is an [API base url](../18_instance_settings/index.mdx#api-base-url) that does not serve the UI.

The new workspace will automatically be [switched](#switch-workspaces) to.

### Arguments

| Argument         | Description                                                                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspace_name` | The name of the workspace. Note: This is a name used to refer this workspace locally on your machine. It can be same or different from your remote instance |
| `workspace_id`   | The ID of the workspace.remote. The workspace ID is displayed in the switch workspace menu.                                                                 |
| `remote`         | The base URL of the Windmill installation (e.g., https://app.windmill.dev or https://your-windmill-instance.com).                                          |

### Options

| Option                    | parameter          | Description                                                                                                                                            |
| ------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `-c`, `--create`          | None               | Create the workspace if it does not exist.                                                                                                             |
| `--create-workspace-name` | `<workspace_name>` | Specify the workspace name. Ignored if `--create` is not specified or the workspace already exists. Defaults to the workspace ID.                      |
| `--create-username`       | `<username>`       | Specify your own username in the newly created workspace. Ignored if `--create` is not specified or the workspace already exists. Defaults to "admin". |

### Examples

1. Prompts for the workspace name, ID, and remote URL.

```bash
wmill workspace add
```

2. Adds a workspace with the name "MyWorkspace", ID "workspace123", and base URL of the Windmill installation "https://example.com".

```bash
wmill workspace add MyWorkspace workspace123 https://example.com
```

1. This command creates a workspace with the name "MyWorkspace2," using the provided username "john.doe."

```bash
wmill workspace add --create --create-workspace-name MyWorkspace2 --create-username john.doe
```

## Sign in again

`wmill workspace login` replaces the token of a workspace profile with a fresh one, for example to extend a token that is about to expire.

```bash
wmill workspace login [workspace_name]
```

It uses the active profile when no `workspace_name` is given, and accepts `--token` instead of the browser login.
The previous token is revoked only if the CLI's browser login created it and no other local profile still uses it, so a token you pasted yourself is kept.

## Switch workspaces

The wmill workspace switch command allows you to switch to another workspace. It requires specifying the target workspace as a positional argument and performs the necessary operations to switch to that workspace. Here is the documentation for the wmill workspace switch command:

```bash
wmill workspace switch <workspace_name>
```

### Arguments

| Argument         | Description                             |
| ---------------- | --------------------------------------- |
| `workspace_name` | The name of the workspace to switch to. |

### Examples

1. Switch to the workspace named "MyWorkspace".

```bash
 wmill workspace switch MyWorkspace
```

## Selected workspace

The currently selected workspace will be used for all operations. This workspace
is <ins>underlined</ins> in the [list of workspaces](#list-workspaces).

## Removing a workspace

The `wmill workspace remove` command allows you to remove a workspace from the CLI.

```bash
wmill workspace remove <workspace_name>
```

### Arguments

| Argument         | Description                          |
| ---------------- | ------------------------------------ |
| `workspace_name` | The name of the workspace to remove. |

### Examples

1. Remove the workspace named "MyWorkspace".

```bash
wmill workspace remove MyWorkspace
```

:::tip Get help

At any point you can ask help with the command `-h` after a given instruction to see the list of options & commands.

Example here just using `wmill -h`:

<br/>

![CLI help](./cli_help.png.webp)

:::

## whoami

The wmill workspace whoami command allows you to display the currently active user and the active workspace.

```bash
wmill workspace whoami
```

## Workspace settings

The [workspace settings](../../core_concepts/44_workspace_settings/index.mdx#yaml-mode) of the active workspace can be read and applied as one document, in the layout of the `settings.yaml` that [`wmill sync`](./sync.mdx) keeps with `--include-settings`.
Both commands require workspace admin rights.

```bash
wmill workspace get-settings > settings.yaml
# edit settings.yaml
wmill workspace apply-settings settings.yaml
```

`get-settings` prints the document as YAML, with secrets shown as `__SENSITIVE_AND_UNCHANGED__`.
`--encrypted` writes them encrypted with the [workspace key](#managing-encryption-keys) instead, and `--json` prints JSON.

`apply-settings` shows each change and asks before applying it.
Only the keys the file states are changed, a key set to `null` is cleared, and a secret left as `__SENSITIVE_AND_UNCHANGED__` keeps its stored value.
`--replace` also clears the settings the file omits, as `wmill sync push` does, `--dry-run` only shows the changes, and `--yes` applies without asking.

Both commands call `/api/w/{workspace}/workspaces/settings_document`, which you can also call with an admin [token](../../core_concepts/59_user_tokens/index.mdx).

## Slack integration

### Connect

Non-interactively connect Slack to the active workspace using a pre-minted bot token (`xoxb-…`) obtained at [api.slack.com/apps](https://api.slack.com/apps). Produces the same DB state as the UI OAuth flow: `workspace_settings` fields, `g/slack` group, `slack_bot` folder, and the encrypted bot token variable + resource at `f/slack_bot/bot_token`.

```bash
wmill workspace connect-slack \
  --bot-token <xoxb-…> \
  --team-id <T…> \
  --team-name "<team name>"
```

Admin-only. Idempotent: re-running with the same arguments is a no-op; a different `team-id` rewrites the binding in place.

To get the `team-id` and `team-name` from the token, call Slack's `auth.test`:

```bash
curl -s -X POST https://slack.com/api/auth.test \
  -H "Authorization: Bearer xoxb-YOUR-TOKEN"
```

For more context (scopes, instance-level counterpart, workspace-level OAuth override), see the [Slack integration doc](../../integrations/slack.mdx#action-on-windmill-from-slack).

### Disconnect

```bash
wmill workspace disconnect-slack
```

Clears `slack_team_id` and `slack_name` on the active workspace. Does NOT remove the bot token variable/resource/folder/group — delete those from your local sync folder and run `wmill sync push` to tear them down. Does NOT remove the workspace-level OAuth override — set `slack_oauth_client_id` / `slack_oauth_client_secret` to `""` in `settings.yaml` and push.

## Managing encryption keys

All [secrets](../../core_concepts/2_variables_and_secrets/index.mdx#secrets) of a workspace are [encrypted](../../core_concepts/30_workspace_secret_encryption/index.mdx) with a symmetric key unique to that workspace. This key is generated when the workspace is created and is stored in the database in the workspace_settings.

### Encryption key during instance sync

The workspace encryption key is migrated along with the workspace. During the [push process](./sync.mdx#pushing-an-instance), you will be prompted to decide whether to re-encrypt the secrets of the workspace on the remote instance. In the case of instance migration, it is recommended to select "no" as the secrets are already encrypted with the correct key.

### Encryption key during workspace sync

When [synchronizing workspaces](./sync.mdx), the `--include-key` option should be used to ensure the encryption key is also included in the sync process. This is essential for maintaining the security and integrity of encrypted data as it moves between environments.

This option prompts you to confirm if the encryption key should be replaced or retained. Make an informed choice based on whether the destination environment requires a new key or should continue using the existing key.

## Schedule enable/disable

The `wmill schedule enable` and `wmill schedule disable` commands are a quick way to toggle a schedule on or off without editing the corresponding YAML file and running `wmill sync push`.

```bash
wmill schedule enable <path>
wmill schedule disable <path>
```

### Example

```bash
# Pause a nightly job during a maintenance window, then re-enable it
wmill schedule disable f/reports/nightly_etl
wmill schedule enable f/reports/nightly_etl
```