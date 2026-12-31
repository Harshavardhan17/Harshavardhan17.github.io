---
title: "Day 07: I gave it a repo it had never seen. It found the front door"
description: "The first full run went against click 8.5.0, a repository the agent had never mapped, on a free model, at no cost."
pubDate: 2026-12-31
heroImage: ./cover-day-07.png
day: "07"
order: 8
---
*The first full run went against click 8.5.0, a repository the agent had never mapped, on a free model, at no cost. It named `Command.main()` as the front door, at `src/click/core.py:1484`, and it was right.*

*Then came the rest of the map, next to the source. Eleven of its thirteen key symbols sat on the exact line it cited. The other two were `echo`, cited two hundred lines early, and `CliRunner`, cited at line 1 when it is defined at 317. The run had never read either definition.*

*The worst part looked the best: a confident paragraph on where a first change should go. The notes it was written from stop mid-sentence at exactly that section. Nothing in the map says so.*

*So what week one ships is not the map. It is a review, each claim checked against the source, in three buckets, one of which you will be tempted to leave empty.*

---

## The Short Version

**Code for this day:** [cartographer at day-07](https://github.com/Harshavardhan17/cartographer/tree/day-07)

- **Explore and synthesise in two separate calls.** Reading badly and formatting badly are different bugs, and one call hides which one you had.
- **Flatten the transcript to plain text before the second call.** No `tool_calls`, no `tool` messages, no tools attached — so nothing can restart the exploration.
- Tell the synthesiser **it did not read this repository**. It is writing from someone else's notes, and a gap may be recorded as low confidence. Permission is not compliance: my first map flagged nothing.
- **Put tool results in the digest and leave the task out.** If the instructions travel with the evidence, "evidence" in the finished map is decoration.
- **Score three buckets: correct, missed, invented.** An empty "invented" bucket means you did not look hard enough.
- **A true claim with nothing behind it is still an invention.** You cannot tell a lucky guess from a read fact by reading the output, which is why evals, automated scoring against answers known to be right, exist.
- **Write the limitations list before you tag the release.** It is the easiest paragraph in a README to soften later.

---

## One call cannot both explore and report

The obvious finish is to ask the exploring loop, at the end, for the structured object.

```python
def explore_and_report(task: str, max_turns: int = 14) -> RepoMap:
    messages = explore(task, max_turns=max_turns)
    messages.append({"role": "user", "content": MAP_INSTRUCTION})
    body = post(messages, tools=TOOL_SCHEMAS, response_format=MAP_RESPONSE_FORMAT)
    reply = str(body["choices"][0]["message"]["content"])
    return parse_map(reply)  # Broken. Do not ship this.
```

Three things go wrong, and only the first one is obvious.

The request still has to carry `tools`, because the history is full of `tool_calls` and a provider may reject a call to a tool the request does not declare. Tools attached means tools available, so an underinformed model can answer your request for JSON by asking to read three more files.

The second is that bad exploration and a broken object look like the same failure, so you can spend an evening on the wrong half.

The third is quieter. Everything the model was *told* sits in the same array as everything it *read*, so a claim in the finished map can come from either and you cannot check which.

## The seam is a string

The fix is a seam between the two halves, and the seam is deliberately not a message array. It is one string built from tool calls and what they returned, by the first function in a new module, `src/cartographer/mapper.py`.

```python
def evidence(messages: list[Message]) -> str:
    lines: list[str] = []
    pending: dict[str, str] = {}
    for message in messages:
        if message["role"] == "assistant":
            for call in message.get("tool_calls") or []:
                name = call["function"]["name"]
                arguments = call["function"].get("arguments") or "{}"
                pending[call["id"]] = f"{name}({arguments})"
        elif message["role"] == "tool":
            lines.append(f"--- {pending.get(message['tool_call_id'], 'tool result')} ---")
            lines.append(str(message["content"]))
    summary = str(messages[-1].get("content") or "") if messages else ""
    if summary:
        lines.append("--- what the explorer concluded ---")
        lines.append(summary)
    return "\n".join(lines)
```

Each tool call is remembered in `pending` by id; each `tool` message is written out under the label of the call with the same id; the explorer's final answer goes last under its own heading. System and user messages match neither branch, so they never reach the digest. That label is what lets the next model say where a claim came from.

`synthesise` then makes one call with no tools attached and a fresh two-message conversation: a system prompt, and the repository name with the digest. It runs the same validate-and-repair loop as the per-file analysis, through a new `parse_map`. Both `parse_map` and the `RepoMap` record it returns are appended to `src/cartographer/records.py`, reusing the symbol and finding schemas. The system prompt tells the model plainly that it did not read this repository, and that where the notes do not establish something it should record a low-confidence finding rather than fill the gap.

That last clause is permission, not enforcement. On click the map made eight findings and marked every one high confidence. All eight checked out; the errors were in the fields that have nowhere to put a doubt. The schema demands an integer `line` for every symbol, so a symbol the run never read still gets a number.

```python
def map_repo(root: pathlib.Path, max_turns: int = 14) -> RepoMap:
    tools.set_sandbox(root)
    return synthesise(root.name, evidence(explore(TASK, max_turns=max_turns)))
```

`map_repo` points the tools at the repository and chains the three steps; `render` turns the record into Markdown, flagging every low-confidence claim, and `main` writes it to `maps/`. The cost is real: the digest is long, and you pay for it once more. On click the synthesis request alone was 82,355 prompt tokens, out of 686,761 for the whole 15-call run. That makes rewriting the tools the obvious next move.

| | One call, explore and format | Two calls, transcript replayed as messages | Two calls, transcript flattened to text |
|---|---|---|---|
| **Fails by** | answering a schema request with more tool calls | re-declaring tools, so a second round of calls can start | spending the read tokens once more |
| **A failure tells you** | that the run did not work | which half broke | which half broke, and what each claim rests on |
| **Right when** | you want a throwaway answer, not an artefact | the synthesis step genuinely needs to read more | you are producing something a person will act on |

The split paid for itself on the second repository. I ran httpx with six turns, not fourteen, to save free requests. Exploration finished; synthesis hit the 2,048-token output cap and returned a truncated JSON object. The repair prompt got back the same 6,993 characters, cut at the same place, because at temperature 0 asking again is not a fix. No map, but no doubt about which half broke.

## Test the seam, not the map

The map cannot be unit tested — it comes from a model. The seam can, and one assertion carries the whole design.

```python
def test_evidence_pairs_each_result_with_the_call_that_produced_it() -> None:
    messages = [
        {"role": "user", "content": "map this"},
        {
            "role": "assistant",
            "content": "",
            "tool_calls": [
                {
                    "id": "call_1",
                    "type": "function",
                    "function": {"name": "read_file", "arguments": '{"path": "setup.py"}'},
                }
            ],
        },
        {"role": "tool", "tool_call_id": "call_1", "content": "    1  import setuptools"},
        {"role": "assistant", "content": "setup.py is the packaging entry point"},
    ]

    digest = mapper.evidence(messages)

    assert '--- read_file({"path": "setup.py"}) ---' in digest
    assert "    1  import setuptools" in digest
    assert "map this" not in digest
```

It lives in `tests/test_mapper.py`, beside three tests of `render`, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-07.md) explain every line. The last line is the design as an assertion. Delete it and someone can "improve" `evidence` by including the task, and no claim in the map can be traced.

