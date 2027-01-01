---
title: "Day 28: Seven ways my agent failed without an error"
description: "On Day 24, one of my scans wrote a very good map."
pubDate: 2027-01-01
heroImage: ./cover-day-28.png
day: "28"
order: 29
---
*On Day 24, one of my scans wrote a very good map. 41 symbols, every name and every line right. I was happy with it.*

*Today I looked at how it got there. In one reply, my agent had asked for a file with 1,014 lines, from line 1,100 on. It was told that this is past the end. It asked 120 more times, up to line 13,100. That reply, and the one before it, were also cut off in the middle.*

*The scan ended with no error. I had seen the number of refused calls and had not asked. So I went through all my saved runs, and looked for what went wrong without telling me.*

---

## The Short Version

**Code for this day:** [cartographer at day-28](https://github.com/Harshavardhan17/cartographer/tree/day-28)

- **Seven failures, all from my own saved runs.** Each has a day. None raised an error.
- **An agent can fail and still give a good result.** Then you never look.
- **Read `finish_reason`.** It is the only thing that tells a short answer from a cut one.
- **Choose a limit from your data, not from your feeling.** Then run the guard over the healthy runs too.
- **A guard must stop or say something.** It must not make a failure look like a success.
- **Two of the seven still have no guard.** I say which.

---

## Seven failures

| # | Day | What happened | Why nothing said so | Guard today |
|---|---|---|---|---|
| 1 | 24 | Two replies in one scan were cut off in the middle | The field that says so was never read | **new:** the model is told |
| 2 | 24 | One reply asked for 121 places past the end of files, one after the other | Each refusal was a normal answer | **new:** after 8, the rest is not run |
| 3 | 21 | The old script put four symbols with line 0 in its map, from files it never opened | The map had the right form | yes, since Day 18: the scan goes back and reads them |
| 4 | 22 | Three notes for the next scan said `lines None-None` | It is a valid sentence | fixed, with a test |
| 5 | 23 | Two new search tools were offered in every request and never used | Not using a tool is allowed | **none** |
| 6 | 16 | It marked 104 of 104 findings with high confidence | "high" is an allowed value | **none:** nothing depends on that field |
| 7 | 27 | The meter printed `$0.0000`, and would have for any model | Zero is a number | fixed: the cost is read from the answer |

What they share is that each step was allowed. A refused call is a normal answer. Not using a tool is fine. "High" is a valid value. The program did what I had told it, and I had not told it to complain.

There was an eighth, and it was loud. On three days a map was longer than the reply limit and was cut off. I got an error: *not JSON*. So my code asked the model to repair its JSON. It wrote the same long map again. It was cut off again. Three times, on each of the three days. The error was real, and it was about the wrong thing.

## A reply that was cut in half

The provider says why the model stopped. The field is called `finish_reason`. If it is `length`, the reply was cut. I had never read it.

What to do depends on what was cut:

- **A map** is worth nothing if a part is missing. It is refused at once, with the true reason. No repair, because the same request would be cut again.
- **A reply with tool calls** can still be used. The calls that arrived are run, and the model is told to ask for less.
- **The summary of an exploration** is kept, with a mark at the end that says it was cut.

```python
def whole(body: Mapping[str, Any]) -> Mapping[str, Any]:
    """For a reply that is worth nothing if a part is missing."""
    if was_cut(body):
        length = len(str(body["choices"][0]["message"].get("content") or ""))
        raise CutOffError(
            f"the reply was cut off at the reply limit, after {length} characters. The same request "
            f"would be cut off again, so it is not repeated. Raise CARTOGRAPHER_MAX_TOKENS"
        )
    return body
```

If I had been strict everywhere, I would have stopped the scan with the perfect map. Two of its replies were cut.

A provider may not send that field. So there is a second guard: if a repair fails in the same way twice, it stops.

## 121 times past the end

For the 121 calls I needed a number. How many refusals in a row are too many? I could have said five, or ten. But I have 29 saved explorations, so I counted.

In the healthy ones, there were never more than **3** refused calls in a row in one reply. In the bad one there were **121**. In my split scan, where agents asked for files they were not allowed to open, there were up to 18. I took 8.

```python
class Refusals:
    """Counts refused calls in a row, inside one reply of the model."""

    def __init__(self) -> None:
        self.row = 0
        self.reason = ""
        self.skipped = 0

    def instead(self) -> str | None:
        """What to answer in place of running the next call, if it should not be run."""
        if self.row < REFUSED_IN_A_ROW:
            return None
        self.skipped += 1
        return NOT_RUN.format(count=self.row, reason=self.reason)

    def saw(self, result: str) -> None:
        refused = result.startswith("error:")
        self.row = self.row + 1 if refused else 0
        self.reason = result.splitlines()[0][:200] if refused else ""
```

After eight, the rest of that reply is not run. Every call still gets an answer, because the protocol wants one for each. The answer says "not run", and gives the reason of the last refusal. The next reply starts at zero.

## Would the guards have stopped a good run?

A guard that stops a healthy run is worse than no guard. So I ran all of them over everything I had saved:

| Saved | With the guards |
|---|---|
| 23 other explorations | nothing changes |
| The scan with 121 refusals | 113 calls are not run. All of them had been refused |
| The split scan, five explorations | 46 calls are not run. All of them had been refused |
| 9 cut maps from three days | they stop after the first or the second answer, and not after the third |

No call that had worked would have been lost. That is what I wanted to know.

One thing is an estimate. I had not saved `finish_reason` on most days, so I counted a reply as cut if it used the whole limit. The three answers of Day 8 were saved in full, and all three say `length`.

Then I ran one new scan with the guards on. 16 requests, a good map, and no guard fired. That shows only that they did not get in the way once.

## What still has no guard

**The tools it does not use.** I gave my agent two search tools, and it ignored them. I can count that. I cannot make a rule that says when a tool would have helped.

**Its confidence.** In four maps it marked 104 findings, and all 104 as "high". So that field says nothing. The guard is that no part of my program reads it.

And these three guards do not see useless work that succeeds. In the same scan, one reply read a single file in 155 small pieces. Every call worked.

[The list, the limits, and what they miss](https://github.com/Harshavardhan17/cartographer/blob/main/docs/failures.md) are in the repository, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-28.md) explain the code.

## What I'd do

1. **Save your runs.** I found all of this in old files.
2. **Look at a good run too.** The worst reply was in my best map.
3. **Read `finish_reason` today.**
4. **Count before you choose a limit.**
5. **Test a guard on the healthy runs,** and not only on the broken one.
6. **Write down what still has no guard.**

---

*If this was useful, a clap helps other people find it. What I want to hear: what did your agent do wrong in a run that you were happy with?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
