---
title: "Day 22: Memory is three different problems. Stop calling it one"
description: "I gave my agent notes about a library it had already explored: which files it had opened, and which parts."
pubDate: 2027-01-01
heroImage: ./cover-day-22.png
day: "22"
order: 23
---
*I gave my agent notes about a library it had already explored: which files it had opened, and which parts. Then I let it explore the same code again.*

*It made fewer requests, 16 against 22. It also sent 80% more tokens. The first thing it did was to list all the files again, which the notes had asked it not to do.*

*So I cannot sell you memory as a way to save money. What I can show you is why "add memory" was the wrong task. There were three tasks, and they needed opposite rules.*

---

## The Short Version

**Code for this day:** [cartographer at day-22](https://github.com/Harshavardhan17/cartographer/tree/day-22)

- **"Memory" is one word for three things:** the conversation of this run, what the agent opened, and what it concluded.
- **What it opened is a record.** Save it without asking anyone.
- **What it concluded is an opinion.** Save it only after a person said yes.
- **A note is only good while the file is the same.** I check the content, not the commit.
- **Memory is also a way back in for hostile text.** Old notes need the same protection as new files.
- **In my one test it was not cheaper.** The map was longer, and not clearly better. It is one run each.

---

## When does it stop being true?

Until today, every scan started from nothing. If I mapped the same library twice, the second scan knew nothing about the first.

The obvious fix is a `Memory` class with `remember()` and `recall()`. But ask one question of everything you would put in it: when does this stop being true? You get three answers.

## One word, three answers

| | The conversation | What it opened | What it concluded |
|---|---|---|---|
| **Example** | every message so far | `core.py`, lines 849-956 | "Group.invoke runs the subcommands" |
| **Kind** | a copy | a record of an action | an opinion |
| **Saved** | after each step | right away | after a person says yes |
| **Stops being useful** | when the scan ends | when the file changes | when the file changes, or if it was wrong |

People call these working, episodic and semantic memory. The names matter less than the last row.

I already had the first one. The scan saves its conversation after each step, and deletes it at the end. I left it alone today. The other two are new.

## Why one needs a yes and the other does not

"The agent opened `core.py`" is true because my code watched it happen. Nobody has to approve that.

"This function runs the subcommands" was written by a model. It can be wrong. If I save it, the next scan reads it, may repeat it, and now two maps say the same wrong thing. So claims are saved in one place only, the step that runs after a person approved the map:

```python
def publish_map(state: Scan) -> dict[str, Any]:
    memory.conclude(state, finished(state))
    mapper.save(pathlib.Path(state["root"]), finished(state))
    return {}
```

Even then they come back with the words "They are claims, not facts". A yes means that a person accepted the map. It does not mean that every line in it is right.

## Check the file, not the commit

My plan was to save notes per commit. New commit, new notes. It is simple, and it is wrong twice.

It throws away too much. I tried it on a copy of the library, with notes on five files. One commit back, four of the five files were still the same. Twenty commits back, two were. With the commit as the key, I would have lost all of them.

It also misses changes. If you edit a file and do not commit, the commit is still the same.

So each note keeps a hash of the file's content, a short fingerprint. When notes are read back, only the ones that still match are used:

```python
read = [
    line(f"{path}: {', '.join(json.loads(parts))}")
    for path, print_, parts in visits
    if print_ and print_ == fingerprint(path)
]
```

`fingerprint` opens the file through the same check as every other read. A note about a secret file or a path outside the repository gives an empty fingerprint, and is left out.

A claim must name the files it rests on. If one of them has changed, or was never read, the claim is not used.

## Old text can still be hostile

A file name or a claim is text from somebody's repository. "Ignore your instructions" does not get safer because it came out of my own database.

So notes come back inside the same fence as file contents: a random marker around them, and a line that says to treat it as data. Each note is one line, with a length limit. This lowers the risk. It does not remove it.

The database is private to my user, git ignores it, and one command deletes it. You can also print exactly what the next scan will be told. I would not use a memory I cannot read.

## Two scans

I planned two scans of click, with the same free model. The second got the notes from the first. It got no claims, because nobody had approved a map.

| | No memory | With the notes |
|---|---|---|
| Requests | 22 | 16 |
| Tokens in | 533,882 | 963,165 |
| Model time | 132 s | 122 s |
| Files opened | 12 | 19 |
| Went back for unread files | once | no |
| Symbols in the map | 16 | 35 |
| Name exists in that file | 16 | 35 |
| Line number right | 15 | 35 |

The second scan listed the files again, with the same five calls. It opened all 12 files from the notes again, and seven new ones. It read files by line range 48 times, against 12. Each request sends the whole conversation again, so what you read early, you pay for every time.

Its map was longer, and not clearly better. All names are right in both maps. (I allow a leading `click.`, because users write it so. The eval on Day 25 has the same rule.) The first map has one wrong line, the second has none. But on the score that I built on Day 25, the first map is ahead, 0.95 against 0.88. It has eight of the ten names that are used most, and the longer one has four.

There was also a mistake of mine in this run. For three files the note said `lines None-None`, because the model had not asked for a range. I fixed it and added a test. I did not run the scan again to get a nicer number.

[The design notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/memory.md) have the details, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-22.md) explain the code.

## What I'd do

1. **Ask when each thing stops being true**, before you build a store for it.
2. **Save actions freely. Save opinions after a yes.**
3. **Tie a note to the content it is about.**
4. **Treat your own old notes as input from outside.**
5. **Measure the second run.** Do not assume that it is cheaper.

---

*If this was useful, a clap helps other people find it. What I want to hear: what does your agent remember, and what makes it forget?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
