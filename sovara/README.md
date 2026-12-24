# Sovara plugin

Sovara helps teams put their domain knowledge to work in AI agents. This plugin gives your
assistant Sovara's lessons, traces, proposals, issues and automations, and in Claude Code it
records your sessions and adds your team's lessons to each prompt.

## What it contains

- **MCP connector** to `https://platform.sovara-labs.com/mcp`. Sign in with your Sovara
  account and choose which projects the assistant can use. Use `list_projects` to discover
  them, find relevant lessons, inspect recorded traces, and save changes as proposals.
  Applying a proposal changes production and needs the user's authorization. Supported hosts
  display MCP Apps; other hosts receive text and structured results.
- **Sovara skill** with Sovara's documentation, so the assistant knows when and how to use it.
- **Session recording (Claude Code and Cowork).** Hooks run the Sovara recording program
  bundled in `runtime/` (`@sovara/claude-code` and `@sovara/sdk`, readable JavaScript) with
  Node.js 20 or newer. Without Node.js, sessions aren't recorded and the slash commands don't run; the MCP tools and
  skill still work.
- **Slash commands** `/sovara:status`, `:projects`, `:use-project`, `:find-lessons`,
  `:propose-lesson`, `:issues` and `:fix-issue`.

[Claude Code setup](https://docs.sovara-labs.com/integrations/claude-code) ·
[MCP setup](https://docs.sovara-labs.com/mcp/configuration) ·
[Tools](https://docs.sovara-labs.com/mcp/tools)

## What recording sends and stores

Recording is on while the plugin is enabled. Every hook sends to your Sovara server only:
`SOVARA_SERVER_URL` if set, else the server you signed in to with `sovara login`, else
`https://app.sovara-labs.com`.

| Claude Code event | Sent to Sovara |
| --- | --- |
| Session start | Nothing; the project is chosen and Claude is told that lessons arrive with each prompt |
| Prompt submitted | The prompt, to start a turn and retrieve the lessons that apply; the session's first prompt also names its trace and, with an API key, creates the project if it doesn't exist |
| Tool succeeded or failed | The tool's name, input, and output or error, such as file contents and command output |
| Claude finished replying | The reply, its model and token usage |
| Session end | That the session ended |

- **Code version:** when a session's trace opens, the folder Claude Code runs in and, in a Git
  repository, its root folder, commit, branch, remote URL (without credentials) and whether it
  has uncommitted changes, so each trace shows the code it ran against.
- **Read on your machine:** the session's transcript file, which Claude Code writes, for each
  reply's model and token usage; Git, for the project name and code version above; Claude Code's
  settings files, for a project saved with `/sovara:use-project`; and the `sovara login` sign-in
  in `~/.sovara`. Nothing else on your machine is read or sent.
- **Stored on your machine:** each session's recording state in `~/.sovara/claude-code`,
  readable only by you and removed after 7 days.
- **Stored in Sovara:** the session as a trace in your organization's project, until someone
  deletes it.
- **Pause or stop recording:** disable or uninstall the plugin with `/plugin`. The MCP
  connector alone, without recording, is available as Sovara's Claude connector.

## Credentials Sovara receives

- **Your Sovara sign-in.** The MCP connector signs in to your Sovara account through
  `https://platform.sovara-labs.com/mcp`.
- **A Sovara API key for recording**, from the first of: `SOVARA_API_KEY`, the plugin's
  **Sovara API key** setting (kept in Claude Code's credential store), or the Sovara CLI's
  `sovara login`. It is sent only to your Sovara server.
- **Model provider keys you choose to store.** To rerun a recorded LLM step, Sovara needs a
  key for that provider, such as an Anthropic or OpenAI key. `sovara replay-keys set` reads
  it from a variable you name for Sovara, such as `SOVARA_REPLAY_ANTHROPIC_KEY`, and saves it
  as your organization's shared key for that provider. Sovara uses that key to rerun steps and
  for its own calls to that provider in projects that have no key of their own. The plugin's
  skill tells the agent not to read your provider's usual variables, such as
  `ANTHROPIC_API_KEY`.
- **Organization model credentials, if you send them.** `sovara org models set --file` and
  the MCP tool `set_org_model_settings` accept provider API keys and AWS or Vertex
  credentials and store them for your organization. Anything passed to the MCP tool may
  also enter your agent host's history, so for secrets run `sovara org models set --file`
  yourself with a file you write, or use Sovara's model settings in the web app.

Resource links use the IDs and URLs Sovara returns. Do not guess IDs or put tokens in URLs.

## License

This plugin's configuration, docs and branding package, and the bundled recording program and
SDK, are MIT licensed. Sovara's servers and CLI retain their own terms; no trademark rights are
granted.
