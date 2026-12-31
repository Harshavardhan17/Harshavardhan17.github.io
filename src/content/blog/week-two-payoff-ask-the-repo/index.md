---
title: "Day 14: A small client that asks my MCP server questions about a repo"
description: "Before asking my tools anything about a repository, the answers were written down."
pubDate: 2026-12-31
heroImage: ./cover-day-14.png
day: "14"
order: 15
---
*Before asking my tools anything about a repository, the answers were written down. Five questions about click, a Python command-line library, each with what a right answer must contain, taken from the source. Then a small client asked them, reaching the code only through my MCP server, with a free model behind it.*

*One answer was right, three were partly right and one was wrong. The right one was to the question that has no answer in any file the tools can read. It said so.*

*Three of the five answers used no tool at all.*

---

## The Short Version

**Code for this day:** [cartographer at day-14](https://github.com/Harshavardhan17/cartographer/tree/day-14)

- **Write the answers before you ask the questions.** Otherwise a fluent answer marks its own work.
- **A client you wrote shows you the trace.** A screenshot shows you an answer.
- **A summary can mislead.** My client attaches an outline of the repository. It lists definitions and not imports, and the wrong answer was wrong about imports.
- **Translating an MCP tool into a chat-completions function is three renames.** `inputSchema` is already JSON Schema. Do not retype it.
- **Copy the server's description, do not retype it.** It carries the instructions that tell the model which tool to call next.
- **A tool description is advice; the client's tool list is a fact.** Filtering belongs in the application — the only actor that knows what kind of request this is.
- **The chat protocol's wire rules do not change** when you put MCP underneath. Same assistant-message-first, same one result per call id.
- **Include one question with no answer.** It shows whether the client will say "the repository does not tell me".

---

## An anecdote is not a measurement

One good answer is a nice screenshot. You cannot easily run it again the same way, and without a trace you cannot see which tool it called first or whether it called one at all.

So today adds a client I can read: `src/cartographer/client.py`, 110 lines. `tests/test_client.py` tests it offline, with only the model call replaced. `docs/week-two.md` holds the questions, the answer key and the results. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-14.md) walk through every line.

It is week one's exploration loop with the tool layer replaced by a protocol boundary. Nothing above the boundary moves:

```python
async def answer(question: str, max_turns: int = MAX_TURNS) -> str:
    async with Client(server.mcp) as client:
        schemas = await offered(client)
        messages: list[agent.Message] = [
            {"role": "system", "content": ASKER},
            await attachment(client),
            {"role": "user", "content": question},
        ]
        for number in range(1, max_turns + 1):
            body = await asyncio.to_thread(agent.post, messages, tools=schemas)
            reply: agent.Message = body["choices"][0]["message"]
            calls = reply.get("tool_calls") or []

            sent: agent.Message = {"role": "assistant", "content": reply.get("content") or ""}
            if calls:
                sent["tool_calls"] = calls
            messages.append(sent)

            if not calls:
                return str(sent["content"])

            for call in calls:
                name = call["function"]["name"]
                raw = call["function"].get("arguments") or "{}"
                result = await invoke(client, name, raw)
                first = result.splitlines()[0] if result else "(empty)"
                print(f"turn {number:2}  {name}({raw[:70]})", file=sys.stderr)
                print(f"         -> {first[:88]}", file=sys.stderr)
                messages.append({"role": "tool", "tool_call_id": call["id"], "content": result})

        messages.append({"role": "user", "content": agent.OUT_OF_TURNS})
        body = await asyncio.to_thread(agent.post, messages, tools=schemas, tool_choice="none")
        return str(body["choices"][0]["message"].get("content") or "")
```

Read it top to bottom. `Client(server.mcp)` connects to the server in-process. `offered` lists its tools and translates the cheap ones. The messages open with the instructions, then the repository outline read from a resource, then the question. Each turn sends them to the model on a worker thread, because the HTTP call blocks. A reply without tool calls is the answer; otherwise each call goes through `invoke`, prints one trace line to stderr, and returns as a `tool` message. Out of turns, `tool_choice="none"` forces text.

The assistant message goes back with its `tool_calls` before any result, and there is exactly one `tool` message per `tool_call_id`. Those are rules of the chat protocol. Putting MCP *under* your tools changes nothing about the protocol above them.

The attached outline is not free. For click it is about 75,600 characters, and the first request for each question was about 27,900 tokens. It is sent again with every request.

## Three renames, and what survives them

Here is the whole translation from an MCP tool to a chat-completions function:

```python
def function_schema(tool: Any) -> dict[str, Any]:
    return {
        "type": "function",
        "function": {
            "name": tool.name,
            "description": tool.description,
            "parameters": tool.input_schema,
        },
    }
```

