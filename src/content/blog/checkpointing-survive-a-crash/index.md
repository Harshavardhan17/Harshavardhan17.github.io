---
title: "Day 19: How an agent survives being killed halfway"
description: "I started my agent on a real codebase and killed it."
pubDate: 2027-01-01
heroImage: ./cover-day-19.png
day: "19"
order: 20
---
*I started my agent on a real codebase and killed it. Not a polite stop: `SIGKILL`, the kind a program cannot catch. It had made 15 requests, read 29 files, and was waiting for the last answer it needed.*

*Then I started it again in a new process. It needed one request to finish.*

*I did it a second time and killed it earlier, in the middle of its reading. That time it had to start again.*

---

## The Short Version

**Code for this day:** [cartographer at day-19](https://github.com/Harshavardhan17/cartographer/tree/day-19)

- **A saver in memory helps when a step fails.** It is gone when the process is.
- **Put the saved state in a file**, and a new process can carry on.
- **The state is saved between steps.** A kill costs you the step it lands in, whole.
- **Find the saved run by something you can work out again**, like the path of the repository. A random id is one more thing to lose.
- **That file holds source code and model output.** Decide who can read it, and when it is deleted.
- **To lose less, make the steps smaller.** A better saver does not help.

---

## What Day 15 left open

On Day 15 I broke a step on purpose, and the graph carried on from there with one request. It used `InMemorySaver`, which keeps its checkpoints in a dictionary inside the running program.

That is fine when a step fails and the program lives on. It is no help when the program itself dies. I tested that with a scripted model: one process scans and kills itself, and a second one tries to continue. It finds nothing.

(`MemorySaver`, which you may see in examples, is the same class under an older name.)

## A saver in a file

The version that writes to disk is a separate package, `langgraph-checkpoint-sqlite`. This is all of mine:

```python
@contextlib.contextmanager
def durable_saver(database: pathlib.Path) -> Iterator[SqliteSaver]:
    database.parent.mkdir(mode=0o700, exist_ok=True)
    database.parent.joinpath(".gitignore").write_text("*\n")
    with contextlib.closing(sqlite3.connect(database, check_same_thread=False)) as connection:
        connection.execute("PRAGMA secure_delete = ON")
        serde = JsonPlusSerializer(allowed_msgpack_modules=SAVED_TYPES)
        yield SqliteSaver(connection, serde=serde)
```

It is longer than the basic example, for three reasons.

**The folder is private, and ignores itself in git.** While a scan is unfinished, this file holds source code from the repository and everything the model wrote. My agent's own file tools refuse to open it too.

**`secure_delete`.** When the map is written, I delete the saved scan. I checked the file afterwards, and the source code was still in it. SQLite only marks the space as free. This setting makes it overwrite the data.

**`SAVED_TYPES`.** My map is made of my own classes. They came back from the file correctly, but with a warning for each one: a future version will block types it was not told about. So I list them.

## Finding the run again

LangGraph files each run under a `thread_id`. If you make up a random one, you must write it down before the crash. I use the folder name and a short hash of its full path. The same repository always gives the same id, so this is enough:

```
uv run python -m cartographer.graph --resume /path/to/the/repository
```

If an unfinished scan is saved and you forget `--resume`, the command stops and says so. It does not overwrite it.

## Carrying on

Starting and continuing are the same call. To start, you pass the first state. To continue, you pass `None`:

```python
        final = drive(compiled, None if resume else first, config)
```

Inside `drive`, one more setting matters. `durability="sync"` makes LangGraph write each step's state before the next step starts. The default, `async`, writes it while the next step is already running.

## A test that really dies

Raising an error in a test is not a dead process. So my test starts a second Python process with a scripted model. When that process asks for the map, it kills itself, by its own process id:

```python
mapper.post = lambda *_, **__: os.kill(os.getpid(), signal.SIGKILL)
```

Then the test continues the scan and counts. One request is sent, and it carries what the dead process had read.

## Killed for real, twice

I planned two runs on click, with a free model, and repeated neither. Each scan was its own process. I killed it and continued it in a new one.

| | Killed while waiting for the map | Killed in the middle of reading |
|---|---|---|
| Requests before the kill | 16, the last unanswered | 5 |
| Saved | everything it had read | only the starting state |
| Requests after the kill | **1** | **16** |

The first kill landed just after a save. All the reading was done and stored.

The second landed inside the reading step. In my graph that is one step, with up to 15 requests in it. The state is saved when a step ends, so the first five requests were lost and made again.

That is not a fault in the saver. My step is too big. If I want to lose less, I have to split it.

There is one more catch. My limit on requests counts what each finished step reports. After the second kill it said 16. The real number was 21.

| | No saver | In memory | In a file |
|---|---|---|---|
| **A step fails, the program lives** | start again | redo that step | redo that step |
| **The process is killed** | start again | start again | redo that step |
| **Left on your disk** | nothing | nothing | source code and model output, until you delete it |

The rest is in [`docs/durability.md`](https://github.com/Harshavardhan17/cartographer/blob/main/docs/durability.md), with how to delete the file. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-19.md) explain every line.

## What I'd do

1. **Decide what you want to survive.** A failed step and a dead process are different.
2. **Kill it for real once.** Raising an error in a test is not the same thing.
3. **Count the requests in your biggest step.** That is what a kill can cost.
4. **Treat the checkpoint file as a copy of the code.** Keep it private, and delete it when you are done.
5. **Look inside the file after you delete something.**
6. **Never overwrite an unfinished run without asking.**

---

*If this was useful, a clap helps other people find it. What I want to hear: how much would you lose if your longest job died right now?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
