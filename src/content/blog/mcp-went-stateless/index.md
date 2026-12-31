---
title: "Day 09: MCP went stateless. Check the date on any tutorial you follow"
description: "I started my new MCP server and wrote one line of JSON to its standard input: tools/list."
pubDate: 2026-12-31
heroImage: ./cover-day-09.png
day: "09"
order: 10
---
*I started my new MCP server and wrote one line of JSON to its standard input: `tools/list`. No greeting first, no exchange of capabilities, no session. It answered with its tools.*

*Before the 2026-07-28 revision that request was meant to wait for a handshake, and the same server shows it. Take the new metadata out of the request and it refuses: "Received request before initialization was complete".*

*Two things changed together, and only one is loud. Version 2 of the Python SDK renamed `FastMCP` to `MCPServer`, and the old import raises an error that names the new class. The other is the protocol dropping its handshake and its sessions, and nothing announces that. My server still answers an old-style `initialize`, for older clients, so a design built around a session starts up without complaint.*

*So before you follow an MCP tutorial, check which revision it was written for.*

---

## The Short Version

**Code for this day:** [cartographer at day-09](https://github.com/Harshavardhan17/cartographer/tree/day-09)

- **The protocol is stateless as of the 2026-07-28 revision.** The `initialize` handshake and sessions are gone from the spec, and every request carries its own protocol version and client capabilities in `_meta`.
- **An open stdio process is not a session.** The spec says it outright: a connection is not a conversation, and a server must not treat process identity as continuity.
- **State that spans requests MUST be an explicit identifier the client passes back** — in practice a server-minted handle travelling as an ordinary tool argument.
- **List results must not vary per connection.** They may vary by the authorization on the request, because that travels with the request.
- **On stdio, stdout is the transport.** Diagnostics go to stderr, which is where the spec now points you as protocol logging is deprecated.
- **A docstring is the tool description on the wire**, and a Python default becomes an optional JSON Schema field. Both are API surface; treat them like it.

---

## Why a protocol, and not just an import

At this point the project has four good tools for reading a repository, and exactly one thing in the world can call them: one Python module, in one process, driven from a terminal. MCP, the Model Context Protocol, is an open standard that lets any client discover a server's tools and call them. Over stdio, the client launches the server as a subprocess and they exchange JSON-RPC messages, small JSON requests and replies, through its standard input and output.

The alternative is to publish the tools module and require every consumer to be Python, in the same process, on a compatible version.

| | Import the module | A wrapper you design | MCP over stdio |
|---|---|---|---|
| **The consumer must** | be Python, in-process, on a compatible version | learn your endpoint shapes, your errors, your discovery format | launch a subprocess and speak a protocol it already speaks |
| **You own** | nothing extra | the schema format, the discovery format, and every client | the tools, plus the SDK and the 30 packages it brought into my environment |
| **Right when** | the caller is your own code | you control the only client and always will | the caller is an editor or an agent you did not write |

## The handshake is gone, and so is the session

[The 2026-07-28 revision](https://modelcontextprotocol.io/specification/2026-07-28/changelog) removed the `initialize` / `notifications/initialized` exchange. Every request now declares its own protocol version and the client's capabilities inline. This is the request I sent, spread out for reading:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

Both keys are required on every request; a server must reject a request without them with `-32602`. Mine did when I left out the capabilities key, and its error named the missing key. Every server must implement `server/discover`, which reports supported versions, capabilities and identity, but a client need not call it, and it is not a handshake: nothing is remembered afterwards.

The rest, from the published changelog: `Mcp-Session-Id` removed; list results no longer varying per connection; SSE resumability removed, so a broken stream loses the in-flight request; `ping` and `logging/setLevel` removed (my server answers both with "Method not found"); roots, sampling and logging deprecated. Server-initiated requests are gone too: the server returns an incomplete result and the client retries the original request carrying the answers.

The base specification states the rule directly: a server processes each request independently, and no state should be inferred from previous requests, *even those on the same connection or stream*. The note underneath is the one to remember: an open connection, such as a stdio process, is not a conversation or a session, and a server must not treat connection or process identity as a proxy for continuity.

## Statelessness shows up as a design constraint

Today adds one dependency, `mcp[cli]>=2.2,<3`, and four files. `src/cartographer/server.py` is the server, `src/cartographer/probe.py` a small client you run by hand, `tests/test_server.py` the offline tests, and `docs/mcp.md` your record of what changed. This is the whole server, minus the two lines that run it.

```python
import sys

from mcp.server import MCPServer
from mcp.server.mcpserver.exceptions import ToolError

from cartographer import tools

mcp = MCPServer("cartographer")

@mcp.tool()
def list_repo_files(pattern: str) -> str:
    """List files in the repository this server was started against, whose path matches
    a glob pattern such as '*.py' or 'src/**/*.py'. Paths come back relative to the
    repository root. Start here: it is the cheapest way to learn the shape of a
    repository you have not seen. Returns at most 200 paths, so narrow the pattern if
    you hit the cap.
    """
    try:
        return tools.list_files(pattern)
    except tools.ToolError as error:
        raise ToolError(str(error)) from error

def main() -> None:
    print(f"[cartographer] serving {tools.SANDBOX}", file=sys.stderr)
    mcp.run()
```

`MCPServer("cartographer")` creates the server. `@mcp.tool()` registers the function under it as a tool, and the SDK builds the tool's name, input schema and description from the function's name, signature and docstring. `mcp.run()` serves over stdio by default: requests in on stdin, replies out on stdout.

**The tool takes no repository path.** It could: an argument is exactly where per-request state belongs. But the root is also the sandbox, the folder the tools may read, and the caller should not choose that. So it is fixed before the process starts. One process, one repository.

**The boundary had a hole.** Testing this server, I sent the pattern `../*` and got back file names from above the root. The bug dated from Day 06, when only my own agent could send a pattern. `list_files` now refuses it. The `except` is there because the SDK hides the text of unexpected errors; its own `ToolError` tells the client what to send instead.

**The docstring is the description that goes on the wire.** It earns the same treatment as a hand-written schema: name the workflow, state the limit, put the format beside the argument.

**`pattern` has no default.** A Python default becomes an optional field in the generated schema, and an optional field is one a model can silently omit.

**The only diagnostic goes to stderr.** The spec says a stdio server must not write anything to stdout that is not a valid MCP message, and names stderr as the replacement for protocol logging. I tested a stray `print()`. SDK 2.4.1 protects you part of the way: flushed inside the tool, the text was diverted to stderr. Printed before `mcp.run()`, it landed on stdout, in front of the reply.

## A client small enough to put in a test

The SDK will connect a client to a server object in the same process: no subprocess, no socket, no framing. So the first real client connection lives in the test suite. `rpc` opens a `Client` on `server.mcp`, calls one of its methods by name, and uses `asyncio.run` so ordinary synchronous tests can call it.

```python
def rpc(method: str, *arguments: Any) -> Any:
    async def action() -> Any:
        async with Client(server.mcp) as client:
            return await getattr(client, method)(*arguments)

    return asyncio.run(action())
```

A fresh connection per call looks wasteful, and it keeps the tests honest: none of them can quietly depend on something an earlier request did.

```python
def test_the_docstring_is_what_reaches_the_client_as_the_description() -> None:
    description = named("list_repo_files").description

    assert "glob" in description
    assert "at most 200 paths" in description
    assert len(description) > 120

def test_the_input_schema_is_generated_from_the_python_signature() -> None:
    schema = named("list_repo_files").input_schema

    assert schema["type"] == "object"
    assert list(schema["properties"]) == ["pattern"]
    assert schema["required"] == ["pattern"]
```

I broke both on purpose. With the docstring deleted, the tool still worked and the client received an empty description; only the first test failed. With a default on `pattern`, `required` vanished from the schema; only the second failed.

One caveat. The spec pins the wire format; the SDK's Python names are a separate thing, renamed wholesale at 2.0: `isError` to `is_error`, `inputSchema` to `input_schema`. That is why `probe.py` reads results through four small accessors in one module.

[Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-09.md) cover every line of all four files.

## What I'd do

1. **Read the changelog before the SDK docs.** You build against the protocol rather than someone's memory of it.
2. **Pin the major version.** `mcp[cli]>=2.2,<3`, because 2.0 renamed much of the Python surface, and the next major may not fail as helpfully.
3. **Write down what statelessness costs you.** Mine is one line: one server process, one repository.
4. **Treat the docstring as API surface** and test it.
5. **Send every diagnostic to stderr on day one**, even if your SDK catches some mistakes.
6. **Make the first client connection an in-memory one.** A protocol you can exercise in a unit test is a protocol you will keep exercising.

---

*If this was useful, a clap helps other people find it. I am curious how widely this has landed: what is the oldest piece of AI-tooling advice you are still carrying that turned out to have been retracted by the thing it described?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
