---
title: "Day 15: Chains break. Why LangGraph exists"
description: "I broke my own program on purpose."
pubDate: 2026-12-31
heroImage: ./cover-day-15.png
day: "15"
order: 16
---
*I broke my own program on purpose. It explored a repository in nine model requests. Then, just before the request that turns all that reading into a map, I made it fail. Getting a map took ten more requests: nine to read everything again, and one to write it.*

*Then I broke the same three steps wired as a LangGraph graph, with its state being saved. It failed in exactly the same place. Getting the map took one request.*

*A graph breaks too. With saved state, it carries on from the step that broke.*

---

## The Short Version

**Code for this day:** [cartographer at day-15](https://github.com/Harshavardhan17/cartographer/tree/day-15)

- **Nested function calls leave nowhere to stand.** In `c(b(a(x)))`, the values in between have no names, so nothing can retry or resume from them.
- **The graph is not what saves you. The saved state is.** Without a saver, my graph lost everything too.
- **The graph I shipped today has no saver.** It does the same work as before, and reports each step.
- **Prove it is the same scan first.** Compare the requests sent, not only the answer that comes back.
- **A straight-line graph is more machinery for the same result.** It pays off when you resume, branch or loop.
- **Check tutorials against your installed version.** Several names have moved.

---

## Three function calls, and nowhere to stand

Here is the whole scan before today:

```python
def map_repo(root: pathlib.Path, max_turns: int = 14) -> RepoMap:
    tools.set_sandbox(root)
    return synthesise(root.name, evidence(explore(TASK, max_turns=max_turns)))
```

That is good code. But where would you put a retry of only the last step? What would you start from if it failed there?

The transcript and the digest exist only while they are being passed along. Nothing outside the expression can name them.

You can fix that by hand: keep each value, and write something that knows which step comes next. That is a state object and a scheduler. LangGraph gives you both. You declare **nodes**, ordinary functions that read and update one shared **state**, and **edges** that say which node runs next.

## The rewiring, which changes no behaviour

It lives in one new file, `src/cartographer/graph.py`. It holds no prompt and no HTTP call, only wiring around functions that already existed. The state comes first. It names every value that must outlive a step:

```python
class Scan(TypedDict):
    root: str
    max_turns: int
    transcript: list[Message]
    digest: str
    repo_map: RepoMap | None
```

Then three nodes, one for each call:

```python
def explore_repo(state: Scan) -> dict[str, Any]:
    tools.set_sandbox(pathlib.Path(state["root"]))
    return {"transcript": agent.explore(mapper.TASK, max_turns=state["max_turns"])}

def digest_transcript(state: Scan) -> dict[str, Any]:
    return {"digest": mapper.evidence(state["transcript"])}

def synthesise_map(state: Scan) -> dict[str, Any]:
    return {"repo_map": mapper.synthesise(pathlib.Path(state["root"]).name, state["digest"])}
```

Each node reads what it needs and returns only the keys it wrote. The graph merges them in. `digest_transcript` does not care whether its transcript came from a fresh run, a saved one or a test.

```python
BUILDER = StateGraph(Scan)
BUILDER.add_node("explore", explore_repo)
BUILDER.add_node("digest", digest_transcript)
BUILDER.add_node("synthesise", synthesise_map)
BUILDER.add_edge(START, "explore")
BUILDER.add_edge("explore", "digest")
BUILDER.add_edge("digest", "synthesise")
BUILDER.add_edge("synthesise", END)

SCAN = BUILDER.compile()
```

`START` and `END` mark the ends. `compile()` checks the wiring, so an edge to a node that does not exist fails when the module loads.

## Is it really the same scan?

The obvious test scripts the model's answers and compares the two maps. That proves very little: a scripted model returns the same map whatever you ask it.

So the test compares what was **sent**. With the one random part of the prompt held fixed, both versions send the same three requests, byte for byte:

```python
    assert len(sent_by_graph) == 3
    assert sent_by_graph == sent_by_function
    assert by_graph == by_function == SAMPLE
```

The old function stays, and my MCP server still calls it.

## Breaking both, on purpose

The failure was an exception I raised just before the map request. Nothing real went wrong. The repository was click 8.5.0, with a free model and at most eight exploring turns.

| To get a map after the failure | Requests | Tokens in | Model time |
|---|---|---|---|
| Function: run it again | 10 | 176,781 | 57 s |
| Graph with a saver: resume | 1 | 30,871 | 25 s |

Resuming is one extra argument and one odd-looking call:

```python
    saved_scan = graph.BUILDER.compile(checkpointer=InMemorySaver())
    config: Any = {"configurable": {"thread_id": "one-scan"}}
```

A **checkpointer**, or saver, stores the state after each step, under a thread id. After the failure, `saved_scan.invoke(None, config)` means "no new input, carry on". The saver knew that `synthesise` was next.

Three limits:

- **No saver, no rescue.** The graph in the project is compiled without one. A test shows that it then starts again from the first node, just like the function.
- **This saver is only memory.** It survives a failed step in a running program. If the program is killed, it is gone. A saver that writes to disk is a later day.
- **One run each.** The number of requests is the point. The token counts would move on another run.

What the project gets today is smaller: `stream_mode="updates"` reports each step as it finishes, with no logging inside any node. The cost is about 80 lines and 23 more installed packages. The versions, the numbers and the sharp edges are in [`docs/graph.md`](https://github.com/Harshavardhan17/cartographer/blob/main/docs/graph.md), and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-15.md) explain every line.

| | Nested calls | A graph, no saver | A graph with a saver |
|---|---|---|---|
| **A failure at step 3 costs** | everything | everything | step 3 |
| **You can watch each step** | only if you add logging | yes | yes |
| **Right when** | the steps are cheap and in a line | you need branches or loops | losing the work would hurt |

## What older tutorials get wrong

I checked these against `langgraph` 1.3.6, in December 2026.

- The docs moved to `docs.langchain.com`. The old `langchain-ai.github.io/langgraph` pages redirect there.
- `Graph` and `CompiledGraph` cannot be imported from `langgraph.graph` any more. Use `StateGraph`.
- `AgentState` cannot be imported from `langgraph.prebuilt`. The migration guide points to `langchain.agents`.
- `create_react_agent` still imports, but the guide deprecates it in favour of `create_agent` from `langchain.agents`.
- `add_conditional_edges(..., then=...)` is now a `TypeError`.

## What I'd do

1. **List the values that must survive a step.** That list is your state.
2. **Make each node return only what it wrote.**
3. **Keep the old path, and compare the requests**, before you add a branch.
4. **Break it on purpose.** Then count what it costs to finish.
5. **If you want to resume, add a saver.** A graph alone does not do it.
6. **If the steps are cheap and in a line, keep the function calls.**

---

*If this was useful, a clap helps other people find it. What I want to hear: what is the pipeline you rewrote as a graph and then wished you had left as three function calls?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
