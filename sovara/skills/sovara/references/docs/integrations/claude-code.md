---
title: "Claude Code"
description: "Record Claude Code sessions in Sovara and bring your team's lessons into every prompt."
---

import { InstallWith } from "/snippets/install-with.jsx"

Install the Sovara plugin to record your Claude Code sessions, add your team's lessons to the
prompts they apply to, and work with traces and issues from Claude.

<InstallWith integration="claude-code" />

## Set up

You need Claude Code, a Sovara account and Node.js 20 or newer (`node --version`).

<Note>
  The plugin records every Claude Code session on your machine, including prompts, replies, file
  contents and command output. To stop, run `claude plugin disable sovara@sovara-plugins`.
</Note>

<Steps>
  <Step title="Sign in to Sovara">
    [Install the Sovara CLI](/cli/install), then sign in:

    ```bash
    sovara login
    ```

    If your organization has its own Sovara URL, run `sovara login --url <your Sovara URL>`.
  </Step>
  <Step title="Install the plugin">
    Run these in your terminal:

    ```bash
    claude plugin marketplace add SovaraLabs/sovara-plugins
    claude plugin install sovara@sovara-plugins
    ```

    Claude Code mentions one option that isn't set. That is the optional
    [API key](#use-an-api-key-instead-of-signing-in); you don't need it after `sovara login`.
  </Step>
  <Step title="Check that sessions are recorded">
    Start a new Claude Code session in your repository and send any prompt. Then run
    `/sovara:status` and allow the command if Claude asks. It shows the session's project and a
    link to its trace. If there is no trace link, see [Troubleshooting](#troubleshooting).
  </Step>
  <Step title="Connect Claude's Sovara tools">
    Run `/mcp`, select **plugin:sovara:sovara** and sign in. In the browser, choose the same
    organization as in `sovara login`, then give Claude access to the project `/sovara:status`
    showed: **Read** to look things up and comment on issues, or **Write** to also propose lessons.
  </Step>
</Steps>

## Commands

| Command | What it does |
| --- | --- |
| `/sovara:status` | Show the session's project, trace link and how many prompts got lessons |
| `/sovara:projects` | List the projects you gave Claude access to |
| `/sovara:use-project <name>` | Record this session to another project |
| `/sovara:find-lessons <question>` | Find your team's lessons for a question |
| `/sovara:propose-lesson <rule>` | Propose a lesson for your team to review |
| `/sovara:issues` | List the project's open issues |
| `/sovara:fix-issue <number>` | Fix an issue in this repository and comment on it |

## Choose the project

Sessions are recorded to a project named after your Git repository, or the folder outside a
repository. Sovara creates it on the first prompt if your account can create projects.

To use another project, run `/sovara:use-project <name>`. Add `--save team` to keep it for
everyone on the repository, `--save local` for only you there, or `--save user` for all your
repositories.

## Use an API key instead of signing in

Where nobody can sign in, set these before starting Claude Code:

```bash
export SOVARA_API_KEY="<your API key>"
export SOVARA_SERVER_URL="<your Sovara URL>"   # only if your organization has its own
```

An admin creates the key under **Settings → Access tokens**. Use an organization key with
**Create projects**, or create the project first.

## Update

```bash
claude plugin marketplace update sovara-plugins
claude plugin update sovara@sovara-plugins
```

Then start a new session.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| No traces appear, or `/sovara:status` shows no trace link | Check that `node --version` prints 20 or newer and `sovara status` prints `Connected to Sovara`. If it doesn't, run `sovara login`. Then start a new session. |
| Lessons are never used | In the project's **Settings → Lesson retrieval**, turn on **Automatic lesson injection**. An admin also needs to set up a text generation model under **Settings → Models**, and the lesson must be applied to production. |
| Claude can't reach a project | Allow the project in [Sovara connections](https://platform.sovara-labs.com/connect). |
| You installed Sovara from `sovara-claude-code` before | Run `claude plugin uninstall sovara@sovara-claude-code`. The plugin above replaces it. |
