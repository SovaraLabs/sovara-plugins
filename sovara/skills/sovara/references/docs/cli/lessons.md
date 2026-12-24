---
title: "Lessons"
description: "Read and manage Sovara lessons from the CLI."
---

Lessons are reusable instructions, domain facts, and operating rules that
Sovara can retrieve for future agent traces.

## Create lessons with a coding assistant

For human-reviewed lesson creation from recorded behavior, run `sovara onboard`
or follow the [assistant skill workflow](/cli/assistant-skill). Codex or Claude
Code can inspect and annotate a relevant trace, confirm ground truth with you,
decide whether a lesson is appropriate, attach provenance, and test retrieval
and behavior. The commands below are for managing lessons directly.

Every `sovara lessons` subcommand requires `--project-id`. The examples use a shell
variable for it:

```bash
PROJECT=support-agent
```

## List and read lessons

```bash
sovara lessons ls --project-id "$PROJECT"
sovara lessons ls --project-id "$PROJECT" "support/refunds/"
sovara lessons ls -R --project-id "$PROJECT" "support/"
sovara lessons get <lesson-id> --project-id "$PROJECT"
sovara lessons get <lesson-id>,<lesson-id> --project-id "$PROJECT"
```

`ls` returns lessons and immediate child folders. Omit the path or pass `""` to
list the root folder. Add `-R` / `--recursive` to include compact lesson records
from descendant folders; full lesson content is omitted. `get` returns complete
lesson details. Multiple comma-separated IDs are returned under a `lessons`
array in the requested order.

## Search lessons with shell commands

`shell` runs a read-only command over the project's published lessons. Each lesson
is a Markdown file named `<lesson-id>.md`:

```bash
# Lessons that mention refunds
sovara lessons shell --project-id "$PROJECT" 'grep -il refund *.md'
# What every lesson is about
sovara lessons shell --project-id "$PROJECT" 'awk "FNR==1{n=0} /^---\$/{n++} n<2" *.md'
# The changes in open proposal 3
sovara lessons shell --project-id "$PROJECT" 'git diff main...proposal/3'
```

Listing what every lesson is about suits smaller projects: output stops at 100 KB.
The command prints its output and exits with the shell command's status. Each call
counts as one lesson retrieval. See [the shell's files, tools and limits](/mcp/tools#lessons-and-workspaces).

To check how a proposal changes an agent's answer before applying it, rerun a
recorded step with `sovara rerun --proposal <proposal-id>`.

## Create a lesson

Creation saves to a proposal and requires a title, content, and retrieval-oriented usage hint:

```bash
sovara lessons create \
  --project-id "$PROJECT" \
  --title "Retry rate-limited provider calls" \
  --content "When an upstream API returns HTTP 429, retry with exponential backoff and jitter." \
  --when-to-use "When a provider request fails because of rate limiting" \
  --path "reliability/providers/" \
  --trace-id "<trace-id>" \
  --step 3
```

The response includes a `proposal_id`. Pass `--proposal <proposal-id>` to
subsequent edits to keep related changes together. Without it, each edit creates
a new proposal. Reads default to production; add `--proposal` to inspect saved
proposal contents.

To link a lesson to a recorded step, pass the source trace with `--trace-id` and
the step reference shown by `sovara probe` with `--step`. You can use your own
SDK identifier for the trace. Omit both flags when there is no recorded source.

```bash
sovara lessons create \
  --project-id "$PROJECT" \
  --title "Retry rate-limited provider calls" \
  --content "Retry HTTP 429 responses with exponential backoff and jitter." \
  --when-to-use "When a provider request is rate limited" \
  --trace-id "<your-trace-id>" \
  --step 3
```

## Improve a lesson

Save an update in a proposal:

```bash
sovara lessons update <lesson-id> \
  --project-id "$PROJECT" \
  --content "Retry HTTP 429 responses with exponential backoff and jitter." \
  --trace-id "<trace-id>"
```

## Manage folders

```bash
sovara lessons mkdir "support/refunds/" --project-id "$PROJECT"
sovara lessons mv -i <lesson-id> "support/refunds/" --project-id "$PROJECT"
sovara lessons cp "support/refunds/" "support/escalations/" --project-id "$PROJECT"
```

Pass the same explicit project selector and `--proposal <proposal-id>` to keep
folder operations in the same proposal. `lessons rm <lesson-id>` or
`lessons rm -r <folder-path>` proposes removal; production changes only on Apply.

## Review and publish a proposal

```bash
sovara lessons proposals show <proposal-id> --project-id "$PROJECT"
sovara lessons proposals diff <proposal-id> --project-id "$PROJECT"
sovara lessons proposals review <proposal-id> --project-id "$PROJECT"
sovara lessons proposals apply <proposal-id> --project-id "$PROJECT"
```

Review saves model feedback without publishing and may incur provider charges.
Apply publishes the saved changes to production; resolve merge conflicts first. When
an assistant runs these commands, it should apply a proposal only when you ask it to
publish.

Pass `--expected-revision <revision-id>` from a prior read to guard an edit or
proposal action. Apply and conflict resolution also accept
`--expected-production <production-revision-id>`. If omitted, the CLI reads the
current revision immediately before the action. On a conflict, read the proposal
again and reconcile changes before retrying.

Use `lessons proposals close <proposal-id>` to discard an open proposal without
publishing, `lessons proposals reopen <proposal-id>` to resume a closed proposal,
and `lessons history` to inspect production publications. These commands also
require `--project-id`.
