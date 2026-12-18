---
description: List your Sovara project's open issues
allowed-tools: Bash(node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status:*), mcp__plugin_sovara_sovara__list_issues
---

This session's Sovara project:
!`node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status`

Call the Sovara `list_issues` tool for the project above and show the open issues as a short
list: number and title. End with: "Fix one with /sovara:fix-issue <number>."
