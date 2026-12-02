---
id: agent-skills
title: Agent Skills
summary: Package reusable know-how as a SKILL.md folder that an agent loads only when a task needs it.
level: beginner
minutes: 25
topics: [skills]
objectives:
  - Describe what a skill is and the problem it solves
  - Write a SKILL.md with valid name and description front matter
  - Explain progressive disclosure and why the description matters most
  - Choose between a skill, an MCP server and a system prompt
checkpoints:
  - id: required-fields
    section: 2
    kind: choice
    question: Which front matter fields does every SKILL.md need?
    choices:
      - title and version
      - name and description
      - id and tools
      - author and license
    answer: 1
    explanation: A skill needs a name (lowercase letters, numbers and hyphens) and a description that says what it does and when to use it.
  - id: progressive
    section: 3
    kind: short
    question: Why can an agent have dozens of skills installed without filling its context window?
    reference: Progressive disclosure - at startup only each skill's name and description are loaded; the full SKILL.md body and any bundled files are read only when a task needs that skill.
    key_points:
      - [name, description, metadata, summary, short]
      - [only when, when needed, on demand, relevant, needed, later, loaded when]
      - [progressive, disclosure, lazy, lazily]
    min_points: 2
    explanation: Only names and descriptions sit in context up front. The body and extra files load on demand, so unused skills cost almost nothing.
  - id: skill-or-mcp
    section: 4
    kind: choice
    question: Your team wants the agent to follow your house style for writing incident reports. What fits best?
    choices:
      - An MCP server
      - A skill with the template and guidelines
      - Fine-tuning a new model
      - A cron job
    answer: 1
    explanation: Know-how, procedures and templates are what skills are for. An MCP server is for connecting the agent to external systems and live data.
---
## What a skill is

A **skill** is a folder that teaches an agent how to do a particular kind of task: instructions, plus optional scripts, templates and reference files. Think of it as an onboarding guide you hand to a capable new colleague, which they open only when the task calls for it.

Skills solve a common problem: you keep pasting the same long instructions ("here is how we write release notes", "here is how to fill in this form") into prompts. A skill packages that know-how once, and the agent pulls it in automatically when relevant.

Agent Skills is an open format. Claude Code, the Claude apps and API, and a growing number of other agent tools can load the same skill folders.

```text
release-notes/
├── SKILL.md            # required: front matter + instructions
├── template.md         # optional reference file
└── scripts/
    └── changelog.py    # optional script the agent can run
```

## Writing SKILL.md

`SKILL.md` starts with YAML front matter, followed by Markdown instructions:

```markdown
---
name: release-notes
description: Write release notes from merged pull requests in our house style. Use when the user asks for release notes, a changelog entry, or a summary of what shipped.
---

# Release notes

## Steps
1. Run `python scripts/changelog.py --since <last tag>` to list merged pull requests.
2. Group changes into Added, Changed and Fixed. Skip internal refactors.
3. Fill in `template.md`. One line per change, written for users, not developers.

## Style
- Lead with the user benefit: "You can now export reports as CSV."
- Link each item to its pull request.
```

The two required fields:

- **name**: lowercase letters, numbers and hyphens (for example `release-notes`), at most 64 characters.
- **description**: what the skill does **and when to use it**, at most 1024 characters. This is the most important line you will write, because it is how the agent decides whether to load the skill.

In Claude Code, project skills live in `.claude/skills/<name>/SKILL.md` (shared with your team through the repository) and personal skills in `~/.claude/skills/<name>/SKILL.md`.

## Progressive disclosure

Skills load in stages, so an agent can have many installed at little cost:

1. **At startup**: only each skill's `name` and `description` go into the context.
2. **When a task matches**: the agent reads the full `SKILL.md` body.
3. **Only if needed**: it opens the extra files or runs the scripts that `SKILL.md` points to.

This is why the description must be specific. *"Helps with documents"* will be loaded at the wrong times or not at all. *"Fill in the Acme expense-report PDF from receipts. Use when the user mentions expenses, receipts or reimbursement"* tells the agent exactly when it applies.

Tips for good skills:

- Keep `SKILL.md` focused; move long reference material into separate files and say when to read them.
- Prefer **scripts** for steps that must be exact (parsing, calculations, file conversion); the agent runs the script instead of improvising.
- Test the trigger: ask for the task in a few different phrasings and check that the skill loads.
- Treat third-party skills like code: read them before installing, especially any scripts.

## Skills, MCP servers and prompts

| Use | When you want to… |
| --- | --- |
| **System prompt** | Set rules and context that apply to every request |
| **Skill** | Teach a procedure, template or house style that applies to some tasks |
| **MCP server** | Connect the agent to an external system: an API, a database, live data or actions |

They work well together. For example, an MCP server gives access to your ticket system, and a skill explains how your team triages tickets using that server's tools.
