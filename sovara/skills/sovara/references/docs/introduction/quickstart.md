---
title: "Quickstart"
description: "Connect your agent to Sovara, see its first traces, and add a judge."
---

When you open [app.sovara-labs.com](https://app.sovara-labs.com) for the first time, a short
tutorial walks you through an example project. Then connect your own agent. For an enterprise
deployment, open your organization's Sovara URL instead.

## Install the Sovara CLI

Install the CLI by following [Install the CLI](https://docs.sovara-labs.com/cli/install) on the Sovara docs site.

## Sign in

The CLI opens your browser; after you sign in, type the code it shows into the terminal.

```bash
sovara login
sovara status
```

For an enterprise deployment, add your organization's Sovara URL:
`sovara login --url https://sovara.company.com`.

## Connect your agent

Run this from the folder that contains your agent:

```bash
sovara setup
```

Sovara launches Codex or Claude Code, which adds the SDK to your agent and records a sample
trace. To make the changes yourself, follow the [Python](/sdks/python/quickstart) or
[TypeScript](/sdks/typescript/quickstart) quickstart, or use an
[integration](/integrations/overview) for LangChain, OpenAI Agents and other frameworks.

<Tip>
Creating a project in the app opens the same setup: copy its prompt into Claude Code,
Cursor, Codex or Devin, and your coding agent connects your agent for you.
</Tip>

### API keys

Where nobody can sign in, such as on a production server, the SDK authenticates with an API
key. Admins create one under **Settings → Access tokens**: a project key records to that
project, and an organization key to any project in it, once the project exists. Choose its
permissions and an optional expiry, save the secret when it is shown, and set it as
`SOVARA_API_KEY` where your agent runs. To replace a key, create a new one, update your
agents, then revoke the old one.

## See your traces

Open your project and select <strong><Icon icon="play" size={14} /> Traces</strong>. Each row
is one run of your agent. Open one to see each model and tool call, with what went in and
what came out. See [Traces and Omni](/monitor/traces).

## Add your first judge

Open <strong><Icon icon="gavel" size={14} /> Judges</strong>, choose <strong><Icon icon="plus" size={14} /> New judge</strong> and describe what to catch, for
example "flag conversations where the client corrects the agent". Corrections are a good
first judge: they show where your agent is wrong without you knowing in advance what to
look for.
Omni sets up the judge; choose **Test** to try it on recent traces, then **Create judge**.

From then on, the judge checks every new run. See [Judges](/monitor/judges).
