---
title: "Day 21: The whole explorer, rebuilt as a graph with an approval gate"
description: "I asked my MCP server to map a library."
pubDate: 2027-01-01
heroImage: ./cover-day-21.png
day: "21"
order: 22
---
*I asked my MCP server to map a library. It explored the code, wrote a map, and stopped. It sent the map back with a note: nobody has approved this, and I cannot.*

*Then I ran my old script on the same library, with the same settings. It is three function calls from week one. It wrote its map straight to disk. Four of the symbols in it were in files it had never opened, all with the line number 0.*

*Those two runs are the best case I can make for a week of LangGraph. The rest of the numbers are less kind.*

---

## The Short Version

**Code for this day:** [cartographer at day-21](https://github.com/Harshavardhan17/cartographer/tree/day-21)

- **There is one way to make a map now.** The command and the server run the same graph.
- **The graph did not make better maps.** Next to the old script, one run each, there is no clear winner.
- **It changed what happens around the map:** missed files are read, a killed run continues, nothing is written before a yes.
- **The server has no approve tool, on purpose.** Whoever calls it is usually a model.
- **When you delete the old code, keep what its tests proved.**
- **I still cannot say if a map is good.** That needs a different kind of work.

---

## One graph, for everything

Week three added one thing a day:

| Day | Added | What it changes |
|---|---|---|
| 15 | the same steps as a graph | each step can be watched |
| 16 | a rule for each key in the state | later steps do not wipe earlier results |
| 17 | one branch | a decision I can test alone |
| 18 | a loop with two limits | files the map names get read |
| 19 | the state on disk | a killed scan can be continued |
| 20 | a question for a person | nothing is written before a yes |

Until today my MCP server used none of it. It still ran the three calls. Now it runs the same graph as the command line.

## Deleting the old script, keeping what it proved

On Day 15 I kept both versions, with a test that they send the model the same requests. If I delete the old version, that test has nothing to compare with.

What it proved still matters: when there is nothing to go back for, the graph adds nothing and changes nothing. So the three calls moved into the test:

```python
def three_calls(repo: pathlib.Path, max_turns: int) -> RepoMap:
    """The scan as it was before the graph: three calls, one inside the other."""
    tools.set_sandbox(repo)
    return mapper.synthesise(
        repo.name, mapper.evidence(agent.explore(mapper.TASK, max_turns=max_turns))
    )
```

They use the same helpers as the graph. The test compares every request, as before. The old command is gone, and the claim is still checked.

## The server may ask, and may not answer

An MCP call is over when it returns. That fits, because my question waits in a file. `map_repo` returns the waiting map. Call it again, and it returns the same map, with no request to the model.

My plan had a second tool, `approve_map`. I left it out. The one who calls an MCP tool is usually a model. With that tool, the model that asked for a map could also accept it, and the person would be out of the loop again.

So the reply says that the server cannot approve, and names the command that shows the map in a terminal. A test puts approving words into the arguments of every tool, and checks that the map is still waiting.

This is not a lock. An agent that can run commands on your machine can run that one too. The server does not offer it. It cannot prevent it.

Everything the server had before is still there: one scan at a time, the folder put back afterwards, only allowed folders, the question about the commit. Those tests still pass.

## The graph against the old script

I planned two runs, one of each, on click, with the same free model and the same settings. I checked every symbol against click's source with a program.

| | Graph, through the server | Old script |
|---|---|---|
| Requests | 16 | 16 |
| Tokens in | 444,468 | 406,384 |
| Model time | 112 s | 142 s |
| Symbols | 21 | 26 |
| Name exists in that file | 21 | 26 |
| Line number right | 20 | 20 |
| Symbols in files it never opened | 0 | 4 |
| Then | stopped and asked | wrote the file |

I count a leading `click.` in a name as fine, because users write it so. The eval on Day 25 uses the same rule.

There is no clear winner. All names are right in both. The graph's map has one wrong line, and the script's has six. But on the score that I built on Day 25, the script is ahead, 0.91 against 0.83, because its map has more of the names that are used most. That fits: the graph's first map left nothing open, so it did not go back, and then it sends the same requests as the script. The differences come from the model.

The last two rows are the week. Four of the six wrong lines are symbols with line 0, from files the script never opened. It put them on disk, and nothing noticed. The graph checks for exactly that. It would have gone back for those files.

## What the numbers cannot show

I have nine finished maps of click from this week. [The full table](https://github.com/Harshavardhan17/cartographer/blob/main/docs/week-three.md) has them all. In all nine, every name exists in its file. Between none and six lines are wrong. I see no trend.

- One run each does not show which one is better.
- I checked names and lines. I did not check whether the claims are true or what is missing.
- The days differ in limits, prompts and code.
- It is one library.

It also cost something: 26 more packages, and two files with 434 lines where there was one with 124.

So this is what I can say after three weeks. The agent is harder to break, and it asks before it writes. I cannot say that its maps are good. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-21.md) explain every line.

## What I'd do

1. **Delete the old version**, and move what its test proved.
2. **Run the old version once more first**, with the same settings, and keep the numbers.
3. **Ask who will call each tool.** If it may be a model, do not give it the approval.
4. **Say what your barrier does not stop.**
5. **Print the rows that do not help you**, too.

---

*If this was useful, a clap helps other people find it. What I want to hear: which framework did you add, and what did you measure before and after?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