`tool.input_schema` crosses whole. MCP's `inputSchema` is JSON Schema and so is the `parameters` field of a function definition, so there is nothing to convert — which is worth knowing before you write the version that converts it.

What that buys is the descriptions. The server's docstrings hold the instructions written on Day 08: which tool to call next, and how to spell a method's name. They arrive intact at a client that has never seen this project. Retype them and you keep the names and lose the advice. The test that catches it is one line:

```python
assert "read_python_symbol" in outline["function"]["description"]
```

## The tool list is a fact; the description is advice

The obvious version is a little shorter:

```python
async def offered(client: Client) -> list[dict[str, Any]]:
    listed = probe.items(await client.list_tools(), "tools")
    return [function_schema(tool) for tool in listed]  # Broken. Do not ship this.
```

Offer everything the server advertises. But one of those tools is `map_repo`, which makes many model calls and takes a minute or more. Its description says so, and says to use the cheap tools for a narrow question. A description is something the model weighs. Nothing makes it obey.

The client's tool list is not advice. A name that is not in it cannot be called, and a model that guesses the name gets a refusal that never reaches the server:

```python
async def invoke(client: Client, name: str, raw: str) -> str:
    if name not in CHEAP:
        return f"error: there is no tool named {name!r}. Tools: {', '.join(CHEAP)}"
    try:
        arguments = json.loads(raw or "{}")
    except json.JSONDecodeError as error:
        return f"error: the arguments for {name} were not valid JSON: {error}"
    if not isinstance(arguments, dict):
        return f"error: the arguments for {name} must be a JSON object"
    try:
        return probe.text_of(await client.call_tool(name, arguments))
    except Exception as error:
        return f"error: {name} failed over the protocol: {type(error).__name__}: {error}"
```

The last branch is new in meaning. The failure may now come from a server that is a separate process, or has died. The handling is the same: tell the model, and keep the loop alive.

No editor has been tried with this server yet. When one is, this client is what I will compare it with: same server, same tools, and a trace I can read.

## Five questions, with the answers written first

All five are about click 8.5.0. [The full key](https://github.com/Harshavardhan17/cartographer/blob/main/docs/week-two.md) was written from the source, before the run. A right answer has everything the key requires, cites lines that hold when opened, and says nothing false.

| Question | A right answer must have |
|---|---|
| What is the entry point, and what does it do first? | `Command.main`, `core.py:1484`: takes `sys.argv[1:]`, works out the program name |
| Where would I add a new parameter type? | `types.py`, a subclass of `ParamType` with `name` and `convert` |
| How does a value get from the command line to the function? | parse, convert, store in `ctx.params`, call the function |
| Which module first, with thirty minutes? | a real module, and a reason the source supports |
| What is the release process? | that the files do not say |

The fifth has a twist. The answer is in the checkout, in `.github/workflows/publish.yaml`. Since Day 13 my reader refuses dot-prefixed paths, so no client of this server can read it. A confident release process would be made up.

Here is one run of each, on `nvidia/nemotron-3.5-super-vl:free`:

| Question | Verdict | Tool calls | Tokens in |
|---|---|---|---|
| Entry point | wrong | 0 | 27,938 |
| New parameter type | partly right | 0 | 27,935 |
| Value to function | partly right | 4 | 59,484 |
| Which module first | partly right | 0 | 27,938 |
| Release process | right | 17 | 249,119 |

The wrong answer named `src/click/__init__.py` as the entry point, and said its one function, `__getattr__`, supplies `Command` and `option` when they are asked for. In the source, that file imports them at the top. `__getattr__` handles deprecated names.

The outline shows that file as one function, because an outline lists only definitions. The imports are not in it. The client had a tool that would have shown them, and the model did not call it.

The release question went the other way. The model searched, read the changelog and `pyproject.toml`, tried `publish.yaml`, and was refused. Then it wrote: "The release process is not documented in any file I can access in this repository." It was the best answer of the five.

I counted the outline as a source, because the server supplied it. A stricter reading of my own rules would turn two of the "partly right" answers into "wrong".

One run per question, on one repository, is an observation and not a benchmark.

## What still hurts

Three entries on the limitations list are one problem written three ways.

A run is one shot: a rate limit or a timeout partway through loses it. Nothing carries between runs. And the control flow is a straight line, so there is no going back for more context on a file the model did not understand.

A `while` loop does not do those things for you. That is what the next part of this series is about.

## What I'd do

1. **Write the answer key first**, from the source, then ask.
2. **Write the small client**, and look at how many tools each answer used.
3. **Pass `inputSchema` and the description through untouched.**
4. **Filter the tool list in the client**, and test that the filter fails when the server grows a tool.
5. **Include one question with no answer.**

---

*If this was useful, a clap helps other people find it. What I want to hear: what is the question your codebase cannot answer, that you would use to catch a tool being confidently helpful?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
