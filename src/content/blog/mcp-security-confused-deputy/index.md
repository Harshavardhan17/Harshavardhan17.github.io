---
title: "Day 13: The confused deputy living inside your agent"
description: "In 1988 Norm Hardy described a compiler that could write to a protected folder, because it kept statistics there."
pubDate: 2026-12-31
heroImage: ./cover-day-13.png
day: "13"
order: 14
---
*In 1988 Norm Hardy described a compiler that could write to a protected folder, because it kept statistics there. It also wrote debug output to any file a user named. One day somebody named the billing file. The compiler had the authority, the user supplied the name, and the bills were gone. He called the compiler [a confused deputy](https://doi.org/10.1145/54289.871709).*

*My mapping tool had the same shape. It runs with my permissions, and it took the folder to read from whoever called it. Until today that could be any folder on the machine, and what the agent reads there is sent to a model provider.*

*There is a second hole. A README is a file. Its text ends up in the prompt, and nothing marked which sentences came from the project and which came from me.*

---

## The Short Version

**Code for this day:** [cartographer at day-13](https://github.com/Harshavardhan17/cartographer/tree/day-13)

- **A path argument is an authority decision.** A sandbox check that validates against a model-supplied root is a boundary the caller moves.
- **A confused deputy is a program with authority that spends it on a caller's say-so.** The fix is to know whose authority each input carries.
- **The person who launches the server sets the boundary.** The allowlist comes from the environment; the argument is checked against it.
- **Allowlist shapes, not names.** A denylist loses to the one filename you did not think of.
- **Flattening a transcript loses the `role` field that marked text as data.** Fence it there, with a marker made fresh for every run.
- **This is mitigation, not isolation.** The process still runs with your privileges; the limitations list has to say so.

---

## The deputy in the spec, and the deputy in the process

A **confused deputy** is a program that holds some authority and is steered into using it for someone else's purpose. Here the authority is my file permissions. The steering comes from a `root` argument, which a model may choose, and the model's context may be full of text neither of us wrote. The UK's National Cyber Security Centre [uses the same idea for language models](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection), and warns that for them it can be reduced but not fully fixed.

The MCP security page also has a confused-deputy section, but about something else: proxy servers that hold OAuth credentials. The part that transfers is the order of its rules. Check who is asking *before* spending the authority, and match exactly, not by pattern.

**Prompt injection** is text in a model's input posing as an instruction. The MCP project's [local server guide](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security) names it as a threat, and its main answer is isolation: run the server in a container. The controls below are this project's own, and smaller.

## The check that guards a boundary the caller chose

Here is the check as it stood since Day 06:

```python
def resolve(path: str) -> pathlib.Path:
    candidate = (SANDBOX / path).resolve()
    if candidate != SANDBOX and SANDBOX not in candidate.parents:
        raise ToolError(f"{path} resolves outside the sandbox root {SANDBOX}")
    if not candidate.is_file():
        raise ToolError(f"{path} is not a readable file")
    return candidate
```

It joins the requested path onto the sandbox root, resolves it (`..` collapsed, symlinks followed), and refuses anything not under the root.

But the boundary's location was an argument. `map_repo` calls `set_sandbox(root)` with the root it was given, so `resolve` faithfully confirms that everything it opens is under the folder the caller named.

And there was no rule about which files. `.git/config`, which can hold a credential, passed both checks.

The obvious fix is a denylist:

```python
BLOCKED_NAMES = {".env", "id_rsa", "credentials"}

def safe(path: str) -> bool:
    return pathlib.Path(path).name not in BLOCKED_NAMES  # Broken. Do not ship this.
```

That loses to `.env.local`, `id_rsa.pub`, `credentials.txt.bak`, and `.git/config` — a directory, not a name. You would have to think of every name.

## Two allowlists and a rule about dots

The fix is one new module, `src/cartographer/trust.py`, holding three controls. `tools.resolve` calls its file rule, so every file-reading tool inherits it; `map_repo` calls its root check first; `mapper.evidence` wraps tool results in its fence. `docs/security.md` says which ideas are borrowed and which are this project's own. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-13.md) walk every line.

The root allowlist takes the serving root as an argument:

```python
def allowed_roots(serving: pathlib.Path) -> list[pathlib.Path]:
    listed = os.environ.get(ROOTS_VARIABLE, "")
    extra = [
        pathlib.Path(entry).expanduser().resolve() for entry in listed.split(os.pathsep) if entry
    ]
    return [serving.resolve(), *extra]
```

The serving root, and anything in `CARTOGRAPHER_ALLOWED_ROOTS`, was chosen by the person who started the process. The tool's `root` argument may be chosen by a model. Only the first may widen the boundary.

```python
def permitted_root(candidate: pathlib.Path, serving: pathlib.Path) -> pathlib.Path:
    resolved = candidate.expanduser().resolve()
    roots = allowed_roots(serving)
    for root in roots:
        if resolved == root or root in resolved.parents:
            return resolved
    listed = ", ".join(str(root) for root in roots)
    raise TrustError(
        f"{resolved} is not under a root this server may read. Allowed: {listed}. "
        f"Add one with {ROOTS_VARIABLE} before starting the server."
    )
```

It resolves `..` and links first, then accepts an allowed root or anything under one. `in resolved.parents`, not a string prefix: a prefix check passes `targets/click-evil` against an allowed `targets/click`.

Then the rule about which files:

```python
def readable(relative: pathlib.PurePath) -> None:
    hidden = next((part for part in relative.parts if part.startswith(".")), None)
    if hidden is not None:
        raise TrustError(
            f"{relative.as_posix()} is inside a dot-prefixed path ({hidden}), which this "
            f"reader never opens: that is where a checkout keeps git internals and "
            f"credentials"
        )
    if relative.name in READABLE_NAMES:
        return
    if relative.suffix.lower() not in READABLE_SUFFIXES:
        allowed = ", ".join(sorted(READABLE_SUFFIXES))
        raise TrustError(
            f"{relative.as_posix()} is not a suffix this reader opens. It opens: {allowed}"
        )
```

The dot rule runs first, so `.env.local` is refused for the right reason. `READABLE_NAMES` lets four files without a suffix through, such as `Makefile`. The cost: on click it also hides the CI workflows in `.github/`.

The file rule runs on the resolved path, so a link called `notes.md` that points at `.env` is refused as `.env`.

I launched the server over stdio on a throwaway repository with fake secrets in it:

```text
map_repo   the served folder        -> which revision should be mapped?
map_repo   its neighbour            -> not under a root this server may read
map_repo   a folder that is absent  -> not under a root this server may read
read file  .env, .git/config        -> refused, dot-prefixed path
read file  notes.md, a link to .env -> refused, dot-prefixed path
read file  key.pem                  -> refused, not a suffix this reader opens
read file  credentials.json         -> {"token": "fake"}
```

The last line is the honest one. `.json` is allowed, so a secret in an ordinary JSON file is still readable. And listings still show every file's name, `.env` included.

## A fence a committed file cannot close

The question is not whether to delimit untrusted text but *where*.

On the wire, a tool result arrives in a message whose `role` is `tool`. That role marks the channel: it says where those bytes came from. The step that writes the map flattens the transcript into one string, and the roles are gone. So the fence goes there, where the marking was lost.

```python
def marker() -> str:
    return f"UNTRUSTED-{secrets.token_hex(8)}"

def fence(label: str, body: str) -> str:
    return f"<<{label}>>\n{body}\n<</{label}>>"
```

`marker` makes sixteen hex characters from the operating system's random source; `fence` puts the text between an opening and a closing line carrying them. `evidence` makes one marker per run, states it once, and fences every tool result. A fixed marker is one a committed file could contain, and a file that closes your fence can write outside it.

I planted a README with a fake closing line and a harmless instruction. In the finished prompt the fake line stays inside the fence. That shows the text is marked. It does not show that a model will respect the mark, and I have not tested that.

| | Denylist of dangerous names | Root allowlist plus a shape rule | An OS sandbox: container or chroot |
|---|---|---|---|
| **Loses to** | one filename you did not think of | a secret with an allowed suffix under an allowed root | whatever you mount into it |
| **Costs** | almost nothing | one module, one env var, a suffix list to maintain | packaging, mounts, a slower loop |
| **Right when** | as an extra, never alone | a local tool with one operator | whenever you can, and always for servers you did not write |

The third column is the strong one, and it is what the MCP guidance recommends. The middle column is what the server can do for itself.

## What I'd do

1. **Treat every path argument as an authority decision**, and note which actor supplied it.
2. **Take the trusted root as a parameter**, not from the environment inside the function.
3. **Check the boundary before checking existence.** Otherwise a refusal tells the caller which folders exist.
4. **Refuse dot-prefixed components outright**, then allowlist suffixes.
5. **Fence untrusted text where the role field is lost**, with a per-run marker.
6. **Write down what you do not protect against.**

---

*If this was useful, a clap helps other people find it. The one I want to hear: what is the most surprising thing you have found sitting in a repository you cloned to test a tool against?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
