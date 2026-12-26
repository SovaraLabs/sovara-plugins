---
title: "LangChain and LangGraph"
description: "Record LangChain and LangGraph agents in Sovara and add your team's lessons to their model calls."
---

import { InstallWith } from "/snippets/install-with.jsx"

Record your agent's model and tool calls, and add your team's lessons to the model calls they
apply to.

<InstallWith integration="langchain" />

## Set up

<Steps>
  <Step title="Sign in to Sovara">
    Install the [Sovara CLI](/cli/install) and run `sovara login`. On a server, set
    [`SOVARA_API_KEY`](/introduction/quickstart#api-keys) instead.
  </Step>
  <Step title="Install the package">
    <CodeGroup>
    ```bash Python
    pip install "sovara-langchain[agent]" langchain-openai
    ```

    ```bash TypeScript
    npm install @sovara/langchain @sovara/sdk langchain @langchain/openai zod
    ```
    </CodeGroup>

    Python needs 3.10 or newer and LangChain 1.1 or newer. TypeScript needs Node.js 24.22.1 or
    newer and LangChain 1.5 or newer.
  </Step>
  <Step title="Add the middleware and record a run">
    Add Sovara's middleware last, and run the agent inside a trace:

    <CodeGroup>
    ```python Python
    from langchain.agents import create_agent
    from langchain_openai import ChatOpenAI
    from sovara import SovaraClient
    from sovara_langchain import SovaraMiddleware


    def get_temperature(city: str) -> str:
        """Return the temperature in a city."""
        return f"22 C in {city}"


    sovara_client = SovaraClient(project_name="weather-agent")
    agent = create_agent(
        ChatOpenAI(model="gpt-5.4"),
        [get_temperature],
        middleware=[SovaraMiddleware()],
    )

    with sovara_client.trace("weather question"):
        result = agent.invoke({"messages": [("user", "How warm is it in Zurich?")]})

    print(result["messages"][-1].content)
    ```

    ```ts TypeScript
    import { ChatOpenAI } from "@langchain/openai";
    import { sovaraMiddleware } from "@sovara/langchain";
    import { SovaraClient } from "@sovara/sdk";
    import { createAgent, tool } from "langchain";
    import { z } from "zod";

    const getTemperature = tool(async ({ city }) => `22 C in ${city}`, {
      name: "get_temperature",
      description: "Return the temperature in a city.",
      schema: z.object({ city: z.string() }),
    });

    const sovaraClient = new SovaraClient({ projectName: "weather-agent" });
    const agent = createAgent({
      model: new ChatOpenAI({ model: "gpt-5.4" }),
      tools: [getTemperature],
      middleware: [sovaraMiddleware()],
    });

    await sovaraClient.trace("weather question", async () => {
      const result = await agent.invoke({
        messages: [{ role: "user", content: "How warm is it in Zurich?" }],
      });
      console.log(result.messages.at(-1)?.content);
    });
    ```
    </CodeGroup>
  </Step>
  <Step title="Check that it works">
    In Sovara, open the `weather-agent` project and select **Traces**. The run shows its model and
    tool calls.
  </Step>
</Steps>

## LangGraph and direct model calls

Where you don't use `create_agent`, wrap the chat model, and turn on tool recording once at
startup:

<CodeGroup>
```python Python
import sovara_langchain
from sovara_langchain import wrap_chat_model

sovara_langchain.instrument_tools()
model = wrap_chat_model(ChatOpenAI(model="gpt-5.4")).bind_tools(tools)
```

```ts TypeScript
import { wrapChatModel } from "@sovara/langchain/chat-model";
import { instrumentTools } from "@sovara/langchain/tools";

instrumentTools();
const model = wrapChatModel(new ChatOpenAI({ model: "gpt-5.4" })).bindTools(tools);
```
</CodeGroup>

Use either the middleware or the wrapper for a model, not both.

## Good to know

- Only calls inside a trace are recorded.
- If Sovara is unavailable, your agent still runs.
- Lessons are added to the request only; your agent's messages don't change.
