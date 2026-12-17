---
title: "Watch your agent with judges"
description: "Label recorded steps and conversations as they arrive, and act on what a judge finds."
---

A judge checks your agent's work continuously. It looks at recorded steps or whole
conversations as they arrive, gives each a label such as `ok` or `misuse`, and acts when
a label calls for it: it raises an issue, or Omni follows up. Judges need the Team plan.

## Create a judge

1. Open <strong><Icon icon="gavel" size={14} /> Judges</strong> and choose
   <strong><Icon icon="plus" size={14} /> New judge</strong>.
2. Describe what to catch, for example "flag refunds issued without a supervisor's
   approval". Omni fills in the form; ask it for changes, or edit the form yourself.
3. Choose **Create judge**. The judge starts with the next recorded step.

You can also ask Omni in any chat to set up a judge. It shows the judge before creating it,
and creates it once you approve.

## What a judge looks at

Under **When it triggers**, choose what the judge **Looks at**:

- **Steps** judges each model or tool step that matches **Steps to judge**, for example
  steps whose tool name is `issue_refund`. Conditions compare the step's kind (model or
  tool), name, tool name, model, input and output, and can be combined with and and or.
- **Conversation** judges a whole conversation, including the traces it started, when a
  turn ends or every few steps or turns. A conversation's verdict counts as an incident
  only when its label changes, so a conversation that stays frustrated raises one issue.

**Share of traces** and the share of steps or turns judge a sample, which keeps model usage
down on busy projects. A trace is either judged or skipped as a whole.

## How a judge decides

Under **What it evaluates**, choose who gives the verdict:

| Judged by | Use it for |
| --- | --- |
| **Omni** | Questions that need the rest of the conversation or project data. Omni reads the recorded steps with its tools before deciding. The only choice for conversations. |
| **LLM** | A single step a model can judge on its own. Uses one of the project's tooling models. |
| **Decision model** | Choosing between labels for a single step, with a probability for each. |
| **Rules** | Exact checks with a condition; no model is called. |

Each label says what it means. When a judge cannot tell, it labels the step `undecided`.

## Act on incidents

An incident is a verdict whose label has an action group. Under **When the verdict
becomes**, choose a label and what happens:

- **Raise an issue** opens an issue with the verdict, its reasoning and links to the
  steps it rests on. Titles can use `{{judge.name}}`, `{{verdict.label}}`,
  `{{verdict.reasoning}}`, `{{step.name}}`, `{{trace.name}}`, `{{trace.url}}` and
  `{{project.name}}`.
- **Omni follows up** runs your instructions in the background, for example "find other
  traces with the same problem". Turn on **Omni may open issues** to let it open issues
  when the group raises none itself.

The **Cooldown** limits how often a group acts: after it acts, incidents within the
cooldown are recorded but do not act again.

## Review incidents

Select a judge to see its incidents over time by label and its most recent incidents.
Open an incident to read the reasoning, the part of the definition it met, where it
happened, the evidence and what its actions did.

## Test a judge

Before you create or change a judge, choose <strong><Icon icon="flask-conical" size={14} /> Test</strong>. Omni picks recent traces,
runs the judge on them and suggests changes. Tests store no verdicts and take no actions.

## Limits

- A project can have up to 100 judges.
- Judges consume model usage: Omni judges and follow-ups use Omni's model, and LLM and
  decision judges use the project's tooling and decision models.
- On the Hobby plan, existing judges are kept but stop judging; you can turn them off or
  delete them. Upgrade to create, change, test or turn them on.
