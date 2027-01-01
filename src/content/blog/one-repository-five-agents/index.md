---
title: "Day 24: I split one repository between five agents. Count the edges first"
description: "I gave one Python library to five agents, one folder each."
pubDate: 2027-01-01
heroImage: ./cover-day-24.png
day: "24"
order: 25
---
*I gave one Python library to five agents, one folder each. They read 126 of its 130 files. They used a little over a third of the tokens that one agent used to read 115.*

*Then the map had to be written from what they found. The reply was too long and was cut off. Three tries, cut at the same character. No map.*

*The single agent wrote its map, with 41 symbols, and every name and line in it was right. I ran each of them once, so this is a story and not a law. But I had counted something before the first request, and it told me part of what would happen.*

---

## The Short Version

**Code for this day:** [cartographer at day-24](https://github.com/Harshavardhan17/cartographer/tree/day-24)

- **Before you split a repository, count the imports the split would cut.** It takes no model.
- **Here, splitting by folder cut the fewest:** 92 of 153. Handing out files in turn cut 129.
- **The count is not enough.** Most of the files that agents asked for and could not have were not linked by an import.
- **Five agents read more, for fewer tokens.** Short conversations are cheap.
- **Five agents gave me no map.** One agent has failed in the same way before, so I do not blame the split.
- **I did not test if five at once are faster.**

---

## Count what the split cuts

If you split files between agents, each agent sees its files and not the rest. If file A imports file B, and they are in different parts, nobody sees both. So I counted those pairs first:

```python
def cut(found: list[Edge], parts: list[list[str]]) -> int:
    owner = {path: number for number, part in enumerate(parts) for path in part}
    return sum(owner[left] != owner[right] for left, right in found)
```

The library is click. It has 130 files that my agent can open, and 153 pairs where one file imports another.

| Split | Parts | Imports cut, of 153 |
|---|---|---|
| Files in turn | 2 | 78 (51%) |
| Files in turn | 5 | 129 (84%) |
| Files in turn | 10 | 145 (95%) |
| Neighbours, same size | 2 | 93 (61%) |
| Neighbours, same size | 5 | 122 (80%) |
| Neighbours, same size | 10 | 132 (86%) |
| **By top folder** | 5 | **92 (60%)** |

I had written down before that a split by folder is the worst choice. That was measured on another version, with a count that missed relative imports. On this version it is the best of the ways I tried. All 61 imports inside the library stay together, because one agent gets the whole library.

That should make you suspicious. The split that cuts the least is the one where one agent has all the important code.

**What this count misses.** `import click` points at one file, `__init__.py`, and not at the code that is really used. Calls and inheritance are not counted. And a page of documentation imports nothing, so by this count it depends on nothing. Remember that one.

## Five agents, each behind a wall

Each agent gets the task, a list of its files, and the sentence that others read the rest. It can see all file names. If it opens a file from another part, it gets an error: "belongs to another agent".

The rule for this must not be shared. My tools keep the repository folder in one global variable, and five agents run in one process. For the folder that is fine, because all five have the same one. For the list of files it would be a bug: the last agent to start would change the list for all. So that setting belongs to the thread:

```python
PART: ContextVar[frozenset[str] | None] = ContextVar("PART", default=None)

@contextlib.contextmanager
def only(part: list[str] | None) -> Iterator[None]:
    """Let this agent open these files and no others. Each thread has its own setting."""
    before = PART.set(None if part is None else frozenset(part))
    try:
        yield
    finally:
        PART.reset(before)
```

A test starts five agents that wait for each other, and checks that each still has its own files. Everything else is as before: the limits, the fence, the saved scan, and the question for a person at the end.

## One scan of each

I planned two scans before the first request. Same version of click, same free model, same settings. Both had at most 25 requests for exploring: one agent with all of them, or five agents with five each.

| | One agent | Five agents |
|---|---|---|
| Exploring requests, of 25 | 19 | 25 |
| Tokens in, exploring | 1,527,663 | 578,116 |
| Files opened, of 130 | 115 | 126 |
| Calls refused, "belongs to another agent" | 0 | 89 |
| Tokens into the map writer, first try | 401,529 | 340,535 |
| Replies from the map writer | 1 | 3, all cut off at 8,192 tokens |
| Map | 41 symbols | **none** |
| Names and lines right (rule of Day 25) | 41 and 41 | |

**Reading was cheaper.** Every request sends the whole conversation again. Five short conversations cost much less than one long one.

**89 calls went to files of another agent.** Three of the five did this: the one with the README, the one with the docs, and the one with the tests. They wanted the source code. The first two made 71 of those calls, and by my count they had no imports to cut. Documentation needs the code it describes, and no import says so.

**Then no map.** The writer had to turn five reports into one answer, and the answer was longer than the limit of 8,192 tokens. I do not know that the split caused it. On Day 17 the same thing happened with a single agent. And the writer had less to read here than with one agent.

I did not run it again until it worked. The scan is saved, and it stopped where it stopped.

## What this does not show

- **It is one run of each.** Another run may give a map, or lose the other one.
- **Time.** The free model allows 20 requests a minute. So the five ran one after the other, with a pause between requests. I cannot say if five at once would be faster.
- **The budget was not quite the same.** One agent cannot use what another left over. The single agent stopped by itself after 19 requests.
- **Is the map good?** I checked names and lines, and not the claims.

I would still try several agents when the parts really are separate, for example four services that share nothing. That is an opinion. I have not tested it. [The numbers and how I counted](https://github.com/Harshavardhan17/cartographer/blob/main/docs/parallelism.md) are in the repository, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-24.md) explain the code.

## What I'd do

1. **Count the edges first.** If most are cut, you know before you pay.
2. **Then ask what your count cannot see.** For me it was the documentation.
3. **Let each agent fail loudly at the border.** The refused calls told me more than the map would have.
4. **Plan for the step that joins the results.** It is the one place where everything arrives.
5. **Never keep a per-agent setting in a global.**

---

*If this was useful, a clap helps other people find it. What I want to hear: what did you split between agents, and what happened when you joined the results?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
