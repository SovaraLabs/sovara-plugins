---
title: "Claude Code"
description: "Bring your team's domain knowledge into Claude Code and review agent sessions together with Sovara."
---

The Sovara plugin for Claude Code:

- **Connects Claude to Sovara.** Claude can find lessons, inspect traces, work on issues and
  propose lesson changes through Sovara's [MCP tools](/mcp/tools), guided by the Sovara skill.
- **Records sessions** in Sovara: your prompts, every tool call (inputs, outputs and errors),
  and each reply with its model and token usage, so your team can review them together.
- **Adds your team's knowledge to prompts.** When a prompt matches a lesson, Claude receives that
  lesson as extra context before it answers.

## Prerequisites

- Claude Code
- Node.js 20 or newer on your `PATH`, for recording and the slash commands. Without it, Claude's
  Sovara tools and skill still work.
- A Sovara account
- To use lessons, an organization admin must configure models under **Settings → Models**,
  at least the **Fast Model** or **Smart Model**. The project's **Retrieval** setting
  (Balanced by default) picks lessons and falls back to the other model. Without either,
  sessions are still recorded but lessons are not added to prompts.

## Set up

<Steps>
  <Step title="Install the plugin">
    In Claude Code, run `/plugin`, open **Discover**, search for **Sovara** and install it.
  </Step>
  <Step title="Connect to Sovara">
    Run `/mcp`, select **sovara** and sign in with your Sovara account. Choose the projects
    Claude may use. This connects Sovara's tools.
  </Step>
  <Step title="Sign in for recording">
    Recording uses the first of these that is set up:

    1. `SOVARA_API_KEY` in the environment you start Claude Code from.
    2. The plugin's **Sovara API key** setting. Claude Code asks for it when you install or
       enable the plugin and stores it in its credential store; change it later with
       `/plugin`. An admin creates the key under **Settings → Access tokens**. Use an
       organization key with **Create projects**, so a repository's first session creates its
       project.
    3. The Sovara CLI's sign-in, `sovara login`. With it, a missing project is created on first
       use if your account can create projects.

    With none of these, sessions aren't recorded. On a dedicated Sovara deployment, also set
    `SOVARA_SERVER_URL` to your Sovara URL, or sign in with `sovara login --url <your Sovara URL>`.
  </Step>
</Steps>

If you used the earlier Sovara plugin from the `sovara-claude-code` marketplace, uninstall it
with `/plugin`; otherwise each session is recorded twice.

Restart Claude Code so the hooks take effect. To stop recording, disable or uninstall the
plugin with `/plugin`.

<Note>
  While the plugin is enabled, every Claude Code session on your machine is recorded, including
  prompts, tool inputs and outputs such as file contents and command output, and replies.
</Note>

## Try it

Create a small repository:

```sh
mkdir loan-calc-demo && cd loan-calc-demo && git init
cat > loan.py <<'EOF'
def monthly_payment(principal, annual_rate, years):
    r, n = annual_rate / 12, years * 12
    return principal / n if r == 0 else principal * r / (1 - (1 + r) ** -n)

if __name__ == "__main__":
    print(round(monthly_payment(500_000, 0.02, 25), 2))
EOF
```

Start Claude Code in `loan-calc-demo` and send any prompt, such as `hi`. Sovara creates the
`loan-calc-demo` project for the session. Then, in
[Sovara connections](https://platform.sovara-labs.com/connect), give the connection access to
`loan-calc-demo`; Claude's Sovara tools only reach projects you allow.

Save an example rule as a lesson:

> /sovara:propose-lesson Test mortgage affordability at an imputed 5% rate plus 1% maintenance;
> housing cost must stay at or below 1/3 of gross income. Quote amounts in CHF.

Open the proposal link Claude returns and select **Apply to production**. Then ask:

> I want a CHF 800,000 mortgage on a CHF 1M flat at 1.8% over 25 years. Use `loan.py` to work out
> the monthly payment and check affordability, then add a `unittest` test for it.

Claude applies the 5% and one-third rule from the lesson, although the prompt doesn't mention it.
Run `/sovara:status` for the session's trace link, or review it under **Traces** in the
`loan-calc-demo` project.

## Commands

| Command | What it does |
| --- | --- |
| `/sovara:status` | The session's project, trace link and how many prompts got lessons |
| `/sovara:projects` | The projects you can use, marking the current one |
| `/sovara:use-project <name>` | Record this session to another project from the next prompt; `--save local`, `team` or `user` keeps the choice for new sessions, and `--create` creates the project |
| `/sovara:find-lessons <question>` | Your team's lessons for a question |
| `/sovara:propose-lesson <rule>` | Save a rule or correction as a lesson proposal linked to the session's trace |
| `/sovara:issues` | The project's open issues |
| `/sovara:fix-issue <number>` | Fix an issue in this repository and comment on it |

## How it works

The plugin's hooks run its bundled recording program with Node.js on Claude Code's session
events:

| Claude Code event | What Sovara does |
| --- | --- |
| Session start | Chooses the project and tells Claude that lessons arrive with each prompt |
| Prompt submitted | Opens the session's trace at its first prompt, starts a turn and retrieves matching lessons, which Claude receives as extra context |
| Tool succeeded or failed | Records the tool call with its input and output, or its error |
| Claude finished replying | Records the reply with its model and token usage, then ends the turn |
| Session end | Closes the trace |

- **Project:** `SOVARA_PROJECT` if set, including from Claude Code settings saved by
  `/sovara:use-project --save`; otherwise the repository's name from its Git remote, or the
  folder you start Claude Code in.
- **Code version:** each trace records the folder Claude Code runs in and, in a Git repository,
  its commit, branch, remote URL (without credentials) and whether it has uncommitted changes.
- **Model and token usage** come from the session's transcript file, which Claude Code writes on
  your machine. The plugin keeps each session's recording state in `~/.sovara/claude-code`,
  readable only by you, and removes it after 7 days.
- **Resuming** a session (`claude --resume`) continues the same trace.
- **Overhead:** each prompt waits briefly while Sovara looks up matching lessons. Recording tool
  calls adds very little.
- **Availability:** if Sovara is unreachable or Node.js is missing, Claude Code works as normal
  and the session isn't recorded.

Sessions are recorded as conversations rather than HTTP model calls, so **Rerun** is not
available on their steps. Hooks run in Claude Code and Cowork; in Claude chat the plugin
provides the tools and skill only.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| No traces appear | Run `/sovara:status`. Check that `node --version` prints 20 or newer and that an API key or `sovara login` is set up, then restart Claude Code. With an organization API key without **Create projects**, create the project in the web app first. |
| Lessons are never used | Run `/sovara:find-lessons <your prompt>`. A *Lesson injection skipped because no text generation model is set up* warning means an admin must set up a model under **Settings → Models**. Also check that **Automatic lesson injection** is on in the project's **Settings → Lesson retrieval**, and that the lesson's proposal was applied to production. If retrieval returns no lessons and no warning, broaden the lesson's **When to use** description. |
| Commands report that a project isn't available | Claude's Sovara tools only reach the projects you allowed when you connected. Give the connection access to the project in [Sovara connections](https://platform.sovara-labs.com/connect), for example after a new repository's first session creates its project. |
| Traces land in the wrong project | Run `/sovara:use-project <name> --save team`, or set `SOVARA_PROJECT=<project-name>` before starting Claude Code. |
