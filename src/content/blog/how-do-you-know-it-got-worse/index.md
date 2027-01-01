---
title: "Day 25: Evals: how do you know your agent got worse?"
description: "I made my agent worse on purpose."
pubDate: 2027-01-01
heroImage: ./cover-day-25.png
day: "25"
order: 26
---
*I made my agent worse on purpose. It normally gets 14 turns to explore a repository. I gave it 3.*

*Then I scored its maps with a program, against answers I had fixed before. Two normal scans, two weak ones. The normal ones got 0.823 and 0.778. The weak ones got 0.780 and 0.747.*

*My rule was that both weak scans must be below both normal ones. They are not. My eval did not notice.*

---

## The Short Version

**Code for this day:** [cartographer at day-25](https://github.com/Harshavardhan17/cartographer/tree/day-25)

- **An eval is a fixed set of answers and a program that compares.** "It looks fine" is not one.
- **The answers must exist before the run.** Mine are computed from the source by a script.
- **What is opinion stays out of the score.** I have such a file too. An AI model wrote it, and no person has checked it.
- **Test your eval with an agent that you made worse.** If it does not notice, you know what it is worth.
- **Mine did not notice.** Maybe 3 turns are enough. Maybe my questions are too easy. Four scans cannot say which.

---

## Looking is not measuring

Until today I had looked at maps and compared a few numbers. Are the names real? Is the line right? That finds bad maps. It does not tell me if a change made the agent worse, because I had no fixed answers, and I looked at different things each time.

An eval fixes three things before the run: the code that is mapped, the right answers, and the rule for the score.

## Answers that nobody chose

The code is httpx, at one commit. If the repository is at another commit, the program refuses to score.

The hard part is the answers. Who says what a good map of httpx must have? The plan for this day said that a person writes them by hand, one repository at a time. Nobody did that, so I will not say it. I took answers that nobody has to choose:

```python
def make_key(package: str) -> Key:
    """The names of a package that the most files outside it use, and where they are defined."""
    home = next(p for p in ("", "src/") if tools.openable(f"{p}{package}/__init__.py")) + package
    defined: dict[str, str] = {}
    for path, _ in trees(f"{home}/"):
        for name in lines_of(path):
            if not name.startswith("_"):
                defined.setdefault(name, path)
    outside = [tree for path, tree in trees() if not path.startswith(f"{home}/")]
    counts = Counter(
        name for tree in outside for name in used_from(package, tree) if name in defined
    )
    ranked = sorted(counts, key=lambda name: (-counts[name], name))[:MOST_USED]
    return Key(package, revisions.label(tools.SANDBOX), {name: defined[name] for name in ranked})
```

It looks at all files outside the package, and counts how many use each name. The ten names used most are the key. For httpx that is `Request`, `Response`, `Client`, and seven more. Anyone can run it again and get the same list.

It is not a perfect list. The files outside the package are mostly tests, so a helper for tests is in it, and `httpx.get` is not. But it was there before the runs, and it does not know my agent.

There is a second file, with the files a newcomer should read first. That is an opinion. An AI model wrote it from the source, and no person has reviewed it. It says so in the file, and it does not count.

## Five small questions

A program cannot say if a map is good. It can answer five smaller questions:

1. Does each name exist in the file? (`httpx.Client` counts as `Client`.)
2. Is the line right?
3. How many of the ten most used names are in the map?
4. How many of their files?
5. Does each claim point at a file and a line that exist?

The score is the plain mean of the five.

## Test the test

An eval that always says "fine" is useless, and you will not see that from a good score. So I tested it with an agent that I had made weaker.

The plan was fixed before the first request, with the hashes of the answers and of the scoring program: two scans with 14 turns, two with 3, the same model and settings, and no repeats. And one rule:

```python
def separated(normal: list[float], weaker: list[float]) -> bool:
    """Every weaker run scored below every normal one."""
    return max(weaker) < min(normal)
```

Here is all of it:

| | Normal 1 | Normal 2 | Weaker 1 | Weaker 2 |
|---|---|---|---|---|
| Exploring turns allowed | 14 | 14 | 3 | 3 |
| Requests | 19 | 18 | 9 | 10 |
| Tokens in | 450,108 | 407,054 | 110,736 | 95,760 |
| Names that exist | 1.00 | 1.00 | 1.00 | 1.00 |
| Lines that are right | 1.00 | 1.00 | 1.00 | 1.00 |
| Most used names found | 0.50 | 0.50 | 0.40 | 0.40 |
| Their files found | 0.67 | 0.50 | 0.50 | 0.33 |
| Evidence that points at something | 0.95 | 0.89 | 1.00 | 1.00 |
| **Mean** | **0.823** | **0.778** | **0.780** | **0.747** |

**Not told apart.** The better weak scan is 0.002 above the worse normal one. That is no difference at all, and my rule needs one.

The weak scans used about a quarter of the tokens.

## Two ways to read this

**Reading one: the agent did not get worse.** Perhaps 3 turns are enough for a library of this size. Then I have been paying for turns that I do not need.

**Reading two: the eval is blind.** The first two questions were answered perfectly by all four. They cannot show a difference. The fifth even worked against the normal scans: each had one claim that points at a list of files, and my program wants a file.

After the fact I can find things that look right. One question, the most used names, does tell them apart, by one name of ten. The opinion file does too. But I had fixed the rule before. If I pick the question that gives me the answer I want, I do not need an eval.

And the numbers are small. Even if both setups were equal, my rule would say "worse" in one of six cases. Two scans of each cannot find a small drop. For that I need more scans and more than one library.

I also scored the 13 finished maps of click that I had saved. That cost nothing. They go from 0.74 to 0.96, with different code and limits, so I do not read a trend into them.

[All scores and the rules](https://github.com/Harshavardhan17/cartographer/blob/main/docs/evals.md) are in the repository, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-25.md) explain the code.

## What I'd do

1. **Fix the answers and the rule before the first run.** Save their hashes.
2. **Compute the answers if you can.** If not, write down who wrote them.
3. **Keep opinions in another file.**
4. **Make your agent worse on purpose, and see if the eval notices.** Do this first, and not last.
5. **Throw out questions that everybody answers perfectly.** Before the next run, not after this one.

---

*If this was useful, a clap helps other people find it. What I want to hear: did you ever break your agent on purpose, and did your eval notice?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
