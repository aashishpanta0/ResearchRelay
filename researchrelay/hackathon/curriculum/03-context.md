---
id: context-engineering
title: Context engineering for agents
summary: What to put in front of the model at each step - instructions, examples, retrieved knowledge and memory - and what to leave out.
level: beginner
minutes: 20
topics: [agents, prompting]
objectives:
  - Write a system prompt that states role, goal, rules and output format
  - Explain why a bigger context is not always better
  - Choose between putting knowledge in the prompt, retrieving it, or giving a tool to fetch it
  - Keep long-running agents on track with notes and summaries
checkpoints:
  - id: system-prompt
    section: 1
    kind: short
    question: Name three things a good system prompt for an agent should state.
    reference: Its role, the goal or task, the rules and limits (what it may and may not do), the tools it should prefer, and the output format.
    key_points:
      - [role, persona, who]
      - [goal, task, purpose, objective, job]
      - [rule, rules, constraint, constraints, limit, limits, must not, never, boundaries]
      - [format, output, structure, json, style]
      - [tool, tools, when to use]
    min_points: 3
    explanation: Role, goal, rules or limits, and output format are the backbone; mention which tools to prefer and when to stop or ask for help.
  - id: more-context
    section: 2
    kind: choice
    question: Your agent gets worse after you paste your whole 300-page manual into its prompt. What is the most likely reason?
    choices:
      - Models cannot read manuals
      - The relevant facts are buried in a lot of irrelevant text, which dilutes attention and raises cost
      - The manual needs to be in JSON
      - System prompts are ignored when they are long
    answer: 1
    explanation: Context is a budget. Irrelevant text costs tokens and makes it harder for the model to find what matters. Retrieve or fetch only what the current step needs.
  - id: retrieval-choice
    section: 3
    kind: choice
    question: Your agent needs today's stock levels from a warehouse database that changes every minute. What fits best?
    choices:
      - Paste a daily export into the system prompt
      - Fine-tune the model on last month's data
      - Give the agent a tool that queries the current stock level
      - Ask the user to type the numbers in
    answer: 2
    explanation: Fast-changing data belongs behind a tool, so the agent fetches fresh values exactly when it needs them.
---
## The system prompt

The **context** is everything the model sees in one request: the system prompt, the conversation so far, tool definitions and tool results. The model knows nothing else, so **what you put in the context decides what it can do.**

The system prompt sets the frame. For an agent, state:

- **Role and goal**: *"You are a support agent for Acme's billing system. Resolve the customer's billing question."*
- **Rules and limits**: what it must never do (*"Never issue refunds over $100; escalate those to a human"*).
- **Tool guidance**: which tools to prefer and when (*"Look up the account before answering"*).
- **When to stop or ask**: *"If you cannot verify the account, ask the customer for their invoice number."*
- **Output format**: plain text, Markdown, or a JSON schema.

Write it like a briefing for a smart new colleague: explain *why* a rule exists, give one or two short examples of good output, and avoid shouting in capital letters. Clear reasons generalize better than long lists of absolute rules.

## Context is a budget

More context is not automatically better:

- Every token costs money and time, on every step of the loop.
- Long, mostly irrelevant context makes it harder for the model to notice the few facts that matter.
- Old tool results pile up. After twenty steps, the start of the conversation may be mostly noise.

So, at each step, aim for **the smallest set of high-signal information** that lets the model take the right next action.

Practical habits:

- Return **short tool results**: summaries, the top few search hits, or an ID the model can use to fetch details.
- **Trim or summarize** old steps in long sessions.
- Put **stable** content (instructions, tool definitions) first and **changing** content last. Many providers can cache a repeated prefix, which makes repeated requests cheaper and faster.

## Where knowledge should live

| Kind of knowledge | Put it… |
| --- | --- |
| Small, always needed (rules, style, key facts) | In the system prompt |
| Large, but only a slice is needed per question (manuals, docs) | **Retrieve** the relevant passages and add them per step |
| Changes often, or must be exact (stock levels, account data) | Behind a **tool** the agent calls when it needs it |
| Reusable know-how for a kind of task (how to write a release note) | A **skill** that loads only when relevant (see the Agent Skills lesson) |

**Retrieval** usually means: split documents into passages, find the passages most related to the question (by keywords or by vector similarity, called *embeddings*), and paste only those into the prompt.

## Memory for long tasks

The model forgets everything between requests, so long-running agents need deliberate memory:

- **Conversation history**: the simplest memory, but it grows without bound.
- **Summaries**: periodically replace old turns with a short summary of decisions and open questions.
- **Notes files**: let the agent write a progress file (for example `NOTES.md`) and read it back later. Coding agents use this to pick up work across sessions.
- **Structured state**: store facts the agent must not get wrong, such as a customer ID or a budget, in your application, and pass them in explicitly.

A good test: if the agent were restarted right now, with only its notes, could it continue? If not, it is relying on context that will eventually be lost.
