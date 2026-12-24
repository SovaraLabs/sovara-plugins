---
name: optimizing-agents
description: Use when recording Sovara agent traces, inspecting trace steps, reading trace logs, annotating traces, creating/managing lessons, or tracking follow-up work in Sovara project issues.
---

# Optimizing agents with Sovara

Use this workflow to record a trace, inspect what happened, rerun one LLM step when a focused edit would answer a concrete question, label useful traces, and turn repeatable knowledge into lessons that Sovara can inject into future context.

These workflows also apply through connected MCP tools; follow the MCP guidance
in [SKILL.md](SKILL.md) and use the advertised tool schemas. The shell examples
below are the CLI path. For exact CLI flags or output shapes, load
[references/cli-reference.md](references/cli-reference.md).

## Quick Loop

1. Record or locate a trace.
2. Inspect the trace-step overview before opening full step payloads.
3. Use logs for stdout/stderr questions.
4. Rerun one LLM step only when a small input edit is the right experiment.
5. Annotate important traces.
6. Create or update lessons only after identifying a reusable lesson.
7. Create or update a project issue only when the human asks to track concrete follow-up work.
8. Rerun and compare the new trace before claiming the lesson improved behavior.

## Gotchas

Read these once before working through the rest of this file. They defy reasonable assumptions and cause most failed traces.

- **Run the agent with its normal command.** Do not use the deprecated `sovara record`
  wrapper. Find the trace ID with `sovara traces` or from the SDK trace context.
- **`--preview` is for selected step snapshots.** Use it with `--step` or `--steps` when you need truncated payloads instead of the full values.
- **Use step refs, not step UUIDs.** Step refs such as `3.2` are the handles probe output shows.
- **Step rerun needs a provider replay key.** The key is saved as the organization's shared key for that provider, which Sovara also uses for its own calls to that provider in projects without their own key. Have the user put it in a variable named for Sovara, such as `SOVARA_REPLAY_ANTHROPIC_KEY`, then run `sovara replay-keys set <provider> --project-id PROJECT --api-key-env <ENV_VAR>` or use `--api-key-stdin`. Do not read the provider's usual variable, such as `ANTHROPIC_API_KEY`, and never pass raw API keys as command-line arguments or write them into prompts.
- **`sovara rerun` is for LLM calls only.** Inspect tool calls and custom traced functions with `probe`; rerun the full agent when behavior depends on external tool state.
- **Select a trace by its displayed ID or a unique prefix.** Include `--project-id PROJECT` when using your own SDK identifier.
- **SDK code owns project identity.** The CLI and working directory do not select a project. Read the matching bundled SDK usage guide for the current client contract.
- **Sovara records supported LLM, framework-tool, and MCP calls automatically; uncaptured custom work needs explicit tracing.** Trace important retrieval, database, or domain-tool dispatch chokepoints so they appear in `probe`; read the matching bundled SDK usage guide for exact syntax.
- **The Sovara CLI is not bundled with the Python SDK or `@sovara/sdk`.** It is a standalone binary; users must install it separately. See the bundled [CLI installation guide](references/docs/cli/install.md).
- **Preserve lesson provenance.** When a lesson comes from a concrete step, pass `--step <step_ref>` with `--trace-id <trace_id_or_prefix>` and the required project selector. Omit the trace selector and step when there is no concrete source. Updates preserve existing provenance when these flags are omitted.

## Record Traces

Instrument the agent with the matching SDK first and run it with its normal
command. Then find the new trace:

```bash
sovara traces --project-id PROJECT --name "<trace name>" --limit 5
```

The newest trace is listed first. When several agents record to the project at
once, rely on the trace ID instead: the SDK trace context yields it (`with client.trace(...) as trace_id`
in Python, `getTraceId()` in TypeScript), which the agent can print or log.

## Inspect Traces

Start with a compact trace-step overview:

```bash
sovara probe <trace_id_or_prefix>
sovara probe <trace_id_or_prefix> --range :20
```

