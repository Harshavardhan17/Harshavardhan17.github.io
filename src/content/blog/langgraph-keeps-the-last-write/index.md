---
title: "Day 16: By default, LangGraph keeps only the last write"
description: "I made my agent forget four files on purpose."
pubDate: 2026-12-31
heroImage: ./cover-day-16.png
day: "16"
order: 17
---
*I made my agent forget four files on purpose. Two steps explored the same repository, one after the other, and each wrote the list of files it had read to the same place in the shared state.*

*Between them they read nine files. At the end, the state listed five.*

*No error, no warning. The list even had the right look: it held five files after the first step, and five after the second. They were just not the same five.*

---

## The Short Version

**Code for this day:** [cartographer at day-16](https://github.com/Harshavardhan17/cartographer/tree/day-16)

- **With no rule, a later step replaces what an earlier step wrote.** Silently.
- **A reducer is the rule.** It is a function that merges the new value into the old one.
- **It belongs to the key, not to the step.** The same list can go to two keys and be merged two ways.
- **Some keys should overwrite.** Anything worked out again from the current state must not pile up.
- **Counting is not checking.** My broken list had the same length before and after.
- **Reducers are plain functions**, so you can test them with no graph and no model.

---

## One key, two writers

In LangGraph, steps share one **state**, a dictionary. Each step returns only the keys it wrote, and the graph merges them in. This is the smallest test of what "merges" means:

```python
class S(TypedDict):
    plain: list[str]
    added: Annotated[list[str], operator.add]
```

The first step writes `["a"]` to both keys and the second writes `["b"]`. At the end `plain` is `["b"]` and `added` is `["a", "b"]`.

`Annotated` attaches a function to the key. LangGraph calls it with the old value and the new one. That function is a **reducer**. With no reducer, the new value replaces the old.

I then did the same with two real explorations of click 8.5.0, on a free model. Each step wrote the files it had read to a plain key and to a merged one:

| | After step one | Step two wrote | At the end |
|---|---|---|---|
| No reducer | 5 files | 5 files | **5 files** |
| With `union` | 5 files | 5 files | **9 files** |

One file was read by both. The plain key had lost the other four from step one, including the project's README.

I caused this. My real graph has no key that two steps write yet. But on Day 17 it gets a step that goes back and reads more, and this is what would have happened.

There is one case where LangGraph does stop you. If two steps run **at the same time** and write a key with no reducer, it raises `InvalidUpdateError`. One after the other, it says nothing.

## A rule with a name

Today's work is one new module, `src/cartographer/state.py`. It holds the state, a rule for each key, and no prompt or HTTP call. These are the two rules I had to write:

```python
def union(left: list[str], right: list[str]) -> list[str]:
    merged = list(left)
    for item in right:
        if item not in merged:
            merged.append(item)
    return merged

def by_location(left: list[Symbol], right: list[Symbol]) -> list[Symbol]:
    merged = {(found.file, found.name): found for found in left}
    for found in right:
        merged[(found.file, found.name)] = found
    return list(merged.values())
```

`union` copies the old list first. A reducer that changes the old value in place is changing something the graph still holds.

`by_location` holds a decision. Two records about the same symbol are one fact, the later description wins, and the record keeps its place. As an `if` inside a step, that decision would be hidden. Here it has a name and a test.

Then the state says which rule each key gets:

```python
class Scan(TypedDict):
    root: str
    max_turns: int
    transcript: Annotated[list[Message], operator.add]
    visited: Annotated[list[str], union]
    symbols: Annotated[list[Symbol], by_location]
    asked: Annotated[list[str], operator.add]
    digest: str
    questions: list[str]
    repo_map: RepoMap | None
```

## The same value, two keys, two answers

The synthesis node ends like this:

```python
def synthesise_map(state: Scan) -> dict[str, Any]:
    produced = mapper.synthesise(pathlib.Path(state["root"]).name, state["digest"])
    questions = open_questions(produced)
    return {
        "repo_map": produced,
        "symbols": produced.key_symbols,
        "questions": questions,
        "asked": questions,
    }
```

The same list goes to two keys. `questions` has no reducer, so it holds what is open now. `asked` appends, so it holds every question ever raised, repeats included.

Removing the repeats would look tidier. But a question that comes back means the second look did not help, and that is worth knowing. For `visited` it is the other way round: a file read twice is still one file.

## Where a reducer is actively wrong

`digest`, `questions` and `repo_map` have no reducer, on purpose. Each is worked out again from the current state. Adding an old digest to a new one does not make it richer. A map that only grows can never drop a claim that turned out to be wrong.

So ask one question about each key. Is it a **record** of what happened, or a **conclusion** about now? Records merge. Conclusions overwrite.

## What the real scan showed

I ran the whole scan once with the new state. It read six files and recorded 35 symbols. It recorded **no open questions at all**.

That list comes from findings the model marks as low confidence. It marked all 49 as high. I checked the four maps from Days 15 and 16: 104 findings, every one of them high.

So the state can now hold doubt, and the model has not expressed any. A merge rule cannot fix that. The numbers are in [`docs/state.md`](https://github.com/Harshavardhan17/cartographer/blob/main/docs/state.md), and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-16.md) explain every line.

| | No reducer | `operator.add` | A reducer you wrote |
|---|---|---|---|
| **Says** | the last write is right | keep everything, in order | what "the same thing twice" means |
| **Goes wrong by** | dropping earlier writes | keeping noise | being wrong in one place you can test |
| **Use it for** | conclusions | history | records with an identity |

## What I'd do

1. **Say the rule for every key out loud**, including the ones with none.
2. **Run the two-step test** on the version you have installed.
3. **Copy before you merge.** Never change the old value in place.
4. **Test each reducer alone**, then test two steps writing to your real state. The second test catches a deleted rule.
5. **Before you remove repeats, ask what a repeat means.**
6. **Check what is in the list**, not only how long it is.

---

*If this was useful, a clap helps other people find it. What I want to hear: what is the state key you deduplicated for tidiness and then had to un-deduplicate because the duplicates were the interesting part?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
