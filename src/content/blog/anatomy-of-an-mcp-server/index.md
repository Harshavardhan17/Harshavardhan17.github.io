---
title: "Day 10: Anatomy of an MCP server: tools, resources, prompts"
description: "On Day 08 my agent spent a whole run finding its way around click."
pubDate: 2026-12-31
heroImage: ./cover-day-10.png
day: "10"
order: 11
---
*On Day 08 my agent spent a whole run finding its way around click. It listed the files, outlined four of them, asked for fifty symbols and used every turn it had. It never opened the parser or the types.*

*A list of every symbol in every Python file, those two included, takes no model to build. For click it is 1,595 lines. The agent never had it, because nothing offered it.*

*Today the server does. The interesting part is not the code but where to put it. MCP, the open protocol that lets AI programs use a server's tools and data, gives you three places, and they differ in one way: who is allowed to pull the trigger.*

*I have not measured whether attaching the list gives a better map. No model ran today.*

---

## The Short Version

**Code for this day:** [cartographer at day-10](https://github.com/Harshavardhan17/cartographer/tree/day-10)

- **The three primitives differ by who initiates them**, not by what they hold. Tools are model-controlled, resources are application-driven, prompts are user-controlled. That is the whole taxonomy.
- **A server that exposes only tools leaves everything to the model**: it has to think of asking.
- **One resource per file is allowed, and still a poor idea.** The list grows with the repository. The large set becomes one RFC 6570 URI template, an address with a blank in it.
- **A file resource returns the bytes; the file tool returns a view of them.** The same file behind both is a distinction, not duplication.
- **A prompt is the primitive meant for a person to invoke on purpose**, which makes it the right home for a workflow you want followed the same way twice.
- **A view of the whole repository needs a cap**, because the reader pays for all of it.

---

## Everything is a tool, and that is a decision

It is easy to stop at tools: one decorator, and the model can call your code.

Here is that default applied to a symbol index of the whole repository, with no source code in it:

```python
@mcp.tool()
def repository_outline() -> str:
    """Every symbol defined by every Python file under the repository root."""
    return "\n\n".join(outline_section(path) for path in source_paths())
```

Nothing is wrong with that code. The problem is when it runs. A tool is reached mid-turn, by a model that has decided it needs something, so the map of the repository is only read if the model thinks to ask for it.

The host application, the editor or chat program the person is using, can know before the model says a word that a question about an unfamiliar repository wants an index attached. If the server offers only tools, nothing on it is marked as meant for that.

The specification says plainly who each primitive belongs to:

| | Tools | Resources | Prompts |
|---|---|---|---|
| **Spec wording** | model-controlled | application-driven | user-controlled |
| **Who initiates** | the model, mid-turn | the client application, whenever it chooses | a person, for example from a menu |
| **Reached when** | the model thinks of it | the client decides this context is worth attaching | someone picks it deliberately |
| **Right for** | anything whose usefulness depends on the question | context worth attaching whatever the question is | a workflow you want followed the same way twice |

"User-controlled" can mislead, so the prompts page pins it down: it means who decides *when* the prompt is used, not who wrote it. The server still authors every word.

Today touches four files. `server.py`, the MCP server, grows from one tool to four tools, two resources, a template and a prompt, all thin wrappers over `tools.py`. `probe.py`, the in-process client, learns to list all three primitives. `tests/test_server.py` pins the design down, and a new `docs/mcp-primitives.md` records which capability went where and why. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-10.md) explain every line; here are the parts that carry the argument.

## The list you should not build

So the repository becomes resources. One resource per file is the obvious move. The spec does not forbid it: `resources/list` "**MUST NOT** vary per-connection", and this process serves one repository, so every connection would get the same list. It is still a poor list. It grows with the repository, 142 entries for click, before anyone has asked for a file.

The primitive for a large, parameterised set is a template, advertised through `resources/templates/list` rather than `resources/list`:

```python
@mcp.resource("repo://{path}")
def repo_file(path: str) -> str:
    """One file from the repository, verbatim, with no line numbers. Fill this template
    from a repo:// URI listed by cartographer://index.
    """
    return attempt(file_text, path, refusal=ResourceNotFoundError)

def file_text(path: str) -> str:
    return tools.resolve(path).read_text(errors="replace")
```

The `{path}` in the decorator is the blank: a client asks for `repo://README.md`, the SDK matches the pattern and passes `README.md` in as `path`. `tools.resolve` is the same sandbox check the file-reading tools use.

That leaves two concrete resources: an index of the repository, and its outline.

