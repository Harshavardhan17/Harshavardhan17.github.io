---
title: "Day 17: The conditional edge that replaces your if"
description: "My agent wrote a map of a Python library and listed 35 important symbols, each with a file and a line."
pubDate: 2026-12-31
heroImage: ./cover-day-17.png
day: "17"
order: 18
---
*My agent wrote a map of a Python library and listed 35 important symbols, each with a file and a line. Seven of them were in files it had never opened.*

*I sent it back to look. Two of the seven line numbers were wrong.*

*The interesting part is who decided to send it back. Not the model. It had marked everything it wrote as high confidence.*

---

## The Short Version

**Code for this day:** [cartographer at day-17](https://github.com/Harshavardhan17/cartographer/tree/day-17)

- **Do not branch on the model's confidence until you have checked it varies.** Mine marked 104 findings, and none of them low.
- **Branch on something the code can check.** Mine compares the files the map names with the files that were read.
- **A conditional edge takes the `if` out of the step** and makes it a function you can call with a dictionary.
- **Return a label, not a destination.** "done" is a reason. `END` is a place.
- **Never give one node a static edge and another way out.** Both will run.
- **Test the boring path too.** A real scan took it on its own.

---

## The `if` at the bottom of the step

The obvious place for "go back and look" is the end of the step that writes the map:

```python
def synthesise_map(state: Scan) -> dict[str, Any]:  # The obvious version.
    name = pathlib.Path(state["root"]).name
    produced = mapper.synthesise(name, state["digest"])
    questions = open_questions(produced, state["visited"])
    if questions:
        task = mapper.FOLLOW_UP.format(questions="\n".join(questions))
        extra = agent.explore(task, max_turns=state["max_turns"])
        ...
```

It works. But the step now writes a map, judges it, and runs a second exploration. From outside you see one step finish. And to test "does it go back when it should", you have to script a model.

## Take the decision out

LangGraph lets you attach a small function to the arrow that leaves a step. It is called a **router**. It reads the state and returns a label:

```python
def route_after_synthesis(state: Scan) -> str:
    return "expand" if state["questions"] else "done"
```

```python
BUILDER.add_conditional_edges(
    "synthesise",
    route_after_synthesis,
    {"expand": "expand", "done": END},
)
BUILDER.add_edge("expand", END)
```

When `synthesise` finishes, the graph calls the router, and the dictionary turns the label into a destination. The step that writes the map goes back to having one job.

The test for the decision needs no model and no graph. It builds a dictionary, calls the function and checks the label.

Labels are optional. A router can return the name of the next step directly. But "done" says why the run stopped, and `END` only says where. When a second reason to stop appears, two labels can share one destination.

## What should it branch on?

My plan was the model's confidence. Each finding in the map is marked high or low, so go back when something is low. Then I counted. In four real maps there were 104 findings, and all of them were high. That branch would never have run.

So the decision now rests on something no model has a say in:

```python
def open_questions(repo_map: RepoMap, visited: list[str]) -> list[str]:
    read = {pathlib.PurePosixPath(path) for path in visited}
    return [
        f"{found.file}:{found.line} {found.name} - {found.role}"
        for found in repo_map.key_symbols
        if pathlib.PurePosixPath(found.file) not in read
    ]
```

It lists the symbols the map names in files the scan never read. The list goes into the state, and the router only looks at whether it is empty. After the run you can still see what it decided on.

It is a narrow check. A file counts as read even if only part of it was. And a wrong claim about a file that was read goes unnoticed.

## Both paths, on real code

I planned two full scans, one for each of two libraries, and ran each once.

| Run | What happened | Path |
|---|---|---|
| httpx, full scan | read 25 files, named 24 symbols, all in files it had read | done |
| click, full scan | **failed**: the map was longer than the reply limit | never got there |
| click, from Day 16's saved map | 7 of 35 symbols in 4 unread files | expand |

So no fresh scan has gone back yet. For the third row I put Day 16's real map into the graph, just after the step that writes it, and let the router and the follow-up run for real.

The follow-up took five requests and read all four files. I checked what it reported against click's source:

- The map said `click.echo` is at line 70 of `utils.py`. The function is at line 252. (Line 70 is where another file, `__init__.py`, imports it.)
- The map said `click.get_current_context` is at line 42 of `globals.py`. It is at line 20. (Line 42 is where `__init__.py` imports it.)
- The map said `click.prompt` is at line 138 of `termui.py`. That is where the first of its three declarations starts, so I count it as right.
- The other four, all exceptions, had the right lines.

The second look was not perfect either. It gave line 31 for `get_current_context`.

And none of this reaches the map. The follow-up's answer goes into the transcript, and the graph ends. Sending it back to write the map again needs a loop, which is a later day. The numbers are in [`docs/routing.md`](https://github.com/Harshavardhan17/cartographer/blob/main/docs/routing.md), and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-17.md) explain every line.

## The router should not ask the model

You can call a model inside a router: "should we keep going?" It works, but the answer is not saved anywhere, so afterwards you cannot see why the run went that way. If a choice needs judgement, let a step make it and write it to the state. Then the router only compares.

## Command, and the node with two exits

There is a second way to route. A step can return a `Command`, which carries a state update and a destination together:

```python
def chooser(state: S) -> Command[Literal["left"]]:
    return Command(update={"seen": ["chooser"]}, goto="left")
```

The trap is mixing. I gave this step a normal edge to `right` as well, and both `left` and `right` ran, with no error. A conditional edge next to a normal edge does the same. When you add a new way out of a step, delete the old one.

I had also read that the `Literal` annotation is needed for routing. On `langgraph` 1.3.6 the run goes to the right place without it. Only the drawing of the graph comes out wrong.

| | `if` inside the step | Conditional edge | `Command` |
|---|---|---|---|
| **The decision is** | hidden in the step | a function of the state | returned by the step |
| **Test it by** | scripting a model | calling it with a dictionary | calling the step |
| **Use it when** | the branch is cheap | the state already holds the answer | one step must update and choose |

## What I'd do

1. **Count before you branch.** If a field never changes, do not build a decision on it.
2. **Prefer a check the code can make** to an opinion the model gives.
3. **Write the inputs of the decision into the state**, so you can read them afterwards.
4. **Keep the router pure**: no model call, no write.
5. **Test both paths**, and what the second step was asked to do.
6. **Look for old edges** whenever you add a new way out of a step.

---

*If this was useful, a clap helps other people find it. What I want to hear: what is the routing decision you left inside a node for too long, and what finally forced it out?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
