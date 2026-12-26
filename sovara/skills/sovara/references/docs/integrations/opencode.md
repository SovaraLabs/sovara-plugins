---
title: "OpenCode"
description: "Record OpenCode sessions in Sovara and bring your team's lessons into every model request."
---

import { InstallWith } from "/snippets/install-with.jsx"

Install the Sovara plugin to record your OpenCode sessions, including subagents, and add your
team's lessons to the model requests they apply to.

<InstallWith integration="opencode" />

## Set up

You need a Sovara account and OpenCode 2.2 or newer (`opencode --version`).

<Steps>
  <Step title="Sign in to Sovara">
    [Install the Sovara CLI](/cli/install), then sign in:

    ```bash
    sovara login
    ```

    If your organization has its own Sovara URL, run `sovara login --url <your Sovara URL>`.
  </Step>
  <Step title="Install the plugin">
    <Tabs>
      <Tab title="All repositories">
        ```bash
        opencode plugin add @sovara/opencode
        ```
      </Tab>
      <Tab title="One repository">
        Add the plugin to `opencode.json` at the root of the repository. Commit the file to share
        it with your team.

        ```json
        {
          "plugins": ["@sovara/opencode"]
        }
        ```
      </Tab>
    </Tabs>
  </Step>
  <Step title="Restart OpenCode">
    ```bash
    opencode service restart
    ```
  </Step>
  <Step title="Check that it works">
    Start OpenCode in a project folder and send any prompt. In Sovara, open the project named
    after the folder and select **Traces**.
  </Step>
</Steps>

<Note>
  Sessions are recorded with their prompts, replies, file contents and command output. To stop,
  run `opencode plugin remove @sovara/opencode`, or remove the plugin from `opencode.json`.
</Note>

## Choose the project

Sessions are recorded to a project named after the folder you start OpenCode in. Sovara creates
it on first use if your account can create projects. To use another project, set its name in
`opencode.json`:

```json
{
  "plugins": [{ "package": "@sovara/opencode", "options": { "projectName": "my-project" } }]
}
```

## Use an API key instead of signing in

Where nobody can sign in, set these and run `opencode service restart`:

```bash
export SOVARA_API_KEY="<your API key>"
export SOVARA_SERVER_URL="<your Sovara URL>"   # only if your organization has its own
```

An admin creates the key under **Settings → Access tokens**. Create the project first.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| No traces appear | Check that `sovara status` shows you are signed in, then run `opencode service restart`. To see the plugin's errors, run `opencode run --standalone --print-logs "hello"` and look for `[sovara]`. |
| Lessons are never used | In the project's **Settings → Lesson retrieval**, turn on **Automatic lesson injection**. An admin also needs to set up a text generation model under **Settings → Models**, and the lesson must be applied to production. |
| Traces land in the wrong project | Set `projectName` as shown above. |
