---
title: "Day 20: Interrupt, inspect, resume: keeping a human in the loop"
description: "My agent finished reading a library and wrote its map."
pubDate: 2027-01-01
heroImage: ./cover-day-20.png
day: "20"
order: 21
---
*My agent finished reading a library and wrote its map. Then it stopped. It did not save the map. It asked me whether it should, and the program ended.*

*The question is in a file. I can answer it in a minute or next week, from another terminal.*

*I was shown the map, and a list of what was wrong with it. I said yes. Only then was it written.*

---

## The Short Version

**Code for this day:** [cartographer at day-20](https://github.com/Harshavardhan17/cartographer/tree/day-20)

- **An approval is a question with an answer**, not a place where the program stops.
- **Make the write a step in the graph.** You can only put a person in front of a step.
- **`interrupt()` sends the question out and gives you the answer back**, even in a new process.
- **Show the person what they are approving**: the whole map, not "approve?".
- **A rejection needs a reason**, and the reason must reach the step that can fix the problem.
- **While nobody answers, the data waits on your disk.** Mine is 19 MB of source code and model output.

---

## First, move the write inside the graph

You cannot gate a step that is not a step. Until today the map was written after the graph had ended. There was no point in the run where anyone could stop it. So writing becomes a step of its own:

```python
def publish_map(state: Scan) -> dict[str, Any]:
    mapper.save(pathlib.Path(state["root"]), finished(state))
    return {}
```

In front of it goes a step that asks.

## A stop is not a question

LangGraph has an option that looks right: compile the graph with `interrupt_before=["publish"]`. The run stops there. But it carries no question and no map, and the documentation recommends it for debugging, not for approvals.

What I want is `interrupt()`, a function you call inside a step.

## The step that asks

```python
def approve_map(state: Scan) -> Command[Literal["publish", "expand", "__end__"]]:
    if not state["gated"]:
        return Command(goto="__end__")
    answer = interrupt(
        {
            "question": "Write this map to maps/?",
            "map": asdict(finished(state)),
            "unread": state["questions"],
        }
    )
    if answer["approved"] is True:
        return Command(goto="publish")
    return Command(
        update={
            "notes": [answer["note"]],
            "questions": [],
            "max_passes": state["passes"] + 1,
        },
        goto="expand",
    )
```

`interrupt()` takes the question and stops the run. The question goes into the checkpoint file from Day 19, and the program can end. When an answer comes in, from any process that opens that file, LangGraph runs this step again from its first line. This time `interrupt()` returns the answer.

Because the step runs again, nothing before that call should have an effect. Mine has only a check: `gated` is false when nobody can be asked, for example in a test.

And `is True` is on purpose. Anything that is not a clear yes is a no.

## A rejection has to reach the right step

A rejection comes with a sentence about what is wrong. It is easy to send that sentence back only as a new thing to read about. That is not enough. If the note says "these names are wrong", reading more code does not help. The step that writes the map has to see it.

So the note goes to both: the second look gets it as its task, and the next map is written with it beside the evidence.

It buys one more look and one new map, at most 18 requests. Then the same question comes again. Nothing is written in between.

## A real map is waiting

I ran one scan of click on a free model. It made 20 requests, went back once for three files it had missed, and stopped:

```
stopped    done, 0 still open
waiting    for your answer. Nothing has been written to maps/.
```

It prints three commands: `--show` to read the map, `--approve`, and `--reject` with a reason.

The answers do not cost the same:

| My answer | Requests to the model | What is written |
|---|---|---|
| yes | none | exactly the map I was shown |
| no, with a reason | at most 18 | nothing, and I am asked again |
| no answer | none | nothing |

No answer has a cost of its own: the source code and the model's text stay in a private file on my disk until I decide or delete it.

And a yes never writes over an older map. If `click.md` is already there, the new one is `click-2.md`.

Before answering, the map was checked against click's source. This is what the person deciding should know:

- The 15 symbols are all in the right files, and 14 line numbers are right.
- All 15 names have a `click.` in front, as a user of the library writes them. That is fine for 14. The other one, `click.CliRunner`, does not exist: it is `click.testing.CliRunner`.
- The file with all of click's parameter types, 1,422 lines, is missing from the list of important files.
- One step in the data flow names the wrong caller.
- No claim was found to be false. Every one is marked high confidence.

That is what a real approval looks like. It is not clearly good or clearly bad.

## What I answered

I said yes. It took no request to the model. The file is exactly the map I was shown, and the saved scan was deleted.

I gave no reason, and nothing asked me for one. My gate wants a reason for a no and accepts a yes in one word. So the wrong name, the wrong caller and the missing file went into the map with my approval on them.

If I built it again, a yes would also have to say what it accepts.

A yes from me does not make the map correct. It means a person looked before it was saved.

| | `input()` in the script | `interrupt_before` | `interrupt()` in a step |
|---|---|---|---|
| **The person sees** | what you print | nothing | the question you send |
| **The answer comes** | in that terminal | by changing the state yourself | from any process |
| **While nobody answers** | the program must keep running | a file waits | a file waits |

In my tests the answers are scripted. They check, for example, that nothing is written before a yes and nothing after a no. The rest is in [`docs/approval.md`](https://github.com/Harshavardhan17/cartographer/blob/main/docs/approval.md), and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-20.md) explain every line.

## What I'd do

1. **Find the write you would regret**, and make it a step.
2. **Send the whole thing to be approved**, with what you know is wrong with it.
3. **Treat anything but a clear yes as a no.**
4. **Make a rejection carry a reason**, and check that the reason reaches the step that can act on it.
5. **Never write over something that is already there.**
6. **Decide how long an unanswered question may stay on disk.**

---

*If this was useful, a clap helps other people find it. What I want to hear: which write in your agent should wait for a person?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
