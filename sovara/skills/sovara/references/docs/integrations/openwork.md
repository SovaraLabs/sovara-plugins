---
title: "OpenWork"
description: "Bring your team's domain knowledge into OpenWork and review agent sessions together with Sovara."
---

Sovara helps teams manage domain knowledge and put it to work in AI agents.
Capture business rules, expert guidance, and lessons from experience in a shared
knowledge base. Deliver relevant knowledge to agents as they work, review how
they use it, and improve it together.

OpenWork runs its agents on OpenCode, so it uses the [Sovara plugin for OpenCode](/integrations/opencode).
In each workspace where you add it, the plugin does two things:

- **Records sessions** in Sovara: your prompts, every model request and reply (with token
  counts), every tool call (inputs, outputs and errors), and subagents, so your team can review
  them together.
- **Adds your team's knowledge to model requests.** When the conversation matches a lesson,
  OpenWork sends that lesson to the model along with the request.

## Prerequisites

- The OpenWork desktop app, with its default OpenCode 2 engine
- A Sovara account, and your organization's Sovara URL if you use a dedicated deployment
- To use lessons, an organization admin must configure models under **Settings → Models**,
  at least the **Fast Model** used by the default **Accuracy** retrieval setting. Retrieval
  warnings call it *Fast Helper Model*. Without it, sessions are still recorded but lessons are
  not added to requests.

## Set up

<Steps>
  <Step title="Connect to Sovara">
    <Tabs>
      <Tab title="Sign in">
        [Install the Sovara CLI](/get-started/installation), then sign in and check the
        connection:

        ```sh
        sovara login        # or: sovara login --url <your Sovara URL>
        sovara status       # shows the connected server
        ```

        The plugin uses this sign-in, so you don't need an API key.
      </Tab>
      <Tab title="API key">
        In OpenWork, open **Settings → Environment**, click **Add variable**, and add:

        | Variable | Value |
        | --- | --- |
        | `SOVARA_SERVER_URL` | Your Sovara URL |
        | `SOVARA_API_KEY` | An API key from Sovara |

        Save and apply the change. A project API key records only to its own project. With an
        organization API key, the project must already exist: create it in the web app or with
        `sovara projects create`.
      </Tab>
    </Tabs>
  </Step>
  <Step title="Add the plugin to the workspace">
    Open your workspace folder and edit `opencode.jsonc` in its root. Create it if it does not
    exist:

    ```jsonc
    {
      "plugins": ["@sovara/opencode"]
    }
    ```

    If the file already has content, add the `plugins` entry next to it.
  </Step>
  <Step title="Reload">
    Run **Reload OpenCode config** from the command palette, or restart OpenWork. OpenWork
    installs the plugin and records the workspace's next session.
  </Step>
</Steps>

<Note>
  Every session in the workspace is recorded, including prompts, the contents of files and
  documents the agent reads, tool output, and replies.
</Note>

## Try it

Create a project and add a lesson. The rule below is only an example. CLI edits are saved as a
proposal, so apply it with the `proposal_id` from the JSON output. In the web app, add lessons
under **Lessons**, save your changes and select **Apply to production**.

```sh
sovara projects create --name expense-reports

sovara lessons create --project-id expense-reports \
  --title "Travel expense policy" \
  --when-to-use "Reviewing, approving or summarizing travel expenses" \
  --content "Hotel nights above CHF 250 need a manager's approval. Meals are reimbursed up to CHF 60 per day. Flag any receipt older than 90 days."

sovara lessons proposals apply <proposal-id> --project-id expense-reports
```

Create a workspace folder named `expense-reports`, add the plugin as above, and save this as
`expenses.csv` in it:

```text
date,item,amount_chf
2026-11-03,Hotel Zurich (1 night),310
2026-11-03,Dinner,72
2026-11-04,Train Zurich-Geneva,88
```

Open the workspace in OpenWork and ask:

> Review expenses.csv and tell me which items I can submit as they are.

OpenWork flags the hotel night for approval and the dinner above the daily limit, although the
prompt doesn't mention the policy. Review the session under **Traces** in the `expense-reports`
project, and open a model step to see the lesson under **Lessons applied**.

## How it works

The plugin works in OpenWork as it does in OpenCode; see
[how it works](/integrations/opencode#how-it-works) for what each step records.

- **Project:** the name of the workspace folder. With `sovara login`, a missing project is
  created on first use if your account can create projects. To record to another project, pass
  its name to the plugin:

  ```jsonc
  {
    "plugins": [{ "package": "@sovara/opencode", "options": { "projectName": "my-project" } }]
  }
  ```

- **Availability:** if Sovara is unreachable, OpenWork works as normal and the rest of that
  prompt's work isn't recorded; the next prompt tries again.

To stop recording, remove `@sovara/opencode` from the workspace's `opencode.jsonc` and run
**Reload OpenCode config**.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| No traces appear | If you signed in with the CLI, run `sovara status`; if the sign-in expired or points to the wrong server, run `sovara login` again. If you use an API key, check both variables under **Settings → Environment**. Then run **Reload OpenCode config**. |
| Lessons are never used | Run `sovara lessons retrieve --project-id <project> "<your prompt>"`. A *required retrieval models have not been verified* warning means an admin must configure **Settings → Models**. Also check that **Automatic lesson injection** is on in the project's **Settings → Lesson retrieval**, and that the lesson's proposal was applied to production. |
| Traces land in the wrong project | Set `projectName` in the plugin options in `opencode.jsonc`. |
