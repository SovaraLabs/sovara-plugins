---
title: "Pi"
description: "Record Pi sessions in Sovara and bring your team's lessons into Pi."
---

import { InstallWith } from "/snippets/install-with.jsx"

Install the Sovara extension to record your Pi sessions, including subagents, and add your team's
lessons as you work.

<InstallWith integration="pi" />

## Set up

You need Pi, a Sovara account and Node.js 24.22.1 or newer (`node --version`).

<Steps>
  <Step title="Sign in to Sovara">
    [Install the Sovara CLI](/cli/install), then sign in:

    ```bash
    sovara login
    ```

    If your organization has its own Sovara URL, run `sovara login --url <your Sovara URL>`.
  </Step>
  <Step title="Install the extension">
    ```bash
    pi install npm:@sovara/pi
    ```
  </Step>
  <Step title="Check that it works">
    Start `pi` in your project folder and send any prompt. Then run `/sovara` to see the
    connection, project and recording status.
  </Step>
</Steps>

<Note>
  Pi sessions are recorded with their prompts, replies and tool output. To stop, run
  `pi remove npm:@sovara/pi`.
</Note>

## Choose the project

Sessions are recorded to a project named after the folder you start Pi in. To use another
project, add `.pi/sovara.json` to the folder:

```json
{ "projectName": "my-project" }
```

## Troubleshooting

| Problem | What to do |
| --- | --- |
| No traces appear | Run `/sovara` in Pi. If you aren't signed in, run `sovara login`, then `/reload` in Pi. |
| Lessons are never used | In the project's **Settings → Lesson retrieval**, turn on **Automatic lesson injection**. An admin also needs to set up a text generation model under **Settings → Models**, and the lesson must be applied to production. |
| Subagents don't appear | Use the same `@sovara/pi` version for the parent and its subagents. |
