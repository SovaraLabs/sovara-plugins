---
title: "Evaluate your agent"
description: "Measure how often your agent gets it right, and check each change before it ships."
---

An evaluation runs your agent on a fixed set of realistic tasks, a benchmark, and records
which ones it got right. Run it before a change ships to see what improved and what regressed,
and regularly to notice when quality drifts: data goes stale, users ask new questions, and
model providers change models behind the same name.

Include everyday tasks, hard cases and failures from production, each with a clear criterion
for success. In regulated industries, these results are also evidence that the agent works as
intended, for validation before deployment and with every change.

## Record an evaluation

Your code runs the benchmark and grades the answers; Sovara records the results. Create an
evaluation run each time you run the benchmark, and log each task as a sample with its
correctness. See the [Python](/sdks/python/api-reference#clientcreate_eval_run) or
[TypeScript](/sdks/typescript/api-reference) SDK reference.

## Compare two runs

Open <strong><Icon icon="chart-no-axes-column" size={14} /> Evaluations</strong>, choose your
baseline as **Run A** and the run to assess as **Run B**. Sovara shows accuracy over time,
latency, and how each task's result changed:

| Group | Run A → Run B |
| --- | --- |
| Still passing | Correct → Correct |
| Regressed | Correct → Incorrect |
| Fixed | Incorrect → Correct |
| Still failing | Incorrect → Incorrect |

Start with **Regressed**, then check **Fixed** to see where your change helped. Tasks are
matched across runs by their exact input, so keep the benchmark's inputs the same between
runs.

## Find out why

Select a group to see its tasks, and open one to see its trace. Follow the model and tool
calls to the step that went wrong, then [find the cause](/find-the-cause/issues) and
[fix it](/fix/choose-the-right-fix) as you would in production.
