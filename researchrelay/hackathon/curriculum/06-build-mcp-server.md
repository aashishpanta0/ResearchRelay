---
id: build-mcp-server
title: Build your first MCP server
summary: Hands-on - write a small Python MCP server with a tool and a resource, test it with the Inspector, and connect it to an agent.
level: intermediate
minutes: 40
topics: [mcp, hands-on]
objectives:
  - Create an MCP server with the official Python SDK
  - Expose a tool and a resource with typed inputs and clear descriptions
  - Test the server with the MCP Inspector
  - Connect it to an MCP host and debug common failures
checkpoints:
  - id: schema-source
    section: 2
    kind: choice
    question: With FastMCP, where does a tool's input schema come from?
    choices:
      - You must write the JSON Schema by hand in a separate file
      - From the Python function's type hints, and its docstring becomes the description
      - The model guesses it from the function name
      - From the README
    answer: 1
    explanation: FastMCP reads the parameter names and type hints to build the schema, and uses the docstring as the description the model sees.
  - id: stdout
    section: 4
    kind: short
    question: Your stdio server works in a terminal but the host shows "connection closed" as soon as it starts. You added print() calls for debugging. What is wrong?
    reference: In the stdio transport, standard output carries the JSON-RPC protocol messages, so print() to stdout corrupts the stream; log to standard error (or a file) instead.
    key_points:
      - [stdout, standard output, print]
      - [stderr, standard error, logging, log file, file]
      - [protocol, json-rpc, json, corrupt, corrupts, messages, stream, breaks]
    min_points: 2
    explanation: Over stdio, stdout is the protocol channel. Anything else printed there breaks the JSON-RPC stream. Use logging to stderr.
---
## Set up

You need Python 3.10 or newer. In a new folder, create a virtual environment and install the official MCP Python SDK with its command-line extras:

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install "mcp[cli]"
```

(If you use `uv`, `uv init` then `uv add "mcp[cli]"` does the same.)

There are official SDKs for other languages too, including TypeScript (`@modelcontextprotocol/sdk`), with the same concepts. This lesson uses Python because it is the shortest path to a working server.

## A server with one tool

Create `notes_server.py`:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("notes")
NOTES: dict[str, str] = {}


@mcp.tool()
def add_note(title: str, body: str) -> str:
    """Save a note under a short title. Overwrites a note with the same title."""
    NOTES[title] = body
    return f"Saved note '{title}' ({len(body)} characters)."


@mcp.tool()
def search_notes(query: str) -> list[str]:
    """Return the titles of notes whose title or body contains the query (case-insensitive)."""
    q = query.lower()
    return [t for t, b in NOTES.items() if q in t.lower() or q in b.lower()]


if __name__ == "__main__":
    mcp.run()  # stdio transport by default
```

What FastMCP does for you:

- The decorator registers each function as a **tool**.
- Parameter names and **type hints** become the input JSON Schema.
- The **docstring** becomes the description, the text the model reads to decide when to call the tool. Write it carefully.
- It handles the protocol: initialization, `tools/list`, `tools/call` and errors.

## Add a resource

Resources expose data by URI for the application to read. Add this above the `if __name__` line:

```python
@mcp.resource("notes://{title}")
def read_note(title: str) -> str:
    """The full text of one note."""
    return NOTES.get(title, f"No note titled '{title}'.")
```

Now the server offers two tools and a resource template. Tools are for actions the model decides to take; the resource lets the application attach a note's text as context.

## Test it with the Inspector

The **MCP Inspector** is a small web app that connects to your server so you can call tools by hand before involving a model:

```bash
mcp dev notes_server.py
```

(Or, with Node.js installed: `npx @modelcontextprotocol/inspector python notes_server.py`.)

In the Inspector, connect, open **Tools**, run `add_note`, then `search_notes`. Check that the descriptions read well and the schemas look right.

Common problems:

- **Connection closes immediately**: something is writing to **stdout**. In stdio mode, stdout carries the protocol. Use `logging` (which writes to stderr) instead of `print()`.
- **Import errors**: the Inspector or host is using a different Python. Point it at the interpreter inside `.venv`.
- **Tool never gets chosen by the model**: improve the name and docstring; say when to use it.

## Connect it to an agent

Register the server with an MCP host. For Claude Code, from your project folder:

```bash
claude mcp add notes -- /full/path/to/.venv/bin/python /full/path/to/notes_server.py
```

Then start Claude Code, run `/mcp` to see that `notes` is connected, and ask: *"Save a note called groceries with eggs and milk, then find notes mentioning milk."*

Other hosts (Claude Desktop, IDEs) take a similar JSON configuration with the command and arguments to start the server.

**Ideas to extend it for the hackathon:**

- Persist notes to a SQLite file instead of a dictionary.
- Wrap a real API you use (weather, GitHub issues, a course timetable) with two or three well-described tools.
- Run it over HTTP with `mcp.run(transport="streamable-http")` so teammates can share one server.
- Add input validation and actionable error messages, and keep anything destructive behind a clearly named separate tool.
