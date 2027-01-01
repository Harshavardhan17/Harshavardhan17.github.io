---
title: "Day 30: 30 parts, one agent, and six things I would do differently"
description: "In the first post of this series I wrote that no context window is large enough for a real repository."
pubDate: 2027-01-01
heroImage: ./cover-day-30.png
day: "30"
order: 31
---
*In the first post of this series I wrote that no context window is large enough for a real repository. On Day 03 I measured the one I use: about 481,000 tokens. The model I have used since Day 07 takes 1,000,000.*

*So the sentence was wrong, and I had both numbers by Day 07. I did not go back and compare.*

*This is the last part. I went through the saved runs and looked for more of these: things I could have known earlier, if I had looked. There are six.*

---

## The Short Version

**Code for this day:** [cartographer at day-30](https://github.com/Harshavardhan17/cartographer/tree/day-30)

- **30 is the number of parts.** They were not one a day.
- **At least 500 requests and 18.4 million tokens in,** all to free models. The logs have gaps, and I name them.
- **Six things I would do earlier.** Each one comes from a recorded result.
- **Some things did not work:** memory saved nothing, five agents wrote no map, and my eval missed a weaker agent.
- **It is v1.0 now.** That is a promise about the command and the format. It is not a promise that the maps are right.

---

## The numbers I have

Since Day 14, my real runs left a log with one line for each request. A small script adds them up:

```python
def added(name: str, entries: list[dict[str, Any]]) -> Row:
    """A request counts when it was sent. Not every one got an answer."""
    sent = [entry for entry in entries if entry.get("event") == "sent"]
    tokens_in = sum(entry.get("tokens_in") or 0 for entry in entries)
    tokens_out = sum(entry.get("tokens_out") or 0 for entry in entries)
    return name, len(sent) or len(entries), tokens_in, tokens_out
```

It says 500 requests, 18,411,878 tokens in and 388,120 out.

**It is "at least", because logs are missing.** Days 01 to 06 have none, and neither do Days 09 to 13. For Days 07 and 08 I have only the totals of three full runs.

Two scans show how far apart runs can be. Both are of the same library. On Day 20 one took 2.8 million tokens. The one from Day 30 took 215,141.

## Six things I would do earlier

**1. Check a claim before I write it down.** The context window is my example, because it is in the first post. A design can still need an agent that chooses what to read: every request sends everything again. But "it does not fit" was not the reason.

**2. Read why a reply stopped.** On Days 8, 17 and 24, a map was too long and was cut off. My code saw broken JSON and asked for a repair. It got another cut reply, twice more, each time. The answer has a field that says why it stopped. The log of Day 17 has the word `length` in it, three times. My code did not read that field until Day 28.

**3. Keep a log from the first request.** Mine starts on Day 14. It is a few lines of code, and it is the reason that I can write this post at all. It is also the reason for "at least".

**4. Fix the right answers early.** I got an answer key on Day 25, computed from the source. It could score thirteen older maps with no new request. It also corrected me. On Day 17 I had counted `click.echo` as a wrong name, because the file says `echo`. But `click.echo` is what a user of the library writes. The line was wrong. The name was fine.

**5. Count before I build on something.** I wanted my agent to go back when the model was not sure. Then I counted: 104 findings, all with high confidence. That time I counted first. On Day 23 I did not. I built two search tools, and in the real scan the agent used neither.

**6. Compare before and after.** Since Day 12 my agent asks git if there are uncommitted changes. On Day 29 I compared a repository before and after a scan. That question can change a file inside `.git`. It had been like that for 17 parts.

Four of the six need no model. They need a script and a look at what is already there.

## What did not work

| | What I hoped | What I saw, one run each |
|---|---|---|
| **A graph** (Day 21) | better maps | no clear winner, but a scan can continue, go back and ask |
| **Memory** (Day 22) | a cheaper second scan | fewer requests, 80% more tokens |
| **Five agents** (Day 24) | a fuller map | more files read, and no map |
| **An eval** (Day 25) | it notices a weaker agent | it did not |

The last row matters most. I cannot show you that Day 30 is better than Day 7. I can show you what it does and what it does not do.

## What v1.0 means

It means three things:

- **The command and the map format stay** as they are until a new major version. A test compares both with the page that promises it.
- **The tests pass in a fresh clone,** installed from the lock file.
- **The list of limitations is complete,** as far as I know. It has nineteen entries.

I tried the second one. I also used such a clone for one last scan of click. (One change came after it: the package that writes traces, which this scan did not use.) It took 13 requests. The map has 11 symbols, and all names and lines are right. click's folder was the same afterwards. My eval gives the map 0.90, and one map is not an average.

It also ran into a problem from Day 08, three times. If a Python function has several declarations, my tool says "ask for one of these", and offers the same name each time. That is number one on the list of limitations. It has been there the whole time.

[The full look back](https://github.com/Harshavardhan17/cartographer/blob/main/docs/retrospective.md) has every number by day. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-30.md) explain the release.

## What I'd do

If you start your own agent, do these before the second feature:

1. **Log every request:** tokens, and why it stopped.
2. **Write down five right answers** for one repository you know.
3. **Compare your target before and after a run.**
4. **Before you add a tool, count** how often it would have helped.
5. **Look up each number in your own text.** Start with the first page.

---

*If this was useful, a clap helps other people find it. Which of the six would you have done first, and what is missing from my list?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