```python
@mcp.resource(OUTLINE_URI)
def repository_outline() -> str:
    """Every symbol defined by every Python file under the repository root, file by file,
    with line ranges and no source code. The shape of the whole repository in one
    attachment.
    """
    sections: list[str] = []
    for path in source_paths():
        if pathlib.Path(path).suffix not in tools.PYTHON_SUFFIXES:
            continue
        if len(sections) >= MAX_OUTLINED:
            sections.append(f"... more Python files, over the {MAX_OUTLINED} file cap")
            break
        section = outline_section(path)
        if section:
            sections.append(section)
    return "\n\n".join(sections) or "no Python files under this root"
```

It walks every source file in sorted order, skips anything that is not Python or defines nothing, and appends one outline per file. A file that does not parse costs one `error:` line instead of failing the read.

For click it covers 75 files in 1,595 lines and 75,595 characters, about 6% of the 1,239,879 characters of source. That is small beside the code and still a lot to attach, and it is paid for again on every request that carries it. `MAX_OUTLINED` keeps a larger repository from making it unbounded. The single-file template has no such cap yet: `core.py` alone is 147,844 characters.

Two tests hold the design in place:

```python
def test_only_the_two_repository_wide_views_are_concrete_resources() -> None:
    listed = sorted(probe.attribute(resource, "uri") for resource in resources())

    assert listed == ["cartographer://index", "cartographer://outline"]

def test_every_file_uri_in_the_index_can_be_read(repo: pathlib.Path) -> None:
    index = probe.text_of(read("cartographer://index")).splitlines()
    uris = [line for line in index if line.startswith("repo://")]

    assert [probe.text_of(read(uri)) for uri in uris] == ["# hello", APP.strip()]

```

The first fails if someone registers a resource per file. The second exists because my first version broke it. The index listed plain paths such as `repo://src/click/core.py`, but a plain `{path}` does not match a slash. Of the 142 addresses for click, 137 came back "Unknown resource". RFC 6570 says a slash in such a value is written `%2F`, so the index now lists `repo://src%2Fclick%2Fcore.py`, and all 142 open.

## The same file, twice, on purpose

`repo://{path}` returns a file verbatim. `read_repo_file` returns the same file with line numbers and a header. That is not duplication that survived a refactor.

A resource is **the bytes**, for an application that is going to paste them into a context window. A tool is **a view of the bytes**, shaped for a model that has to cite what it read. Line numbers are noise to the first and the entire point for the second.

They also refuse differently. When a tool cannot do what was asked, the result is flagged as an error and carries a message for the model to act on. When a resource does not exist, [the spec](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) requires a protocol error, code `-32602`. My draft returned the text `error: ...` as if it were the file. One shared helper, `attempt`, now turns every refusal into the right kind.

## What a prompt is actually for

The last primitive looks like a string constant with holes in it. It is, and that is fine. The value is that a *person* can reach it:

```python
@mcp.prompt()
def explain_symbol(path: str, name: str) -> str:
    """Explain one symbol in the repository, grounded in what the tools return."""
    return (
        f"Explain {name} in {path}.\n\n"
        f"Call outline_python_file on {path} first if you need the exact spelling of the "
        f"name, then read_python_symbol to get the definition. Say what it does, what "
        f"depends on it, and what would break if it were deleted. Cite the line numbers "
        f"the tool returned. Where the code does not tell you, say so rather than "
        f"guessing."
    )
```

The two parameters become the prompt's arguments, for the client to ask the person for; the docstring is its description. Every sentence in the returned text is routing: cheap tool first, expensive tool second, cite what you read, admit the gap instead of filling it. All of it could have been buried in a tool description and hoped for. As a prompt, a person chooses it on purpose when they want the careful answer.

Nothing calls a model here. The client sends the arguments, the server returns the filled-in text, and the client decides what to do with it.

## What I'd do

1. **Sort every capability by who should initiate it** before writing any of them. The question is not "is this useful" but "who knows when this is useful".
2. **Give the application at least one resource.** A server with nothing worth attaching before the model speaks is telling you something.
3. **Cap the repository-wide views on the first version**, and measure one on a real repository.
4. **Write the test that says which resources are concrete.**
5. **Read back every address your server advertises.** Mine advertised 137 that did not open.
6. **Put the workflow in a prompt**, not in a longer tool description.

---

*If this was useful, a clap helps other people find it. I want to hear the other side of this: what is the one thing your editor should be attaching to every question without being asked, and does anything currently let it?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
