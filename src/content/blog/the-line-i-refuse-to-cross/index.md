---
title: "Day 29: The line I refuse to cross: it writes docs, never code"
description: "My agent reads code and writes a document about it."
pubDate: 2027-01-01
heroImage: ./cover-day-29.png
day: "29"
order: 30
---
*My agent reads code and writes a document about it. It could also write code. It has the file, the line, and a model that likes to help. One more tool would be enough.*

*I do not want that tool. That is an opinion, and I will argue for it below. But until today it was also only a sentence. Nothing in my project would have noticed if somebody had added such a tool.*

*So today I tried to prove it. I compared a repository before and after a scan, file by file. And my first honest answer was: no, it does change something.*

---

## The Short Version

**Code for this day:** [cartographer at day-29](https://github.com/Harshavardhan17/cartographer/tree/day-29)

- **My agent writes documents, never code.** Since today a test fails if that changes.
- **The proof has four parts:** a list of all places that can write, a list of all arguments a model can fill in, a comparison before and after, and Python as a witness.
- **It found a write that I did not know about.** `git status` can change a file inside `.git`.
- **It also found a careless default.** If I started a scan inside a repository, my files landed there.
- **It is not a sandbox.** It makes a change visible. It does not make it impossible.
- **Why I draw the line here is an opinion.** You may draw it somewhere else.

---

## Why I draw it here

This part is an opinion.

A wrong sentence in a map is read by someone who has the code open. That person can look, and see that it is wrong. Then it is over.

A wrong line in the code runs. Others call it. They copy it. After a while it is not a suggestion any more. It is how the program works.

My agent does not know when it is wrong. On Day 16 it was sure about 104 findings out of 104. On Day 25 my own test could not tell a weak version of it from the normal one. An agent like that may write things that people check. It should not write things that computers run.

There are good reasons to draw the line elsewhere. A tool that proposes a change, and a person who applies it, can work well with good tests. I did not build that, and I have no numbers about it.

## From a sentence to a test

"It never writes code" is easy to say. What would show that it is false?

**One: a list of every place that can write.** A test reads the whole package, not as text but as a syntax tree, and collects each call that can change something outside the program. There are ten:

```python
CAN_WRITE = {
    ("agent.py", "main", "write_text"): "transcript.json, a command for developers",
    ("boundary.py", "write_new", "open"): "the only way that a map gets written",
    ("checkpoints.py", "private_folder", "mkdir"): "the private folder",
    ("checkpoints.py", "private_folder", "write_text"): "its .gitignore",
    ("checkpoints.py", "private_database", "sqlite3.connect"): "saved scans, memory and index",
    ("mapper.py", "save", "MAPS.mkdir"): "the folder for maps",
    ("revisions.py", "git", "subprocess.run"): "git, only for reading: see GIT_READS",
    ("spending.py", "save_prices", "write_text"): "the public price list",
    ("tracing.py", "file_tracer", "open"): "one trace",
    ("tracing.py", "recording", "mkdir"): "the folder for traces",
}
```

If someone adds an eleventh, the test fails. They can add it to the list. But then it is a line in a diff, and somebody has to say why.

**Two: a list of every argument that a model can fill in.** A tool that writes needs something to write. So the test knows each tool and each argument: a path, a name, a line, a search text. If a new one appears, it fails, whatever it is called.

## The comparison said no

**Three: before and after.** I take a small repository with an uncommitted change. I let the agent scan it, with a scripted model, and approve the map. Then I compare the content, the permissions and the time of every file, with `.git`.

**With my code from Day 28, it failed.** One file was different: `.git/index`.

My agent asks git if there are uncommitted changes, so that it can write that into the map. For that it runs `git status`. That sounds like reading. But git keeps a list of file times, and if they have changed, `git status` updates it. No code was touched. Still, "it changes nothing" was not true.

There is an option for it, `--no-optional-locks`. Now the comparison is clean. I made it with a copy of the real library too, with the old code and the new one. The old code changed that one file. The new one changed none of the 225 files and folders.

**Four: Python as a witness.** Python can report every file that is opened for writing, also by libraries. I let it watch a whole scan. Nothing was inside the repository.

## The wrong folder

The comparison only works if I start the agent in another folder. What if I start it inside the repository, as most people would?

Then it wrote `maps/` right there, and its private folder with saved source code too. The second one was ignored by git. The first one was not. One careless commit, and my agent's text is part of the project.

So now it stops before the first request, and says what to do:

```python
def keep_out(root: pathlib.Path, places: Sequence[pathlib.Path], instead: str) -> None:
    """Refuse before anything is written, if it would land in the repository that is read."""
    wrong = [str(place.absolute()) for place in places if inside(place, root)]
    if wrong:
        raise BoundaryError(
            f"{' and '.join(wrong)} would be inside {root}, the repository that is being read. "
            f"Nothing was written. {instead}"
        )
```

You can start it from another folder, or add `--write-inside` if you want the map there. It follows links first, because a folder called `maps` may point into the repository.

**If you used it before, this is a change.** `cartographer .` now refuses. If your editor starts the MCP server inside the repository, it needs one more setting.

## What this is not

- **It is not a sandbox.** The program runs with my rights. If its code tried to write, nothing would stop it.
- **It does not protect against someone who changes the code.** They can change the list as well. It only makes them do it in the open.
- **It is not complete.** There are more ways to write a file than I know. That is why I have the witness, and the witness saw one scan.
- **Another program runs.** Git, for three questions.
- **It says nothing about the text.** A map can be wrong, and a person can copy the mistake into code.

For a real wall you need the system: a container, or a user who may only read. If the code matters to you, use one.

## What would move the line

I do not think that this line is right for all time. For me, four things would have to be there first:

- Tests that are known to fail when the code is wrong.
- One small kind of change with a name, and not "edit the code".
- A person who applies it, with their own name. The agent never has the key.
- A count of how often it is wrong, made before it is switched on.

I have none of the four today. [The rules and the proof](https://github.com/Harshavardhan17/cartographer/blob/main/docs/boundary.md) are in the repository, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-29.md) explain the code.

## What I'd do

1. **Write your line down as a test.** A sentence does not fail.
2. **Compare before and after,** with permissions and `.git`.
3. **List what a model can fill in,** and not only what the tools are called.
4. **Start your tool in the wrong folder once.**
5. **Say what your proof does not cover.**
6. **Call an opinion an opinion.**

---

*If this was useful, a clap helps other people find it. I would like to hear the other side: where is your line, and what fails if someone crosses it?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
