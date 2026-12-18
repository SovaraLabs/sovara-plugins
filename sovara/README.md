# Sovara cloud plugin

Give your AI assistant Sovara's lessons, traces, proposals, issues and automations
through the hosted MCP endpoint, `https://platform.sovara-labs.com/mcp`. Sign in with
your Sovara account and choose which projects the assistant can use.

Use `list_projects` to discover accessible projects. Retrieve relevant lessons,
inspect recorded traces, and save changes as proposals. Applying a proposal changes
production and needs the user's authorization. Supported hosts display MCP Apps;
other hosts receive text and structured results.

Resource links use the IDs and URLs Sovara returns. Do not guess IDs or put tokens
in URLs. Use the Sovara CLI for instrumentation and credentials.

[Setup and configuration](https://docs.sovara-labs.com/mcp/configuration) ·
[Tools](https://docs.sovara-labs.com/mcp/tools)

## Credentials Sovara receives

- **Your Sovara sign-in.** The plugin connects to `https://platform.sovara-labs.com/mcp`
  and signs in to your Sovara account. Headless tools use a Sovara API key in
  `SOVARA_API_KEY`, which is sent only to your Sovara server.
- **Model provider keys you choose to store.** To rerun a recorded LLM step, Sovara
  needs a key for that provider, such as an Anthropic or OpenAI key. `sovara
  replay-keys set` reads it from a variable you name for Sovara, such as
  `SOVARA_REPLAY_ANTHROPIC_KEY`, and saves it as your organization's shared key for that
  provider. Sovara uses that key to rerun steps and for its own calls to that provider
  in projects that have no key of their own. The plugin never reads your provider's
  usual variables, such as `ANTHROPIC_API_KEY`.

## License

This plugin's configuration, docs and branding package is MIT licensed. Sovara's
servers and CLI retain their own terms; no trademark rights are granted.
