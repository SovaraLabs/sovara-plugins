---
title: "OpenAI Agents SDK"
description: "Record OpenAI Agents SDK runs in Sovara and add your team's lessons to their model calls."
---

import { InstallWith } from "/snippets/install-with.jsx"

Record your agent's model and tool calls, and add your team's lessons to the model calls they
apply to.

<InstallWith integration="openai-agents" />

## Set up

<Steps>
  <Step title="Sign in to Sovara">
    Install the [Sovara CLI](/cli/install) and run `sovara login`. On a server, set
    [`SOVARA_API_KEY`](/introduction/quickstart#api-keys) instead.
  </Step>
  <Step title="Install the package">
    <CodeGroup>
    ```bash Python
    pip install sovara-openai-agents
    ```

    ```bash TypeScript
    npm install @sovara/openai-agents @sovara/sdk @openai/agents zod
    ```
    </CodeGroup>

    Python needs 3.10 or newer, and installs `openai-agents` 0.13. TypeScript needs Node.js 24.22.1
    or newer.
  </Step>
  <Step title="Turn on recording and run your agent">
    Turn on recording once at startup, before you create agents, and run the agent inside a trace:

    <CodeGroup>
    ```python Python
    import sovara_openai_agents
    from agents import Agent, Runner, function_tool
    from sovara import SovaraClient, auto_instrument

    auto_instrument()
    sovara_openai_agents.instrument()
    sovara_client = SovaraClient(project_name="weather-agent")


    @function_tool
    def get_temperature(city: str) -> str:
        """Return the temperature in a city."""
        return f"22 C in {city}"


    agent = Agent(name="Weather agent", model="gpt-5.4", tools=[get_temperature])

    with sovara_client.trace("weather question"):
        result = Runner.run_sync(agent, "How warm is it in Zurich?")

    print(result.final_output)
    ```

    ```ts TypeScript
    import { Agent, run, tool } from "@openai/agents";
    import { instrumentOpenAIAgents } from "@sovara/openai-agents";
    import { SovaraClient, autoInstrument } from "@sovara/sdk";
    import { z } from "zod";

    await autoInstrument();
    await instrumentOpenAIAgents();
    const sovaraClient = new SovaraClient({ projectName: "weather-agent" });

    const getTemperature = tool({
      name: "get_temperature",
      description: "Return the temperature in a city.",
      parameters: z.object({ city: z.string() }),
      execute: async ({ city }) => `22 C in ${city}`,
    });
    const agent = new Agent({ name: "Weather agent", model: "gpt-5.4", tools: [getTemperature] });

    await sovaraClient.trace("weather question", async () => {
      const result = await run(agent, "How warm is it in Zurich?");
      console.log(result.finalOutput);
    });
    ```
    </CodeGroup>
  </Step>
  <Step title="Check that it works">
    In Sovara, open the `weather-agent` project and select **Traces**. The run shows its model and
    tool calls.
  </Step>
</Steps>

## Good to know

- Only calls inside a trace are recorded.
- If Sovara is unavailable, your agent still runs.
- In Python, agents used as tools appear as child traces.

For a longer example, see the [Python](/sdks/python/quickstart) or
[TypeScript](/sdks/typescript/quickstart) quickstart.
