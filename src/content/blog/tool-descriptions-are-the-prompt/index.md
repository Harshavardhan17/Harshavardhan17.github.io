---
title: "Day 08: Your tool descriptions are the prompt. Write them like a contract"
description: "The first full run on click spent 686,761 input tokens, and most of what it read was one file."
pubDate: 2026-12-31
heroImage: ./cover-day-08.png
day: "08"
order: 9
---
*The first full run on click spent 686,761 input tokens, and most of what it read was one file. Between turns three and ten it went through all 3,799 lines of `core.py` in thirteen slices, because a slice of a file was the smallest thing it could ask for.*

*Tool results stay in the transcript, so each slice was sent again with every later request.*

*So I added two tools, rewrote the descriptions, left both prompts alone and ran it again. It outlined `core.py` before reading any of it, and exploring took 39% fewer input tokens.*

*It also produced no map. The final JSON hit the output cap three times running. And on the way, one of my own error messages told the model to choose between `Command.main`, `Command.main` and `Command.main`.*

---

## The Short Version

**Code for this day:** [cartographer at day-08](https://github.com/Harshavardhan17/cartographer/tree/day-08)

- **The model never sees the code behind a tool.** It sees a name, a description and a parameter schema, sent with every request. Those three strings are the entire interface.
- **A tool result is fetched once and paid for repeatedly**, because it stays in the transcript.
- **Give the model a unit smaller than a file.** `ast` turns a module into named spans, so an outline costs one line per symbol and a read returns one definition.
- **Every description should name the next tool to call**, and a last-resort tool should say when *not* to use it.
- **Error strings are prompt text.** Mine failed that test on real code, and it cost turns.
- **Cheaper is not the same as finished.** One run on one repository: fewer tokens, better line numbers, no map.

---

## A file is the wrong unit

Python hands you a better one for free. `ast`, the standard library's parser, turns a module into a tree of nodes, each knowing its first and last line.

Three files carry today's change. A new `src/cartographer/symbols.py` answers one question, what does this source define and on which lines, and knows nothing about the filesystem. `tools.py` gains two tools built on it: `outline`, which lists a file's symbols with their line ranges, and `read_symbol`, which returns one definition. A new `tests/test_symbols.py` pins both offline. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-08.md) explain every line of all three.

```python
def span_of(node: Definition, name: str) -> Span:
    start = min([node.lineno] + [marker.lineno for marker in node.decorator_list])
    kind = "class" if isinstance(node, ast.ClassDef) else "function"
    return Span(name=name, kind=kind, start=start, end=node.end_lineno or node.lineno)
```

`span_of` turns one definition node into a `Span`: a name, a kind, and first and last line.

The `min` over decorator line numbers is the detail that matters. `node.lineno` on a decorated function points at the `def`, not at the `@`, so the naive span hides `@property`, and nothing left on the page says it is an attribute.

Module-level constants are in the index too. This is the outline of one of the project's own files, shortened:

```text
src/cartographer/budget.py: 13 symbols across 90 lines
lines     7-7     constant SOURCE_SUFFIXES
lines     8-17    constant SKIP_DIRECTORIES
lines    23-29    function source_files
lines    32-34    function measure
lines    41-66    class    Meter
lines    49-52    function Meter.record
lines    54-60    function Meter.dollars
lines    75-86    function main
```

Two offline tests hold the claim down: an outline is under a quarter of the file it describes, and one symbol from a 400-line module is under a tenth. They fail when someone "improves" the outline into something that quotes source.

## The system prompt is the wrong place to say it

The model still has to be told to prefer the new tools. The reflex is a line in the system prompt. Resist it, for two reasons.

It ruins the measurement: change the tools and the prompt in one commit and you have two variables and no result.

And it puts the instruction in the wrong place. Both texts are resent with every request, so neither is read more often. The difference is what they are attached to. A description travels with its tool: swap the toolset and the advice goes with it, and a parameter's description names the exact field it governs. A system prompt has to be kept in step by hand.

Mine was not. It still says "the only things you know are what list_files and read_file return", and names neither new tool. The model called `outline` on its second turn anyway, on four Python files at once. Only the tool schemas could have told it to.

## Four rules for a description

```python
function_tool(
    "read_symbol",
    "Read the source of one named symbol from a Python file, as numbered lines with "
    "its decorators. Spell the name exactly as outline printed it: a method is "
    "'ClassName.method'. This is the cheapest way to read code, because it returns one "
    "definition instead of one file. Refuses a symbol over 400 lines and tells you "
    "which line it starts on.",
    {
        "path": {
            "type": "string",
            "description": "Path to a .py or .pyi file, relative to the repository root.",
        },
        "name": {
            "type": "string",
            "description": "A symbol name from outline, such as 'main' or 'Meter.record'.",
        },
    },
)
```

**Name the next tool.** `list_files` points at `outline`, `outline` points at `read_symbol`. Four separate signatures leave the order to be guessed; a chain states it.

**Describe a last resort by when not to use it.** `read_file` stays, because a README is something a newcomer must read and an AST cannot help with. Its description now opens by narrowing itself to files like that.

**State the limit in the caller's units.** Two hundred paths, four hundred lines, one definition.