The overview lists only the immediate steps in its current scope. Subtraces are
collapsed rows with their persisted summaries. Open nested subtraces one level at
a time with their dotted step refs:

```text
root
├── 1
├── 2
└── 3 subtrace
    ├── 3.1
    └── 3.2 subtrace
        ├── 3.2.1
        └── 3.2.2
```

```bash
sovara probe <trace_id_or_prefix> --scope 3 --range :20
sovara probe <trace_id_or_prefix> --scope 3.2 --range :20
```

The first scoped command returns `3.1` and `3.2`; the second returns `3.2.1`
and `3.2.2`.

Use `step_ref` values from the overview when drilling into details:

```bash
sovara probe <trace_id_or_prefix> --step 2 --preview
```

Use `--key-regex` for targeted full values instead of dumping entire payloads. Key
filters use RE2 syntax (no lookarounds or backreferences):

```bash
sovara probe <trace_id_or_prefix> --step 2 --input --key-regex "body.max_tokens$"
```

For LLM steps, inspection returns the actual input sent to the model, including
the supplementary user message containing lessons applied to that step. Use a
targeted key regex when you only need one input field.

Use `step-overview` for a semantic summary of an LLM step. It uses the configured
Fast Model and may consume model quota; inspect tool steps with `probe`.

```bash
sovara step-overview <trace_id_or_prefix> --step 2
```

Use logs for captured stdout/stderr:

```bash
sovara logs <trace_id_or_prefix> --tail 40
sovara logs <trace_id_or_prefix> --grep "Cache miss" --context 2 --line-numbers
```

## Rerun One LLM Step

Use step rerun to test a focused prompt or parameter edit without rerunning the
whole agent. Start by inspecting the trace and the exact input keys:

```bash
sovara probe <trace_id_or_prefix>
sovara probe <trace_id_or_prefix> --step <step_ref> --input --key-regex "body"
```

Configure the provider replay key if it is not already saved. Sovara saves it as the
organization's shared key for that provider; the user sets it in a variable named for Sovara:

```bash
sovara replay-keys list --project-id PROJECT
sovara replay-keys set anthropic --project-id PROJECT --api-key-env SOVARA_REPLAY_ANTHROPIC_KEY
sovara replay-keys set palantir --project-id PROJECT --api-key-env SOVARA_REPLAY_PALANTIR_TOKEN
```

Then rerun the LLM step:

```bash
sovara rerun <trace_id_or_prefix> --step <step_ref>
sovara rerun <trace_id_or_prefix> --step <step_ref> --proposal <proposal_id>
sovara rerun <trace_id_or_prefix> --step <step_ref> --disable-lesson-injection
sovara rerun <trace_id_or_prefix> --step <step_ref> --set-json body.max_tokens=512
sovara rerun <trace_id_or_prefix> --step <step_ref> --set-file body.system.0.text=prompt_variant.txt
sovara rerun <trace_id_or_prefix> --step <step_ref> --set-json 'body.messages.24={"role":"user","content":"Now check the totals."}'
sovara rerun <trace_id_or_prefix> --step <step_ref> --lesson-scope billing --lesson-scope shared/policies
```

