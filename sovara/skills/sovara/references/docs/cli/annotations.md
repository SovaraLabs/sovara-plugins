---
title: "Annotate and analyze traces"
description: "Inspect, label, analyze, and clear trace annotations."
---

Annotations turn important traces into labeled examples. Use them when a trace is a
clear success, a clear failure, or useful evidence for future evaluation.

Use the trace ID shown in Sovara or a unique ID prefix. To use your own
identifier from the SDK, include `--project-id`. Trace lists require a project;
`--trace-id` filters them by a fragment of the trace ID.

## What needs annotation

Every completed trace needs annotation until it has ground truth or a thumbs-up. A
thumbs-down without ground truth still needs annotation.

## List annotation work

```bash
sovara traces --project-id <project-id-or-name> --annotation needed --limit 10
sovara traces --project-id <project-id-or-name> --annotation needed --sort failureScore --dir desc --failure-min 0.5
sovara traces --project-id <project-id-or-name> --annotation annotated --limit 10
sovara traces --project-id <project-id-or-name> --annotation annotated --label down --code-version <short-sha>
```

Filters also cover name/trace ID, text query, time, runtime, failure score,
analysis state, and tag IDs. Run `sovara tags list --project-id <project>` to
map tag names to IDs. Responses include `distinct_code_versions`, which you can use in later filters.

## Inspect before labeling

```bash
sovara traces inspect <trace-id>
sovara probe <trace-id>
sovara probe <trace-id> --step <step-ref> --preview
```

`traces inspect` returns the trace's annotation and its Failure resemblance score.
Its `recommendation` field is `null` when the trace has no annotation record yet.
Open individual steps by `step_ref` with `probe`.

## Save a success

```bash
sovara traces annotate <trace-id> --label success
```

Add optional ground truth when it helps future reviewers:

```bash
sovara traces annotate <trace-id> \
  --label success \
  --groundtruth "The answer cites the contract renewal policy and gives the correct date."
```

## Save a failure

Failure annotations require ground truth:

```bash
sovara traces annotate <trace-id> \
  --label failure \
  --groundtruth "The answer should use the current refund policy and refuse unsupported exceptions."
```

Focus the failure on specific steps:

```bash
sovara traces annotate <trace-id> \
  --label failure \
  --groundtruth "The retrieval step missed the enterprise policy page." \
  --steps 4,6.2
```

## Find likely failures

When models are configured, the built-in Failure resemblance judge scores each
completed recording by how closely its steps repeat the project's issues. Filter and
sort `sovara traces` by this score:

```bash
sovara traces --project-id <project> --failure-min 0.7 --sort failureScore
```

Sort by another scored judge with `--sort judge:<judge-id>`.

## Clear an annotation

```bash
sovara traces unannotate <trace-id>
```

This clears both the label and ground truth and keeps the recorded trace, which
then needs annotation again. Scores of other traces update accordingly.
