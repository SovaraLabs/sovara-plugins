---
description: Fix one of your Sovara project's issues in this repository and comment on it
argument-hint: "<issue number>"
allowed-tools: mcp__plugin_sovara_sovara__get_issue, mcp__plugin_sovara_sovara__comment_on_issue
---

Run `node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status` to see this session's Sovara project.

Issue number: "$ARGUMENTS". If it is empty, ask which issue to fix and suggest /sovara:issues to
list them.

Read the issue with the Sovara `get_issue` tool for that project, then fix what it describes
in this repository. Run the tests that cover what you changed, if the repository has them. Then
add a comment with the `comment_on_issue` tool that says what you changed and whether the tests
passed. Don't close the issue unless the user asks.