Use `--set KEY=VALUE` for string edits, `--set-json KEY=JSON` for numbers and
booleans, and `--set-file KEY=PATH` for larger text. Edit keys shown by `probe`,
keeping each value's type, or append to a list by setting its next index (24 for
a list of 24 messages) to a JSON value; other keys are rejected. Indexes count
what `probe` shows, including an injected lessons message, which cannot be edited.
Every rerun starts from the recorded call that `probe --step` shows, not from an
earlier rerun or an edit saved in the app, so variants compare directly; its result
replaces the earlier one.
Reruns perform current lesson retrieval by default. Use
`--disable-lesson-injection` for the comparison trace without retrieving or
injecting lessons at the selected step. Read the returned `lesson_retrieval` snapshot
instead of inferring retrieval behavior from the replayed prompt.
Use `--lesson-scope PATH` (repeatable, `/` for all lessons) to retrieve from other
folders than the recorded step did; through MCP, pass `lesson_scope: ["PATH"]` in
the body. A failed retrieval, such as a missing folder, stops the rerun.
Use `--proposal ID` to test the proposal merged into current production without
applying it. This includes proposed lesson and retrieval configuration changes;
merge conflicts are rejected before replay. Each successful preview preserves
the source step and returns a separate `rerun_id` plus
`lesson_retrieval.lesson_source` with the proposal, revisions, and corpus hash.
The proposal must belong to the trace's project. Editor access and a server with
proposal rerun support are required. Do not combine it with
`--disable-lesson-injection`. Through MCP, call `rerun` with
`body: {"step_ref": "3", "proposal_id": "<proposal_id>"}` and the trace ID.
If the command says the step is not replayable, inspect it with `probe` and run
the full agent instead.

## Annotate Traces

List traces needing annotation and annotated examples:

```bash
sovara traces --project-id "support-agent" --annotation needed --limit 5
sovara traces --project-id "support-agent" --annotation annotated --limit 5
```

Narrow large projects with the same filters as the UI. Discover tag IDs first;
the list responses also expose available code versions.

```bash
sovara tags list --project-id "support-agent"
sovara traces --project-id "support-agent" --tag-id <tag_id> --code-version <short_sha> --limit 20
sovara traces --project-id "support-agent" --annotation needed --sort failureScore --dir desc --failure-min 0.5
```

Use `--offset` for the next page. Trace filters include failure score, tag,
runtime, timestamp, and free-text query; annotated lists also accept
`--label up,down`. The failure score is the built-in Failure resemblance judge's
estimate of how closely the trace repeats the project's issues.

A trace is annotated when it has ground truth or a thumbs-up. Do not fabricate
expected text merely to mark a successful trace as annotated.

Inspect before annotating:

```bash
sovara traces inspect <trace_id_or_prefix>
sovara probe <trace_id_or_prefix>
sovara probe <trace_id_or_prefix> --step 2 --preview
```

Start with `traces inspect`, then `probe` the steps you need to judge the label.

Write direct annotations only when the label is clear:

```bash
sovara traces annotate <trace_id_or_prefix> --label success
sovara traces annotate <trace_id_or_prefix> --label failure --groundtruth "The output should satisfy the user's stated requirements." --steps 6.3.1,6.3.2
```

`--label` must be `success` or `failure`. `--groundtruth` is required for failures and optional for successes.

Use `sovara traces unannotate TRACE` only when clearing the human annotation is intended:
it clears both the label and ground truth without deleting the trace or excluding it
from work.

## Trace Custom Work

Sovara records supported LLM, framework-tool, and MCP calls automatically. Add
explicit tracing only around important application work that those integrations
do not capture, such as retrieval, database access, parsing, or custom tool
dispatch. Prefer one shared execution chokepoint over many helper wrappers.

Use the bundled [Python usage guide](references/docs/sdks/python/use-the-sdk.md)
and [API reference](references/docs/sdks/python/api-reference.md), or the
[TypeScript usage guide](references/docs/sdks/typescript/use-the-sdk.md) and
[API reference](references/docs/sdks/typescript/api-reference.md), for the exact
tracing contract and syntax.

## Project Issues

Use project issues to record what the agent does wrong, not as a substitute for
reusable lessons. Read existing issues before creating a possible duplicate. An
issue's `--issue` text says what goes wrong; `--when` optionally says in which
situations. Create,
comment on, or close an issue only when the human clearly asks for that mutation.

```bash
sovara issues list --project-id PROJECT_SELECTOR --status open --query "retry"
sovara issues get 42 --project-id PROJECT_SELECTOR
sovara issues create --project-id PROJECT_SELECTOR --title "Timeouts are retried forever" --issue "The agent retries a timed-out call until the run is cancelled." --when "A tool call times out."
sovara issues comment 42 --project-id PROJECT_SELECTOR --body "Reproduced in the latest trace."
sovara issues close 42 --project-id PROJECT_SELECTOR
```

