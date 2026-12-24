---
description: Propose a rule or correction as a Sovara lesson; it goes live once your team applies it
argument-hint: "<the rule, in your words>"
allowed-tools: mcp__plugin_sovara_sovara__lessons_shell, mcp__plugin_sovara_sovara__create_lesson, mcp__plugin_sovara_sovara__update_lesson, Grep, Glob, Read
---

Run `node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status` to see this session's Sovara project and its trace link.

Save this as one Sovara lesson proposal for that project: "$ARGUMENTS". If that is empty, use
the correction or rule the user gave most recently in this conversation. Keep the rule as the user
stated it: don't weaken or reinterpret it.

`lessons_shell` takes `{"project": "<project name>", "body": {"command": "<shell command>"}}`.

1. Read the expected revision and what every lesson is about with one Sovara `lessons_shell`
   command:
   `cat .sovara/source.json; find . -maxdepth 1 -name '*.md' -exec awk 'FNR==1{n=0; print FILENAME} /^---$/{n++} n<2' {} +`.
   If a lesson seems to cover the rule already, read it in full, such as `cat 1a2b3c4d*.md`. If it
   does, update that lesson with `update_lesson` instead of creating a duplicate; its content is the
   whole updated lesson without the front matter. If the list was cut off, search for the rule's
   subject with `grep -il` and several terms, and list the folders with
   `grep -h '^folder:' *.md | sort -u`.
2. Choose its folder from the same list: pick the one whose lessons are closest in subject.
   Use the root only if the project has no folders; if none fits, use a new folder with a short,
   clear name.
3. Look for existing code in this repository that breaks the rule (Grep). Don't change that code.
   If you find some, add one sentence to the lesson so it is clear for existing code, such as
   "Existing inline styles in index.html predate this rule; move them into styles.css when you
   touch them."
4. Create it with `create_lesson`: the rule, specific and self-contained, as the content, a short
   title, the situations it applies to, and this session's trace ID (the part after `/trace/` in
   the trace link) so reviewers see where the rule came from. Write the lesson so someone
   without this conversation can apply it.
5. Reply in a few lines:
   - that it was saved as a proposal, in which folder, with the link the tool returned;
   - the existing code that breaks the rule, with file and line, or that you found none;
   - that it reaches prompts once someone applies the proposal in Sovara.
