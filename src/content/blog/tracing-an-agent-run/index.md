---
title: "Day 26: Observability: tracing a run you can actually debug"
description: "On Day 20, one scan of a library used 2,836,001 tokens in 20 requests."
pubDate: 2027-01-01
heroImage: ./cover-day-26.png
day: "26"
order: 27
---
*On Day 20, one scan of a library used 2,836,001 tokens in 20 requests. On Day 23, a scan of the same library used 133,493 in 11.*

*I have the logs of both. They list every tool call, line by line. They do not tell me what made the first one so big.*

*So I wrote down one question: which single tool result put the most text into my requests, and which step used the most tokens? Then I added tracing, and ran one more scan to answer it.*

*The answer was one list. It names what is in the largest source file, and it has 7,465 characters. It came early, so it was sent 15 times. And still it was only 7% of the text. There was no single culprit.*

---

## The Short Version

**Code for this day:** [cartographer at day-26](https://github.com/Harshavardhan17/cartographer/tree/day-26)

- **A log is a list. A run is a tree.** What a log line lacks is its parent.
- **Four kinds of spans are enough for my agent:** a step, a decision, a request to the model, a tool call.
- **Every request sends the whole conversation again.** So the cost of a file is its size times the requests that follow.
- **The trace must not become a leak.** Mine keeps names, sizes and tokens, and no content.
- **The default would have leaked.** OpenTelemetry saves error messages, and one of mine contains the whole map.
- **Fix the question before the run.** Otherwise you will find something interesting, and call it the answer.

---

## What a log cannot say

My agent prints lines like these:

```
turn  4  read_file({"path":"src/click/core.py","start":849,"end":930})
node       explore wrote ['calls', 'prints', 'transcript', 'visited']
```

That is fine as long as things happen one after the other. But my agent can go back for a second look, and several agents can run at the same time. Then two lines that look the same are not the same event, and nothing says which step made them.

A span is a line with more to it: a name, a start, an end, some values, and its parent. With the parent, the lines become a tree. You can ask what is under a step, and add it up.

The code is in one new module, `src/cartographer/tracing.py`, the only file that knows OpenTelemetry. The requests, the tool calls and the steps of the graph each go through it.

## Four kinds of spans

I use OpenTelemetry, which is an open standard. Four kinds of spans are enough:

- **A step** of the graph, and which pass it is.
- **A request to the model:** the model, the number of messages, tokens in and out.
- **A tool call:** the tool, the file, and the size of the result.
- **A decision:** what the graph chose, and what it was based on.

The last one is easy to forget. A log says that the agent went back. It does not say why:

```python
def decision(router: Callable[[Any], str]) -> Callable[[Any], str]:
    @functools.wraps(router)
    def traced(state: Any) -> str:
        with span(f"decide {router.__name__}") as current:
            taken = router(state)
            questions, calls = len(state["questions"]), state["calls"]
            reasons = {
                "open_questions": questions,
                "requests_so_far": calls,
                "pass": state["passes"],
            }
            note(current, {f"cartographer.{key}": value for key, value in reasons.items()})
            note(current, {"cartographer.taken": taken})
            return taken

    return traced
```

Everything that runs inside a `with span(...)` becomes its child. I pass no ids around.

## What must never be in it

My first question about a trace is not what is in it. It is what must never be in it. My prompts contain other people's code.

So there is a list of allowed values, with their types, and all else is dropped:

```python
def clean(attributes: Mapping[str, object]) -> dict[str, Any]:
    """Only known keys, only the expected type, only short lines. Everything else is dropped."""
    return {
        key: value
        for key, value in attributes.items()
        if type(value) is ALLOWED.get(key)
        and not (isinstance(value, str) and (len(value) > LONGEST or not value.isprintable()))
    }
```

It runs twice: when a span is filled, and again when it is written. A path is kept only if my agent may open that file. A search text is not kept at all, because it could be anything.

**Then I found the leak that I would have shipped.** If an error passes through a span, OpenTelemetry saves its message. That is a good default for a web server. In my graph, the question for a person is an exception too. It stops the run, and it carries the whole map. The trace would have had all of it.

```python
@contextlib.contextmanager
def span(name: str, **attributes: object) -> Iterator[Span]:
    """An error leaves its type and nothing else: its message may quote a file or a whole map."""
    with TRACER.start_as_current_span(
        name, record_exception=False, set_status_on_exception=False
    ) as current:
        note(current, attributes)
        try:
            yield current
        except BaseException as error:
            note(current, {"error.type": type(error).__name__})
            current.set_status(Status(StatusCode.ERROR))
            raise
```

Now an error leaves its type, and nothing else.

## Leave the global tracer alone

The other trap is the global tracer. Most examples begin by setting it. My project uses a library for MCP that makes spans as well, through the global tracer. If I set it, those spans go into my file too, with values that I never looked at. So I keep a tracer of my own, and leave the global one alone.

My tests for this first gave me false comfort. I had written a small stand-in for a span, and when I put the leak back on purpose, the tests still passed. The stand-in said that it was not recording, so it was never offered an error message. I would not have seen that without breaking the code.

## The size of a file is not its cost

A model does not remember the last request. My agent sends the whole conversation each time. If a file with 10,000 characters is read, and nine requests follow, it is sent nine times.

So the size of a file is not its cost. This is:

```python
def resent(rows: list[Row]) -> list[tuple[int, int, Row]]:
    """For each tool result: characters times the later requests that had it in them, and how many.

    A result is in every later request of the same exploring step, and in every later request
    that writes the map."""
    parents = {row["id"]: row for row in rows}
    found = []
    for row in rows:
        if SIZE in row["attributes"]:
            later = [
                call
                for call in rows
                if is_model_call(call)
                and call["start"] > row["start"]
                and (call["parent"] == row["parent"] or writes_map(parents.get(call["parent"])))
            ]
            found.append((row["attributes"][SIZE] * len(later), len(later), row))
    return sorted(found, key=lambda item: -item[0])
```

## The answer

One scan, 20 requests, 579,569 tokens in. First the steps:

| Step | Pass | Requests | Tokens in | Share |
|---|---|---|---|---|
| explore | 0 | 15 | 424,765 | 73% |
| write the map | 0 | 1 | 58,986 | 10% |
| second look | 0 | 3 | 25,440 | 4% |
| write the map | 1 | 1 | 70,378 | 12% |

Then the tool results:

| Tool result | Characters | Times sent | Total | Share |
|---|---|---|---|---|
| `outline` of `core.py` | 7,465 | 15 | 111,975 | 7% |
| `read_file`, `pyproject.toml` | 6,970 | 15 | 104,550 | 6% |
| `read_symbol` in `core.py` | 8,361 | 12 | 100,332 | 6% |
| `read_file`, part of `core.py` | 8,159 | 12 | 97,908 | 6% |
| `read_file`, `__init__.py` | 6,193 | 14 | 86,702 | 5% |
| ... | | | | |
| `read_symbol` in `parser.py` | 13,028 | 3 | 39,084 | 2% |

**The tool result:** the outline of `core.py`, sent 15 times. **The step:** exploring, with 73% of the tokens.

Look at the last row. It is the largest result of all, and it is only number ten. It came late, so it was sent three times.

The winner has 7%. So my question had an answer, but not the one that helps most. I found that one afterwards, in the same trace: 102 of the 126 tool results come from `core.py`, in small pieces. Together they are 70% of the tool text that was sent. I did not ask for that before, so take it as a hint. It would be my next question.

**Is the trace right?** I had counted the requests and tokens a second time, at the network call. Both counts are the same.

**Is it clean?** I looked in it for 3,031 lines of code, prompts and the map. None was there.

It does not tell me why the scan of Day 20 was so big. That one was not traced.

[The design](https://github.com/Harshavardhan17/cartographer/blob/main/docs/tracing.md) is in the repository, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-26.md) explain the code.

## What I'd do

1. **Write the question down first.**
2. **Decide what must never be in a trace,** and test that.
3. **Turn off saved error messages,** or read them all before you share a trace.
4. **Record why, and not only what.**
5. **Count the tokens a second time, somewhere else.** A trace can be wrong too.
6. **Break your privacy test on purpose.** See if it notices.

---

*If this was useful, a clap helps other people find it. What I want to hear: what is in your traces that should not be there?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