**Put the format next to the field.** `'ClassName.method'` in the `name` description sits on the parameter being filled in. In 50 calls the model never got that format wrong.

| | Say it in the system prompt | Say it in the tool description | Delete `read_file` outright |
|---|---|---|---|
| **The model reads it** | in every request, whichever tools are attached | in every request, on the tool and field it governs | never; it is not advice, it is a wall |
| **Fails when** | the tools change and the prompt does not | the model ignores a description, which happens | the repository holds a README, a lockfile, or any non-Python file |
| **Right when** | the instruction is about the task | the instruction is about how to make a call | the behaviour must never happen at any cost |

## Errors are descriptions too

Every failure path in the new tools is meant to be an instruction rather than a complaint.

```python
def read_symbol(path: str, name: str) -> str:
    source, spans = parsed(path)
    found = symbols.matches(spans, name)
    if not found:
        available = ", ".join(span.name for span in spans[:40]) or "nothing"
        raise ToolError(f"{path} has no symbol named {name!r}. It defines: {available}")
    if len(found) > 1:
        candidates = ", ".join(span.name for span in found)
        raise ToolError(f"{name!r} is ambiguous in {path}; ask for one of: {candidates}")
    span = found[0]
    if span.length > MAX_LINES:
        raise ToolError(
            f"{path}:{span.name} is {span.length} lines, over the {MAX_LINES} line cap; "
            f"read it with read_file from line {span.start}"
        )
    header = f"{path} {span.kind} {span.name} lines {span.start}-{span.end}"
    return f"{header}\n{symbols.numbered(source, span.start, span.end)}"
```

`parsed` runs the sandbox check, refuses non-Python and turns a `SyntaxError` into a message. `matches` returns every candidate, so the function can tell none from one from several; it also resolves a bare method name, so `"record"` finds `Meter.record`.

Then it met click, which declares `main` three times: two `@overload` stubs for type checkers, then the real one. My index lists all three under one name, so the "ambiguous" message offered the same name three times, an instruction nobody can follow. The model tried it again on the next turn, got the same answer, then gave up and read the line range from the outline with `read_file`. Seven of its 50 `read_symbol` calls ended this way.

My tests never caught it, because my sample file has no overloads. I have left the bug in and listed it in the README, so the code tagged today is the code I measured. (It is still there on Day 30.) The repair is to offer line ranges when names repeat.

## Measure it, and stop the leak first

The baseline is the click run of Day 07. The new run used the same commit, model and sampling config, with one variable: `CARTOGRAPHER_TOOLSET`, which is `coarse` for the old pair of tools and `symbol` for the new four. Before you trust the comparison, close the leak.

```python
def test_dispatch_refuses_a_tool_the_current_toolset_does_not_advertise(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    monkeypatch.setattr(tools, "TOOL_SCHEMAS", tools.toolset("coarse"))

    result = tools.dispatch("read_symbol", '{"path": "app.py", "name": "helper"}')

    assert result.startswith("error: there is no tool named 'read_symbol'")
    assert "read_file" in result
```

`HANDLERS` is the executor and `TOOL_SCHEMAS` the contract: a tool has to be advertised, not merely implemented. Without that clause, a model that guesses `read_symbol` during a baseline run gets it, and the comparison is silently worthless.

| click 8.5.0, one run each | Day 07, `coarse` | Day 08, `symbol` |
|---|---|---|
| **Tokens in, exploring** | 604,406 | 371,635 |
| **Tokens in, first synthesis request** | 82,355 | 41,930 |
| **Tokens in, whole run** | 686,761 | 503,755 |
| **Tokens out, whole run** | 5,326 | 10,611 |
| **Requests** | 15 | 18 |
| **Turns used** | 13 of 14 | 14 of 14 |
| **Files opened or outlined** | 19 | 6 |
| **Key symbols on the cited line** | 11 of 13 | 16 of 16, in a cut-off reply |
| **Map written** | yes | no |

**Better:** the reading got cheaper, and the line numbers got right. I opened all sixteen, and each is the line of the definition.

**Worse:** it spent every turn, looked at six files instead of nineteen, and never opened the parser or the types. Then synthesis hit the 2,048-token output cap. The two repair attempts returned the same 7,316 characters and cost 90,190 input tokens.

**Still wrong:** the reply says `CliRunner.invoke`, click's test helper, calls `main` with `standalone_mode=False`, high confidence, citing lines 596-739. It passes no such argument. The run had only seen that method in an outline: a correct line number on code it never read, so the invention now looks well sourced.

One run each on one repository is an observation, not a benchmark. The toolset also bundles new tools with new wording, so I cannot say how much each contributed.

## What I'd do

1. **Read the trace of a real run before optimising anything.** Mine pointed at one file.
2. **Change the unit before the wording.** Better prose about a file-shaped tool is still file-shaped.
3. **Write the description as a contract**: what it returns, what it costs, what to call next, and the exact format of every argument.
4. **Put call-site instructions in the tool, task instructions in the prompt.**
5. **Follow your own error messages.** If you cannot act on one, neither can the model.
6. **Gate the experiment in code**, change one thing, and write down the run that failed.

---

*If this was useful, a clap helps other people find it. I would like to hear the reverse case: which tool description have you rewritten and watched a model immediately start using correctly, and what was the sentence that did it?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
