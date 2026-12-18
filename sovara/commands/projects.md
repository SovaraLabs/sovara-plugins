---
description: List the Sovara projects Claude can use, marking the current one
allowed-tools: Bash(node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status:*), mcp__plugin_sovara_sovara__list_projects
---

This session's Sovara project:
!`node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status`

Call the Sovara `list_projects` tool and list the projects as a short list of names, marking the
one above as current. End with: "Switch with /sovara:use-project <name>."