## Three buckets, and the one you will leave empty

Open the map next to the real repository and go line by line. Two rules make it work.

Every entry under **correct** needs a file and a line you opened yourself. A claim you did not check goes under invented until you have looked.

And a claim counts as **invented** even when it is true, if nothing the agent read supports it. The explorer's notes on click said shell completion covers PowerShell. It does, and not one line the run read says so. "Invented" is hallucination widened to include that lucky guess. A model filling gaps from pretraining, the text it learned from long before this run, has less to draw on when the repository is obscure, which is the case the tool exists for.

The click bucket included the two line numbers and the first-change advice: put logging in `Command.invoke()`. The explorer's answer had been cut off by the output cap just as it reached that question, so the synthesiser filled the gap. **Missed** was `types.py`, the parser, and how to run the tests. The review goes in `docs/reviews/`, one file per map.

Then the README's new limitations list: eight entries, among them one-shot runs, wrong line numbers for unread symbols, answers silently cut at the output cap, and a repository whose contents go straight into a prompt as untrusted input. Tag `v0.1` and leave that list as honest as it is.

## What I'd do

1. **Split exploration from synthesis on day one.** It costs one function and it tells you which half failed.
2. **Make the seam a string, not messages.** No tools attached, nothing that can restart the loop.
3. **Tell the synthesiser it was not there.** Second-hand notes, gaps allowed, low confidence permitted.
4. **Assert what the digest excludes**, not just what it includes.
5. **Review one map against the source before building anything else.** It tells you what to fix.
6. **Count lucky guesses as failures.** They are the ones most likely to hurt on a repository nobody has written about.

---

*If this was useful, a clap helps other people find it. The one I actually want to hear: what is the most confidently wrong thing a model has told you about a codebase, and what tipped you off that it was recall rather than reading?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
