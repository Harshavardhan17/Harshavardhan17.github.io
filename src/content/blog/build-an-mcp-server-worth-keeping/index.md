---
title: "Day 11: Build an MCP server you will actually keep using"
description: "I put the expensive tool on the server the obvious way: call the mapper, return the map."
pubDate: 2026-12-31
heroImage: ./cover-day-11.png
day: "11"
order: 12
---
*I put the expensive tool on the server the obvious way: call the mapper, return the map. Then I called it with no API key, so it failed in about ten milliseconds, before any model was reached.*

*The next answer was about the wrong repository. The server had been started on this project. Asked for a file listing, it named a file from click. No error, no warning.*

*Mapping a repository points a module-level global at whatever it is exploring, and nothing had put it back. One failed call, and every other tool on the server was answering about somewhere else.*

*That is the shape of the whole day. The tool is easy. The boundary it sits on is where the bugs live.*

---

## The Short Version

**Code for this day:** [cartographer at day-11](https://github.com/Harshavardhan17/cartographer/tree/day-11)

- **The expensive tool breaks assumptions the cheap ones never tested.** It runs for a minute or more, it changes state the others read, and it can fail halfway.
- **A blocking call inside an `async def` tool stalls the whole server.** A plain `def` tool does not, on version 2 of the Python SDK.
- **Process state needs cleaning up by hand.** A global one tool repoints is a bug for every other tool on the server.
- **A server launched by an editor may not see your shell's variables.** Check for what you need, and say what is missing.
- **A model-supplied number that controls how many paid calls you make is not a number you pass through.** Clamp it, and require it.
- **The cheap tools need no key**, so the server is useful without one.

---

## A minute-long tool breaks two things at once

Everything on the server so far is cheap: filesystem reads and a syntax-tree walk. The thing the project exists to do — produce an onboarding map — has been reachable only from a terminal. Wrapping it looks like four lines:

```python
@mcp.tool()
def map_repo(root: str, max_turns: int) -> str:
    """Explore a repository and return a full onboarding map."""
    return mapper.render(mapper.map_repo(pathlib.Path(root), max_turns=max_turns))  # Broken.
```

It does two things nothing on the server has done before.

**It repoints a global that four other tools read.** `mapper.map_repo` calls `set_sandbox(root)`, because that is how the reader tools learn which repository they may touch, and `tools.SANDBOX` is a module-level value. One call redirects every other tool on the server until the process ends, and the client cannot tell.

**It runs for a long time.** My Day 08 mapping run took about 94 seconds. Whether the server can answer anything else meanwhile depends on one keyword. I put a two-second stand-in for the mapper behind three versions of the tool, and sent a cheap request straight after it:

| How the slow tool is written | The cheap request was answered after |
|---|---|
| `def`, blocking work inside | 0.08 s |
| `async def`, blocking work inside | 2.06 s |
| `async def`, work handed to `asyncio.to_thread` | 0.09 s |

[Version 2 of the SDK runs plain `def` tools on a worker thread](https://py.sdk.modelcontextprotocol.io/v2/migration/#sync-handler-functions-now-run-on-a-worker-thread); version 1 ran them on the event loop, the single loop that serves every request. So `async def` is the version to be careful with. I use it with `to_thread`, which says in the code where the slow work goes.

## The lines that keep it honest

`server.py` gains `map_repo`, a worker function called `rendered_map`, and an onboarding prompt; `pyproject.toml` gains a console command; `tests/test_server.py` gains a stand-in mapper and eleven tests. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-11.md) explain every line; here are the ones that matter.

```python
def rendered_map(root: pathlib.Path, max_turns: int) -> str:
    with MAPPING:
        previous = tools.SANDBOX
        try:
            return mapper.render(mapper.map_repo(root, max_turns=max_turns))
        finally:
            tools.set_sandbox(previous)
```

```python
@mcp.tool()
async def map_repo(root: str, max_turns: int) -> str:
    """Explore a repository from scratch and return a full onboarding map: entry points,
    the symbols that carry the weight, how data moves, where a first change would go, and
    the evidence behind each claim. Takes an absolute path to a repository on this
    machine, and a turn budget between 1 and 20 - higher values are clamped. This is the
    expensive tool: it makes many model calls and takes a minute or more. For a question
    about one file or one symbol, use outline_python_file and read_python_symbol instead.
    """
    if not os.environ.get("OPENROUTER_API_KEY"):
        raise ToolError(
            "OPENROUTER_API_KEY is not set in this server's environment. A server launched "
            "by an editor may not inherit your shell's exports."
        )
    target = pathlib.Path(root).expanduser().resolve()
    if not target.is_dir():
        raise ToolError(f"{root} is not a directory")
    budget = min(max(max_turns, 1), MAX_TURNS)
    return await asyncio.to_thread(attempt, rendered_map, target, budget)
```

The tool checks the key first, resolves `root` to an absolute path and refuses anything that is not a directory, all before a cent is spent. `attempt` is the shared helper from Day 10. It now also passes on a provider error, such as a rate limit, and a map that never became valid JSON, which is how my Day 08 run ended. Otherwise the SDK would hide the reason.

`MAPPING` is a `threading.Lock` held by the worker thread, because two concurrent maps would fight over `tools.SANDBOX`, and a cancelled call stops the coroutine, not the thread. The lock only orders maps against maps. A cheap call that lands mid-map is still answered about the mapped repository; I checked, and it is. The `finally` limits that to the length of the run.

Without the `finally` the server keeps working and keeps lying. This is its test:

```python
def test_map_repo_puts_back_the_root_the_other_tools_serve(
    monkeypatch: pytest.MonkeyPatch,
    stub_mapper: list[tuple[pathlib.Path, int]],
    tmp_path: pathlib.Path,
) -> None:
    served = tmp_path / "served"
    other = tmp_path / "other"
    served.mkdir()
    other.mkdir()
    monkeypatch.setattr(tools, "SANDBOX", served.resolve())

    call("map_repo", {"root": str(other), "max_turns": 4})

    assert tools.SANDBOX == served.resolve()
```

The stand-in for the mapper calls `set_sandbox` itself, because the real one does. Skip that and this test passes with the `finally` deleted. A second test runs the real mapper with only the network call replaced by an error.

`min(max(max_turns, 1), MAX_TURNS)` clamps a number the model chose. `max_turns` is required rather than defaulted, so the caller has to state a budget, and the clamp means it does not matter what it states. At the cap, one call is up to 24 requests.

One thing it does not limit is `root`. The caller can name any directory the process can read, and what the agent reads there goes to the model provider. That needs its own fix.

## The environment an editor hands you

An MCP client launches a **command**. `uv run python -m cartographer.server` is not one — it is three arguments and an assumption about the working directory. A `[project.scripts]` entry mapping `cartographer-mcp` to `cartographer.server:main` gives you an absolute path to an executable that knows its own interpreter, which is what you can paste into a config and have work.

The subprocess may then start without your API key. [The MCP debugging guide](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging) says servers launched over stdio inherit only a limited subset of environment variables. I launched the command with the Python SDK's own client, with a placeholder key set in the parent: the server did not receive it. Without the guard, the client would see `Error executing tool map_repo` and nothing else.

So the guard runs first and names the variable. How does the key get in?

| | Export in a shell, launch the editor from it | An `env` block in the client's config file | Give it no key at all |
|---|---|---|---|
| **Where the secret lives** | that shell's environment, until it closes | plain text on disk, in a file backup software copies | nowhere |
| **What should work** | everything, if the client passes the variable on | everything | four cheap tools, both resources, both prompts |
| **What it costs you** | remembering to export before launching | a secret you now have to rotate | the one tool that spends money |

The third column is not a failure state. Launched that way, serving click, my server read the index and listed files, and `map_repo` said which variable was missing.

Set `CARTOGRAPHER_ROOT` in the client's config, though. Without it the server serves whatever directory it was started in.

## Routing belongs in a prompt

The server now has one tool that costs money and four that do not. The description says which is which, and a prompt can say it again at the moment someone asks a question.

```python
@mcp.prompt()
def onboarding_questions(question: str) -> str:
    """Answer a newcomer's question about this repository, grounded in the code."""
    return (
        f"Question about this repository: {question}\n\n"
        f"Attach {OUTLINE_URI} first. It is every symbol in the repository with its line "
        f"range, and it will usually tell you which file to open. Then use "
        f"outline_python_file and read_python_symbol to read only the definitions you "
        f"need, and read_repo_file for anything that is not Python.\n\n"
        f"Answer with file paths and the line numbers the tools returned. Where the "
        f"repository does not answer the question, say so; do not fill the gap. Do not "
        f"call map_repo unless the question is asking for a whole overview - it is slow "
        f"and it spends model tokens."
    )
```

Every clause is routing: outline first, then the cheap tools, the expensive one only for an overview, and say so when the code does not answer.

What I have not done yet is the part that decides whether you keep it: run a full map through the server, or ask a question from a real editor. Everything above was tested with the project's own client and no model.

## What I'd do

1. **Never block inside an `async def` tool.** Use a plain `def`, or hand the work to a thread.
2. **Search your server for module-level state** and ask what two concurrent requests do to it.
3. **Restore anything you repoint in a `finally`**, and test it on the failing path too.
4. **Check for required environment at the top of the tool**, and name the variable in the message.
5. **Clamp every model-supplied number** that maps onto money or time.
6. **Ship it without the key first.** The cheap tools do not need one.

---

*If this was useful, a clap helps other people find it. I am curious where else this bites: what is the worst piece of shared mutable state you have found in a server, and how did you notice it?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
