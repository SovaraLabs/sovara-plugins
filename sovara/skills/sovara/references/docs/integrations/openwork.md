---
title: "OpenWork"
description: "Record OpenWork sessions in Sovara and bring your team's lessons into every model request."
---

import { InstallWith } from "/snippets/install-with.jsx"

OpenWork runs on OpenCode, so it uses the same Sovara plugin. Add it to a workspace to record
its sessions and add your team's lessons to the model requests they apply to.

<InstallWith integration="openwork" />

## Set up

You need the OpenWork desktop app and a Sovara account.

<Steps>
  <Step title="Sign in to Sovara">
    [Install the Sovara CLI](/cli/install), then sign in:

    ```bash
    sovara login
    ```

    If your organization has its own Sovara URL, run `sovara login --url <your Sovara URL>`.
  </Step>
  <Step title="Add the plugin to your workspace">
    In the workspace folder, create `opencode.jsonc` with this content. If the file exists, add
    the `plugins` entry to it.

    ```json
    {
      "plugins": ["@sovara/opencode"]
    }
    ```
  </Step>
  <Step title="Reload">
    Run **Reload OpenCode config** from the command palette, or restart OpenWork.
  </Step>
  <Step title="Check that it works">
    Send any prompt in the workspace. In Sovara, open the project named after the workspace
    folder and select **Traces**.
  </Step>
</Steps>

<Note>
  Every session in the workspace is recorded, including prompts, replies, tool output and the
  files the agent reads. To stop, remove `@sovara/opencode` from `opencode.jsonc` and reload.
</Note>

## Choose the project

Sessions are recorded to a project named after the workspace folder. Sovara creates it on first
use if your account can create projects. To use another project, set its name in `opencode.jsonc`:

```json
{
  "plugins": [{ "package": "@sovara/opencode", "options": { "projectName": "my-project" } }]
}
```

## Use an API key instead of signing in

In OpenWork, open **Settings → Environment** and add `SOVARA_API_KEY`, plus `SOVARA_SERVER_URL`
if your organization has its own Sovara URL. An admin creates the key under
**Settings → Access tokens** in Sovara. Create the project first.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| No traces appear | Check that `sovara status` shows you are signed in, or check `SOVARA_API_KEY` if you use one. Then run **Reload OpenCode config**. |
| Lessons are never used | In the project's **Settings → Lesson retrieval**, turn on **Automatic lesson injection**. An admin also needs to set up a text generation model under **Settings → Models**, and the lesson must be applied to production. |
| Traces land in the wrong project | Set `projectName` as shown above. |
