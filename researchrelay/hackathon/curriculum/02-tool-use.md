---
id: tool-use
title: Tools and the agent loop
summary: How function calling works, how to write the loop yourself, and how to design tools a model can use well.
level: beginner
minutes: 25
topics: [agents, tools]
objectives:
  - Describe a tool definition - name, description and input schema
  - Trace one round trip of a tool call between model and code
  - Write the core agent loop with a stopping condition
  - Design tools with clear names, descriptions and helpful errors
checkpoints:
  - id: who-runs
    section: 1
    kind: choice
    question: When a model "calls" a tool, who actually executes it?
    choices:
      - The model provider's servers always run every tool
      - Your application code runs it and sends the result back to the model
      - The model runs it internally while it generates text
      - The user's browser runs it automatically
    answer: 1
    explanation: For tools you define, the model only returns a structured request (tool name plus arguments). Your code decides whether and how to run it, then sends back the result.
  - id: loop-stop
    section: 3
    kind: short
    question: Your agent loop sometimes runs forever. Name two safeguards you would add.
    reference: Stop when the model stops asking for tools, and also enforce a maximum number of steps, a time limit or a cost budget; return errors to the model instead of retrying blindly.
    key_points:
      - [max, maximum, limit, cap, budget, steps, iterations, turns]
      - [timeout, time limit, deadline, time]
      - [stop, done, final answer, no tool, end]
      - [cost, tokens, budget, money]
    min_points: 2
    explanation: The natural stop is "no more tool calls", but always add hard limits (steps, time, tokens or money) so a confused model cannot loop forever.
  - id: good-description
    section: 4
    kind: choice
    question: Which tool description will a model use most reliably?
    choices:
      - "get_data: gets data"
      - "search_orders: Find a customer's orders by email. Returns up to 20 orders, newest first. Use when the user asks about order status or history."
      - "tool1: Use this tool"
      - "orders: Accepts a JSON blob and does the right thing with it"
    answer: 1
    explanation: The model only knows what the name, description and schema tell it. Say what the tool does, what it returns, its limits, and when to use it.
---
## Tool definitions

A **tool** (also called a **function**) is an action your application offers the model. You describe each tool to the model with three things:

- **name**: short and specific, like `search_orders`.
- **description**: what it does, what it returns and when to use it. The model reads this to decide.
- **input schema**: a JSON Schema describing the arguments.

```json
{
  "name": "get_weather",
  "description": "Current weather for a city. Returns temperature in Celsius and a short summary.",
  "input_schema": {
    "type": "object",
    "properties": {
      "city": {"type": "string", "description": "City name, for example Paris"}
    },
    "required": ["city"]
  }
}
```

The model never runs the tool. When it wants to use one, it replies with a structured **tool call**: the tool's name and arguments that match the schema. **Your code** runs the tool and sends the result back.

Different providers use slightly different field names (for example `input_schema` or `parameters`), but the idea is the same everywhere.

## One round trip

1. You send: the system prompt, the tool definitions and the user's message, *"Should I take an umbrella in Paris?"*
2. The model replies with a tool call: `get_weather({"city": "Paris"})`.
3. Your code calls a real weather API and gets `{"temp_c": 14, "summary": "light rain"}`.
4. You send the conversation again, now including the tool call and its **tool result**.
5. The model replies with text: *"Yes. It is 14 °C with light rain in Paris."*

Notice that the conversation grows with every step. The model sees the whole history each time, because it does not remember anything between requests.

## The agent loop

Repeat that round trip until the model stops asking for tools. Here it is as provider-neutral Python pseudocode:

```python
def run_agent(goal, tools, call_model, max_steps=10):
    messages = [{"role": "user", "content": goal}]
    for step in range(max_steps):
        reply = call_model(messages, tools)          # one model request
        messages.append(reply.as_message())
        if not reply.tool_calls:                     # natural stop: a final answer
            return reply.text
        for call in reply.tool_calls:                # the model may ask for several
            try:
                result = tools[call.name](**call.arguments)
            except Exception as error:               # errors go back to the model
                result = f"Error: {error}"
            messages.append(tool_result(call.id, result))
    return "Stopped: step limit reached"             # hard stop
```

Three habits make loops robust:

- **Always have a hard limit**: steps, time and token cost, not just "until the model says done".
- **Send errors back as results.** The model can often fix a bad argument when it sees the error message.
- **Log every step** so you can see why an agent did something.

Most SDKs also offer a helper that runs this loop for you. Writing it once yourself is the best way to understand what those helpers do.

## Designing good tools

The model decides from the name, description and schema alone, so treat them as documentation for a new teammate:

- **One clear job per tool.** `search_orders` and `cancel_order` beat one `orders` tool with a `mode` argument.
- **Say when to use it** in the description, and what it returns.
- **Constrain inputs** with the schema: enums for fixed choices, required fields, descriptions on each property.
- **Return what the model needs, not everything.** A short, relevant result beats a 50,000-character dump that fills the context window.
- **Make errors actionable**: `"No city named 'Pariss'. Did you mean 'Paris'?"` helps the model recover; `"Error 500"` does not.
- **Keep dangerous actions separate**, and require confirmation for anything irreversible such as deleting data, sending email or spending money.
