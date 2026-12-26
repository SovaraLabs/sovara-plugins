---
description: List the Sovara projects Claude can use, marking the current one
allowed-tools: mcp__plugin_sovara_sovara__list_projects
---

Run `node "${CLAUDE_PLUGIN_ROOT}/runtime/node_modules/@sovara/claude-code/dist/cli.js" status` to see this session's Sovara project.

Call the Sovara `list_projects` tool and list the projects as a short list of names, marking
that one as current. If it isn't in the list, say that Claude has no access to it yet. End with:
"Switch with /sovara:use-project <name>. Give Claude access to more projects at
https://platform.sovara-labs.com/connect."
