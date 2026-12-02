---
id: agents-101
title: What is an AI agent?
summary: How a language model becomes an agent by working toward a goal with tools, in a loop, until it decides it is done.
level: beginner
minutes: 20
topics: [agents]
objectives:
  - Explain what a large language model does and what it cannot do on its own
  - Name the four parts of an agent - model, tools, loop and stopping condition
  - Tell an agent apart from a chatbot and from a fixed workflow
  - Decide when an agent is the wrong tool
checkpoints:
  - id: model-alone
    section: 1
    kind: choice
    question: A language model on its own receives some text. What does it produce?
    choices:
      - It runs the code in the text and returns the result
      - It predicts and returns more text
      - It looks the answer up on the internet
      - It permanently remembers the conversation for next time
    answer: 1
    explanation: A model only turns input text into output text. Running code, searching or remembering happen because software around the model does them.
  - id: four-parts
    section: 2
    kind: short
    question: In your own words, what turns a model into an agent? Mention at least two of the parts.
    reference: An agent gives the model a goal and tools, runs it in a loop where it chooses actions and sees their results, and stops when the goal is met or a limit is reached.
    key_points:
      - [tool, tools, function, functions, action, actions]
      - [loop, repeat, repeatedly, iterate, cycle, again]
      - [goal, task, objective]
      - [stop, stopping, done, finish, limit, until]
    min_points: 2
    explanation: Model + tools + a loop + a stopping condition. The model decides the next step; your code carries it out and feeds the result back.
  - id: when-not
    section: 4
    kind: choice
    question: Which task is the best fit for a fixed workflow rather than an agent?
    choices:
      - Investigating why a flaky test fails, across an unfamiliar codebase
      - Converting every uploaded invoice PDF into the same five database fields
      - Researching a question that needs several searches whose next step depends on the last
      - Fixing a bug report that may touch any file in a project
    answer: 1
    explanation: When the steps are known in advance and never change, a workflow is cheaper, faster and easier to test. Agents earn their cost when the path depends on what is discovered along the way.
---
## What a language model does

A **large language model (LLM)** is a program trained on a huge amount of text. Given some input text, called the **prompt**, it predicts what text should come next, one small piece (a **token**, roughly three quarters of a word) at a time.

That is all the model itself does. It does not:

- run code, open files or browse the web,
- remember earlier conversations (each request starts fresh unless you send the history again),
- know about anything that happened after its training data was collected.

Everything an AI product does beyond producing text comes from **software around the model**. That software decides what to put in the prompt and what to do with the model's answer.

Two terms you will see often:

- **Context window**: the maximum amount of text (prompt plus answer) the model can consider at once. Anything outside it does not exist for the model.
- **System prompt**: instructions placed before the conversation that set the model's role, rules and output format.

## From model to agent

An **agent** is a model that works toward a goal by taking actions, looking at the results, and deciding what to do next, **in a loop**, until it judges the goal is met.

It has four parts:

1. **A model** that decides the next step.
2. **Tools**: actions the software lets it take, such as "search the docs", "read a file" or "run the tests". The model asks for a tool; your code runs it.
3. **A loop**: call the model, run the tool it asked for, give it the result, and call it again.
4. **A stopping condition**: the model says it is done, or a limit (steps, time, cost) is reached.

```text
goal ─► model ─► wants a tool? ── yes ─► run tool ─► result ─┐
          ▲                                                   │
          └───────────────────────────────────────────────────┘
                         no ─► final answer (stop)
```

The key difference from a chatbot is **who decides the steps**. A chatbot answers one message. An agent decides on its own which tools to use, in what order, and when to stop.

## A tiny example

Goal: *"Is our documentation link to the install guide broken?"*

1. The model asks to **search** the docs for "install guide". The search tool returns two pages.
2. The model asks to **fetch** the link on the first page. The fetch tool returns a 404 error.
3. The model asks to **search** for where the install guide moved. It finds `docs/install.md`.
4. The model answers: *"Yes. The link on the README points to /setup, which returns 404; the guide now lives at docs/install.md."* No more tool requests, so the loop stops.

Nobody wrote "search, then fetch, then search again" in advance. The model chose each step from what the previous one returned. That adaptivity is what you pay for with an agent.

## When not to use an agent

Agents are powerful but cost more, are slower and are harder to test than plain code, because each run can take a different path.

Prefer simpler designs when you can:

| Situation | Better choice |
| --- | --- |
| One question, one answer | A single model call |
| Steps are known and always the same | A **workflow**: your code calls the model at fixed points |
| The path depends on what is found, and errors can be caught and fixed | An **agent** |

A good rule: **start with the simplest thing that works**, and add autonomy only where fixed steps keep failing.

When you do build an agent, give it:

- only the tools it needs,
- a step or cost limit,
- a way for people to check important actions before they happen (for example, approving a payment or a file deletion).
