---
title: "Day 18: The loop needs a limit the model does not control"
description: "I changed one arrow in my agent."
pubDate: 2026-12-31
heroImage: ./cover-day-18.png
day: "18"
order: 19
---
*I changed one arrow in my agent. After it goes back to read a file it had missed, it no longer stops. It writes its map of the code again.*

*Then I built the worst case on purpose. I scripted a model whose second look always opens the wrong file. The same question came back, so the agent went back again, and again. Nothing was broken and nothing would ever have finished.*

*A loop like that needs a limit, and the limit must not depend on anything the model says.*

---

## The Short Version

**Code for this day:** [cartographer at day-18](https://github.com/Harshavardhan17/cartographer/tree/day-18)

- **Going back is one changed edge.** The limits are the real work.
- **"Stop when nothing is open" is a goal, not a limit.** The model writes the map, so it can keep something open forever.
- **Count two things yourself:** how many times it went back, and how many requests it made.
- **LangGraph has its own limit**, but when it fires you get an error and no map.
- **I checked whether going back helped.** Most wrong line numbers were corrected. The names had been right already.
- **Look at the data before you fix something.** My first idea for long maps would have limited the wrong list.

---

## One arrow, pointing back

On Day 17 the agent learned to notice when its map names a symbol in a file it never opened. It went back, read the file, and stopped. What it learned never reached the map.

```python
BUILDER.add_edge("expand", "digest")
```

`expand` is the second look. It used to lead to the end. Now it leads back to `digest`, which collects everything read so far, and then the map is written again. After that, the same check runs again.

## A loop with nothing to stop it

The check was: is there still a symbol in a file nobody has read? That sounds like something that must become false. It does not have to. Each new map can name a new file. A file that does not exist can never be read.

So I made it happen in a test. The scripted model always opens the wrong file, and I set my own limits far out of reach. Only LangGraph's built-in limit stopped it. I had set that to 60 steps, and `invoke` ended with an error and no map.

If you do not set it, that limit is 10,007 steps in version 1.3.6. A trip round my loop is three steps, so that would be more than 3,300 trips. That is arithmetic. I did not run it.

## Two limits the model cannot move

```python
def route_after_synthesis(state: Scan) -> str:
    if not state["questions"]:
        return "done"
    if state["passes"] >= state["max_passes"]:
        return "exhausted"
    if state["calls"] >= state["max_calls"]:
        return "exhausted"
    return "expand"
```

`passes` counts how often it went back. `calls` counts model requests. The graph adds to both, and the model has no say in either.

You want both. The first stops a loop that never settles. The second stops a scan that is spending too much before it has gone round twice. It is checked before each new trip, so a scan can go over by one trip.

The order matters too. "Nothing is open" comes first, so a scan that settles its last question on its last trip ends as `done`, not `exhausted`. Both labels lead to the end, and the label tells you why.

## Counting requests without lying

The project has a meter that counts every request in the process. The router could read it, but then a second scan would start with the first one's bill. So each step that calls the model reports only what it spent, and the state adds it up:

```python
def metered(node: Callable[[Scan], dict[str, Any]]) -> Any:
    def counted(state: Scan) -> dict[str, Any]:
        before = METER.calls
        update = node(state)
        return {**update, "calls": METER.calls - before}

    return counted
```

## First, a map that did not fit

On Day 17 a scan of click failed because its map was longer than the reply limit, three times in a row. A loop writes the map more often, so I had to fix that first.

My first idea was to limit how many symbols a map may list. Then I looked at the saved reply. It had 24 symbols, taking about 4,000 characters. It also had 124 findings, taking more than 22,000, and it was still going when it was cut off.

So the limit is on findings: at most 20. I sent the same notes again, once. The map finished in one request, with 27 symbols and 20 findings.

## Did going back help?

I planned three real runs on click, on a free model, and repeated none. I compared every name and line with click's source code.

**From the map saved on Day 16.** Day 17 had found two wrong lines in it. In the whole map there were four. After going back and writing the map again:

| | Before | After |
|---|---|---|
| `click.echo` | line 70 | line 252, correct |
| `click.get_current_context` | line 42 | line 20, correct |
| Symbols with a wrong line | 4 of 35 | 1 of 30 |
| Names written with a leading `click.` | 7 of 35 | 30 of 30 |

The lines were fixed, except one. The model now wrote every name with `click.` in front. That is how a user of the library writes them, so I do not count it as wrong. One of the 30, `click.Exit`, is not offered to users under that name.

**A fresh scan.** Its first map named 12 symbols in three files it had not read. It went back once, read them, and stopped as `done`. But all 34 names and lines in that first map were already right. The second map had 37 symbols, and all of those names and lines were right too.

So the loop did what I built it for: every file the map names has now been read. That is not the same as a better map.

Going back took 4 of the 20 requests. Each map request carries everything read so far, so the second was larger: 45,545 tokens against 39,277. If every trip read as much as the first exploration, the map requests would grow like 1, 2, 3, which adds up to N(N+1)/2. That is arithmetic. Here the second look was short.

No real run has reached a limit yet. Only the test has.

| | "Nothing is open" | A count you keep | LangGraph's limit |
|---|---|---|---|
| **Who decides** | the model, through the map | you | the framework |
| **When it fires** | you are done | you keep the last map | `invoke` raises, with no map |
| **Use it as** | the goal | the limit | the alarm for a broken limit |

The runs, the checks and the limits are in [`docs/cycles.md`](https://github.com/Harshavardhan17/cartographer/blob/main/docs/cycles.md). [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-18.md) explain every line.

## What I'd do

1. **Add the limit in the same change as the loop.**
2. **Ask who controls each stop condition.** If the model does, it is a goal.
3. **Limit trips and requests.** They catch different problems.
4. **Build the endless case in a test**, with a scripted model, before you meet it for real.
5. **Record why it stopped**, not only that it did.
6. **Check the second answer against the source.** Later is not always better.

---

*If this was useful, a clap helps other people find it. What I want to hear: which of your loops stops only because the model says so?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
