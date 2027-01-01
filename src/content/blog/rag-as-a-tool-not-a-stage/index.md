---
title: "Day 23: Retrieval should be a tool, not a stage"
description: "How do you find every place that calls a function named echo?"
pubDate: 2027-01-01
heroImage: ./cover-day-23.png
day: "23"
order: 24
---
*How do you find every place that calls a function named `echo`? I searched the source of a Python library for the text `echo(`. It found all 25 calls. It also found 18 lines that are something else.*

*Then I asked eight questions the other way round, by what the code does and not by its name. "Hide what is typed when asking for a secret." With one word from each question, the same search found a right answer for two of the eight.*

*There is a kind of search made for such questions. It compares meaning, not text. I built it, and asked the same twelve questions. It also solved two of the eight, two others. Of the four questions about names it solved none.*

*Then I gave both searches to my agent. It used neither.*

---

## The Short Version

**Code for this day:** [cartographer at day-23](https://github.com/Harshavardhan17/cartographer/tree/day-23)

- **There are two kinds of question:** "where is this text?" and "what does something like this?"
- **Text search is exact.** It finds every match, and it can say that there is none.
- **Search by meaning always returns something.** So its answer is a place to look, and not a fact.
- **On my twelve questions, text search solved five and the search by meaning two.**
- **Both are tools.** The agent could choose one, or neither. It chose neither.
- **Search results are text from outside.** They need the same fence and the same file rules as reading.
- **I wrote the questions and the right answers down first,** before I scored anything.

---

## The stage that cannot be declined

The usual design is called RAG, retrieval-augmented generation. You cut your files into pieces and turn each piece into a list of numbers, an embedding, so that similar meanings are close together. For each question you take the closest pieces and put them in the prompt.

There, retrieval is a stage. It runs in front of the model, every time. If the question is "where is `echo` called?", the model still gets the pieces that sound similar, and it cannot say no.

An agent can already ask for a file. So let it ask for a search in the same way.

## One piece is one symbol

The size of a piece decides what you can do with it. If you cut every 500 characters, you get half a function without a name. I cut by symbol: one function, class or method is one piece. The result has a name, a file and a line, and the agent can pass those to `read_symbol`.

What goes into the embedding is the path, the name, the signature and the docstring. The code inside stays out:

```python
def chunks(path: str) -> list[Chunk]:
    """One per function, class and method. The last definition of a name wins."""
    source, _ = tools.parsed(path)
    lines = source.splitlines()
    found: dict[str, Chunk] = {}
    for node, name in symbols.definitions(ast.parse(source)):
        end = max(node.lineno, node.body[0].lineno - 1)
        signature = " ".join(" ".join(lines[node.lineno - 1 : end]).split())
        described = ast.get_docstring(node) or ""
        text = "\n".join(part for part in (path, name, signature, described) if part)
        found[name] = Chunk(symbols.span_of(node, name), text)
    return list(found.values())
```

I left the code out because questions are asked in words, and the docstring is where the words are. The price: a function without a docstring is hard to find. Whether this choice is right is something to measure, and not to believe.

If a name is defined several times, the last one wins. In typed Python the first ones are often `@overload` stubs without a body.

For the library that gives 1,281 pieces. That is so few that I compare them one by one, in plain Python. My plan had a vector database here. It was not needed.

## An index is a memory

An index says what a file was about when I read it. Files change. On Day 22 I made a rule for notes: a note counts only while its file has the same content. The index uses the same function for it:

```python
known = connection.execute("SELECT path, print, model FROM files WHERE root = ?", (root,))
current = {
    path for path, print_, model in known if (now.get(path), embedding.NAME) == (print_, model)
}
```

Everything else is thrown away and embedded again, before each search. A new model counts as a change too, because the numbers of two models cannot be compared.

The file is private, git ignores it, and it holds no source text.

## Two descriptions that point at each other

The model chooses a tool by its description. So each one says when to use the other:

> When you do not know the name, use search_code.

> When you know a name, or want its callers, use search_text.

And the reply of `search_code` starts with a warning: "There is always a closest one, so none of them may be right: read one before you use it."

A symbol that the agent only saw in a search does not count as read. If the map names it, the scan goes back and opens the file, as before.

The results also come back inside the fence, with the line that says to treat them as data. A search can bring lines from fifty places into the prompt at once. Any of them can be hostile. And a search must not show a file that the agent may not open, so both use the same check as reading.

## Twelve questions, written first

It is easy to try a few searches and keep the good ones. So I wrote twelve questions first, with the right answers from the source, and saved the list. Eight describe what code does. Four are about a name.

Both searches got the same questions. For the text search I took one word from each of the eight, and the name for the other four:

| | Text search | Search by meaning |
|---|---|---|
| By name | 3 of 4 | 0 of 4 |
| By what the code does | 2 of 8 | 2 of 8 |

The one that text search missed among the names was `environ`. It is also the start of "environment", and the reply is cut at 50 lines. The word I picked for each question matters too. Another word could have done better.

**Two and two is not the same two.** The search by meaning found the progress bar and the password prompt. Text search found the normal prompt and the editor. Together they solve four of eight, so the idea is not dead. But it is far from what I expected.

I looked at its answers afterwards. For the eight questions it gave 64 results, and 36 of them were tests. Asked for "a question and wait for the answer", it found many tests of `prompt`, and not `prompt`. You could get there from a test. But that is not what I had asked for, and I had fixed the rules before.

I did not change the questions or the settings to get a nicer number. A bigger model, or leaving out the tests, may do better. That would be a new test.

## Did the agent choose them?

I ran one real scan with both tools switched on. The agent called `search_text` zero times and `search_code` zero times. It did what it always does: list, outline, read.

| | Day 22, four tools | Day 23, six tools |
|---|---|---|
| Requests | 22 | 11 |
| Tokens in | 533,882 | 133,493 |
| Files opened | 12 | 6 |
| Calls of `search_text` | not offered | 0 |
| Calls of `search_code` | not offered | 0 |
| Symbols in the map | 16 | 16 |
| Name exists in that file | 16 | 12 |
| Line right | 15 | 12 |

It was a much shorter scan than the one from Day 22, and its map is weaker. Four names are wrong, such as `main` for `Command.main`. (`click.` in front is allowed, as on Day 25.) The tools are not the reason, because it never used them. The code changed between the days, and it is one run each.

I do not know why it ignored them. My task text does not mention a search.

**So why should it be a tool?** Because of this. As a tool, a search that nobody needs costs its description, here 371 tokens more in the first request. As a stage, it would have put eight results into the prompt for every question, and on my questions most of those were wrong.

Both tools are off by default, until I have seen that an agent uses them well. [The design and all the numbers](https://github.com/Harshavardhan17/cartographer/blob/main/docs/retrieval.md) are in the repository, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-23.md) explain the code.

## What I'd do

1. **Build the text search first.** It is short, exact, and needs no model.
2. **Cut code by symbol,** so that a result can be opened.
3. **Tie the index to the content of each file.**
4. **Let each description name the other tool.**
5. **Write the questions and the answers before you search.** I would have believed in the search by meaning.
6. **Count what you have** before you add a vector database.

---

*If this was useful, a clap helps other people find it. What I want to hear: what does your search answer badly, and how did you find out?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
