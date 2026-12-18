---
title: "Install"
description: "Install the Sovara CLI and verify that it can reach Sovara."
---

The Sovara CLI is a standalone program named `sovara`.

## Install the Sovara CLI

Install the CLI by following [Install the CLI](https://docs.sovara-labs.com/cli/install) on the Sovara docs site.

## Sign in and verify

Open a new terminal after installing, then sign in and check the connection:

```bash
sovara --version
sovara login
sovara status
```

<Note>
For an enterprise deployment, use `sovara login --url https://sovara.company.com`
with your organization's Sovara URL. Without `--url`, login uses
`https://app.sovara-labs.com`.
</Note>

## Update the CLI

Check for a newer release without installing it:

```bash
sovara update --check
```

Install the latest release and refresh the assistant skill:

```bash
sovara update
```

## Next step

Run `sovara setup` from your agent's repository to have a coding assistant add
the SDK. See [Assistant skill](/cli/assistant-skill).
