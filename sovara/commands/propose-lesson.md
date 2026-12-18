---
description: Propose a rule or correction as a Sovara lesson; it goes live once your team applies it
argument-hint: "<the rule, in your words>"
allowed-tools: Bash(node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status:*), mcp__plugin_sovara_sovara__retrieve, mcp__plugin_sovara_sovara__lessons_shell, mcp__plugin_sovara_sovara__create_lesson, mcp__plugin_sovara_sovara__update_lesson, Grep, Glob, Read
---

This session's Sovara project and its trace:
!`node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status`

Save this as one Sovara lesson proposal for the project above: "$ARGUMENTS". If that is empty, use
the correction or rule the user gave most recently in this conversation. Keep the rule as the user
stated it: don't weaken or reinterpret it.

1. Check for a lesson that already covers it with the Sovara `retrieve` tool. If one does, update
   that lesson with `update_lesson` instead of creating a duplicate.
2. Choose its folder: list the folders with `lessons_shell` (for example
   `grep -h '^folder:' *.md | sort -u`) and pick the one whose lessons are closest in subject.
   Use the root only if the project has no folders; if none fits, use a new folder with a short,
   clear name. Read the expected revision from `.sovara/source.json` in the same tool.
3. Look for existing code in this repository that breaks the rule (Grep). Don't change that code.
   If you find some, add one sentence to the lesson so it is clear for existing code, such as
   "Existing inline styles in index.html predate this rule; move them into styles.css when you
   touch them."
4. Create it with `create_lesson`: the rule, specific and self-contained, as the content, a short
   title, the situations it applies to, and this session's trace ID (the part after `/trace/` in
   the trace link above) so reviewers see where the rule came from. Write the lesson so someone
   without this conversation can apply it.
5. Reply in a few lines:
   - that it was saved as a proposal, in which folder, with the link the tool returned;
   - the existing code that breaks the rule, with file and line, or that you found none;
   - that it reaches prompts once someone applies the proposal in Sovara.