Use the positive project reference number without a leading `#`. Issue bodies
and comments may mention lessons with `#N`; the server maintains those
relationships. `issues get` and `issues comment` reject lesson comments.

## Lessons

Create a lesson when the user wants to capture a reusable rule, policy, domain
fact, or correction. Its source may be a recorded trace or information supplied by
the user. Good lessons are concise, actionable, self-contained, retrieval-friendly,
and non-conflicting.

Before saving a lesson:

1. Identify the reusable lesson from the supplied information; inspect the source
   trace when one exists.
2. Check existing lessons and folders with `sovara lessons shell`, for example
   `sovara lessons shell --project-id ID 'grep -il refund *.md'`: every lesson is a
   Markdown file, `<lesson-id>.md`. Read the ones that may overlap in full with `cat`.
3. Generalize beyond the originating example without overfitting to incidental details, while
   keeping the lesson narrow enough to affect only the agent paths where it should apply.
4. Attach provenance with `--trace-id <trace_id_or_prefix> --step <step_ref>` when
   creating a lesson from a concrete step. An update preserves existing
   provenance when these flags are omitted.
5. Check that the proposal preserves the intended rule. For agent-debugging work,
   validate improvement with a fresh trace and compare traces.

Create and update examples:

```bash
sovara lessons create \
  --project-id "support-agent" \
  --title "Retry rate-limited API calls" \
  --content "When an upstream API returns HTTP 429, retry with exponential backoff and jitter before surfacing failure." \
  --when-to-use "When implementing or debugging calls to rate-limited upstream APIs." \
  --path "reliability/api/" \
  --trace-id "<trace_id_or_prefix>" \
  --step 3

# Reuse the proposal_id returned by create; no edit changes Production.
sovara lessons update <lesson_id> --proposal <proposal_id> --project-id "support-agent" --content-file lesson.md
sovara lessons proposals diff <proposal_id> --project-id "support-agent"
sovara lessons proposals review <proposal_id> --project-id "support-agent"
sovara lessons proposals apply <proposal_id> --project-id "support-agent"
```

Read the workspace before editing and pass its `revision_id` with
`--expected-revision`. Review operates on saved proposal data. Review is advisory: Apply can publish without approval when there are no merge
conflicts. Intervening edits, discussion, or Production changes make a review
stale; reviewing again is recommended before applying. Apply only when publication
is requested; otherwise return the saved proposal for review.
See the lessons CLI reference for structural edits, comments, and corpus history.

## Troubleshooting

- **Sandboxed filesystem**: the Sovara CLI keeps its sign-in in `~/.sovara`. If a sandbox
  blocks it, use the Sovara MCP tools when they are connected, or ask the user to run the
  command.
- **Cannot connect to Sovara**: run `sovara status`. If no server is configured
  or the session expired, run `sovara login` (or add `--url <url>` for an
  enterprise deployment).
- **Replay key missing**: set the provider key with `sovara replay-keys set <provider> --project-id PROJECT --api-key-env <ENV_VAR>` and retry `sovara rerun`.
- **SDK cannot reach Sovara**: sign in with `sovara login`, or use
  `sovara login --url <url>` for an enterprise deployment. For a headless agent,
  configure `SOVARA_SERVER_URL` and `SOVARA_API_KEY`. Use the bundled SDK
  troubleshooting and API snapshots for exact settings.
- **Wrong project**: change the project name on the SDK client. A project renamed
  in the Sovara app needs the same change; use the matching bundled SDK
  troubleshooting snapshot for exact configuration.
- **CLI missing**: If `error: Failed to spawn: sovara` or `sovara: command not found` appears, ask the user to install the Sovara CLI by following [Install the CLI](https://docs.sovara-labs.com/cli/install), then confirm it is on `PATH`.
- **Module missing**: Run the agent with the virtual environment it normally uses, for example the venv's own `python`.
