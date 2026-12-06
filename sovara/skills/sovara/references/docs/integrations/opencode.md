---
title: "OpenCode"
description: "Bring your team's domain knowledge into OpenCode and review agent sessions together with Sovara."
---

Sovara helps teams manage domain knowledge and put it to work in AI agents.
Capture business rules, expert guidance, and lessons from experience in a shared
knowledge base. Deliver relevant knowledge to agents as they work, review how
they use it, and improve it together.

The Sovara plugin for OpenCode does two things:

- **Records sessions** in Sovara: your prompts, every model request and reply (with token
  counts), every tool call (inputs, outputs and errors), and subagents, so your team can review
  them together.
- **Adds your team's knowledge to model requests.** When the conversation matches a lesson,
  OpenCode sends that lesson to the model along with the request.

## Prerequisites

- OpenCode 2.2 to 2.4. Check with `opencode --version`; OpenCode 1.x is not supported.
- A Sovara account, and your organization's Sovara URL if you use a dedicated deployment
- To use lessons, an organization admin must configure models under **Settings → Models**,
  at least the **Fast Model** used by the default **Accuracy** retrieval setting. Retrieval
  warnings call it *Fast Helper Model*. Without it, sessions are still recorded but lessons are
  not added to requests.

## Set up

<Steps>
  <Step title="Sign in to Sovara">
    [Install the Sovara CLI](/get-started/installation), then sign in and check the connection:

    ```sh
    sovara login        # or: sovara login --url <your Sovara URL>
    sovara status       # shows the connected server
    sovara projects     # lists your projects
    ```

    The plugin uses this sign-in, so you don't need an API key on your workstation. In headless
    environments, set `SOVARA_SERVER_URL` and `SOVARA_API_KEY` instead. A project API key records
    only to its own project. With an organization API key, the project must already exist: create
    it in the web app or with `sovara projects create`. OpenCode runs sessions in a background service that keeps the environment it started
    with, so run `opencode service restart` after setting or changing these variables.
  </Step>
  <Step title="Install the plugin">
    Choose whether to record one repository or every OpenCode session on your machine.

    <Tabs>
      <Tab title="One repository">
        Add the plugin to `opencode.json` (or `opencode.jsonc`) at the root of the repository:

        ```json
        {
          "plugins": ["@sovara/opencode"]
        }
        ```

        OpenCode installs the plugin the next time it starts there. Commit the file to share the
        setup with your team; each teammate still signs in to Sovara.
      </Tab>
      <Tab title="All repositories">
        ```sh
        opencode plugin add @sovara/opencode
        ```

        <Note>
          At this scope, every OpenCode session on your machine is recorded, including
          prompts, tool inputs and outputs such as file contents and command output, and replies.
        </Note>
      </Tab>
    </Tabs>

    Run `opencode service restart` so OpenCode's background service loads the plugin. To stop
    recording, remove `@sovara/opencode` from `opencode.json`, or run
    `opencode plugin remove @sovara/opencode` for the machine-wide install.
  </Step>
</Steps>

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

Create the project and add a lesson. The rule below is only an example. CLI edits are saved as a
proposal, so apply it with the `proposal_id` from the JSON output. In the web app, add lessons
under **Lessons**, save your changes and select **Apply to production**.

```sh
sovara projects create --name loan-calc-demo

sovara lessons create --project-id loan-calc-demo \
  --title "Swiss mortgage affordability rule" \
  --when-to-use "Questions about mortgage payments or loan affordability" \
  --content "Test affordability at an imputed 5% rate plus 1% maintenance; housing cost must stay at or below 1/3 of gross income. Quote amounts in CHF."

sovara lessons proposals apply <proposal-id> --project-id loan-calc-demo
```

Start OpenCode in `loan-calc-demo` and ask:

> I want a CHF 800,000 mortgage on a CHF 1M flat at 1.8% over 25 years. Use `loan.py` to work out
> the monthly payment and check affordability, then add a `unittest` test for it.

OpenCode applies the 5% and one-third rule from the lesson, although the prompt doesn't mention
it. Review the session under **Traces** in the `loan-calc-demo` project, or from the CLI:

```sh
sovara traces --project-id loan-calc-demo
# List the steps, then inspect one
sovara probe <trace-id> --project-id loan-calc-demo
sovara probe <trace-id> --project-id loan-calc-demo --step 1 --preview
```

Open a model step to see the lessons it received under **Lessons applied**.

## How it works

| OpenCode event | What Sovara does |
| --- | --- |
| Prompt submitted | Starts a turn in the session's trace |
| Model request about to be sent | Retrieves matching lessons, adds them to the request as a final message, and records the request |
| Model replied | Records the reply, the tools it asked for, and token counts |
| Tool ran | Records the tool call with its input and output, or its error |
| Subagent started | Records the subagent's session as a child trace of the turn that started it |
| Session went idle | Updates the trace's latest input and output |

- **Project:** the name of the folder you start OpenCode in. With `sovara login`, a missing
  project is created on first use if your account can create projects. To record to another
  project, pass its name to the plugin in `opencode.json`:

  ```json
  {
    "plugins": [{ "package": "@sovara/opencode", "options": { "projectName": "my-project" } }]
  }
  ```

  Setting `SOVARA_PROJECT` before `opencode service restart` also works, for every folder.

- **Continuing** a session (`opencode --continue` or `--session`) continues the same trace.
- **Retries:** when OpenCode retries a failed model request, the failed attempt is recorded with
  its error, followed by the retry.
- **Overhead:** each model request waits briefly while Sovara looks up matching lessons.
  Recording tool calls adds very little.
- **Availability:** if Sovara is unreachable, OpenCode works as normal and the rest of that
  prompt's work isn't recorded; the next prompt tries again. A server that stops responding can
  delay one model request per prompt by a few seconds.

Lessons are added to each model request but not saved in the OpenCode session, so later requests
don't repeat them. Compaction and title generation are not recorded. Sessions are recorded as
conversations rather than HTTP model calls, so **Rerun** is not available on their steps.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| No traces appear | Run `sovara status` and `sovara projects`. If the sign-in expired or points to the wrong server, run `sovara login` again. Check that `opencode --version` is between 2.2 and 2.4, and run `opencode service restart` after installing the plugin or changing `SOVARA_*` variables. To see the plugin's errors, run `opencode run --standalone --print-logs "hello"` in the repository and look for `[sovara]` lines. |
| Lessons are never used | Run `sovara lessons retrieve --project-id <project> "<your prompt>"`. A *required retrieval models have not been verified* warning means an admin must configure **Settings → Models**. Also check that **Automatic lesson injection** is on in the project's **Settings → Lesson retrieval**, and that the lesson's proposal was applied to production. If retrieval returns no lessons and no warning, broaden the lesson's **When to use** description. |
| Traces land in the wrong project | Set `projectName` in the plugin options in `opencode.json`. |
