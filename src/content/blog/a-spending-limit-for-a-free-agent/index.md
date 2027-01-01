---
title: "Day 27: My agent is free. I built a spending limit anyway"
description: "Since week one, my agent ends each run with a line like $0.0000."
pubDate: 2027-01-01
heroImage: ./cover-day-27.png
day: "27"
order: 28
---
*Since week one, my agent ends each run with a line like `$0.0000`. I never looked at how it knows.*

*It did not know. It multiplied the tokens by a price from a setting, and the setting was zero if nobody filled it in. With the most expensive model in the world, it would have printed the same line.*

*All my runs so far used a free model, so nothing happened. But one wrong setting would have been enough. So I built a limit before I need one. While I was at it, I tried a second free model. It refused my first request.*

---

## The Short Version

**Code for this day:** [cartographer at day-27](https://github.com/Harshavardhan17/cartographer/tree/day-27)

- **Free is the default, and paid must be asked for twice:** you name the model, and you set a limit.
- **A price of zero does not mean free.** Neither does a price of minus one.
- **An unknown price is a paid price.**
- **Check the limit before the request.** After it, you have a receipt.
- **A free scan is not a small scan.** At list price, my scans of one library go from 2 to 44 cents.
- **I have no result about cheaper models.** The one I tried said no, and my code threw the reason away.

---

## The meter that always said zero

The old meter was this:

```python
billed = (
    self.input_tokens * self.input_per_million
    + self.output_tokens * self.output_per_million
)
```

Both prices came from settings, and both were zero by default. The answer of the provider has a field for the cost. I had not read it. Now the meter adds up what the answers say, for each model.

That is the counting. It tells me what I spent. It does not stop me.

## What does free mean?

So which models may my agent use without asking? I thought that was easy: the ones that cost nothing. Then I read OpenRouter's public price list.

- **Four models had a price of zero and are not marked as free.** Three of them make music, and I do not know how they are billed.
- **Nine had a price of minus one.** Most of them are routers. They choose a model for you, so nobody can tell the price before. If I had written `price <= 0`, my code would have called them free.

So free needs two things, the name and the price:

```python
def is_free(model: str, prices: Mapping[str, Any]) -> bool:
    """Its name says so, and the saved list does not say otherwise."""
    if not model.endswith(FREE):
        return False
    return model not in prices or known_price(prices[model]) == Price(0.0, 0.0)
```

Everything else is paid. A missing price, a price below zero, or a price that is not a number is not "probably free". It is unknown, and unknown is refused.

## Before the request, not after it

A paid model needs a limit in dollars. And the limit must work before the request goes out:

```python
def reserve(self, model: str, payload: Mapping[str, Any]) -> float:
    """Refuse the request, or set aside the most it can cost."""
    prices = price_list()
    if is_free(model, prices):
        return 0.0
    limit = cost_limit()
    if not limit:
        raise SpendingError(
            f"{model or 'a request without a model'} is not a free model, and no cost limit is "
            f"set. Set {LIMIT_VARIABLE} in US dollars, or use a model that ends in {FREE}"
        )
    price = known_price(prices.get(model, {}))
    if price is None:
        raise SpendingError(
            f"the price of {model} is not known, so it cannot be kept under the limit. "
            f"Run python -m cartographer.spending to save the price list"
        )
    most = price.of(len(json.dumps(payload).encode()), int(payload["max_tokens"]))
    with self.lock:
        if self.spent + most > limit:
            raise SpendingError(
                f"this request to {model} could cost up to ${most:.4f}. ${self.spent:.4f} of the "
                f"${limit:.2f} limit is used, so it was not sent"
            )
        self.spent += most
    return most
```

It takes the worst case: one token for each byte I send, and the longest reply I allow. That is much too high, on purpose. When the answer comes back with a cost, the real number replaces it. If no answer comes, the high number stays, because I may have to pay for it.

An empty limit is no limit, and no limit means no paid model. The same goes for zero, for a negative number, and for "inf". I test all of them, for six kinds of models.

**One hole was already there.** If the setting for the model was empty, my code sent an empty name. The documentation of OpenRouter says that a request without a model uses the default of your account. That may be a paid one. I did not test what an empty name does. Now an empty setting means the free model, by name.

## The second model said no

Exploring is most of the work. In today's scan it used 523,824 of the 595,344 input tokens. The map needed one request.

So another model could explore, and mine could write the map. I made that a setting, and planned two scans: one with my model, and one with a second free model for exploring. I chose the second by a rule, and not by trying: free, from another company, able to use tools, large enough, and the newest of those.

**The second model refused the first request.** Status 400, after 0.1 seconds. That was the end of the scan, and I did not try again.

I cannot tell you for sure why. My code kept the number and dropped the text of the answer. But the public list says that this model must reason, and my agent always sends "reasoning off". The documentation says that such a model rejects that. I could have read this before the run.

Now the text of a refusal is kept, and a command warns about such a model before the scan.

So I have no comparison. I cannot say that a cheaper model for exploring saves anything, or that the map gets worse. Six of the 14 free models on the list have the same condition, by the way.

## What free scans would cost

**This is arithmetic, not a bill.** I took the real token counts of my free scans, and the list price of the paid version of the same model on 31 December 2026: $0.15 for a million tokens in, $0.47 for a million out.

| Scan of click | Requests | Tokens in | Tokens out | At list price |
|---|---|---|---|---|
| Day 23 | 11 | 133,493 | 7,266 | $0.02 |
| Day 16 | 16 | 423,238 | 9,052 | $0.07 |
| Day 22, no memory | 22 | 533,882 | 13,174 | $0.09 |
| Day 27 | 16 | 595,344 | 7,706 | $0.09 |
| Day 24, one agent, 24 turns | 20 | 1,929,192 | 41,145 | $0.31 |
| Day 20 | 20 | 2,836,001 | 35,257 | $0.44 |

The same library, and the largest is almost twenty times the smallest. I did not notice while it was free. A free model hides exactly the number that I would look at first if I paid.

The paid version could use more tokens or fewer. I have not run it.

## What this does not protect

- **The limit has never stopped a real bill.** No paid model ran in this project. It is tested offline, with a scripted provider.
- **It is a limit for one process.** Two scans at once have two limits.
- **The price list on my disk can be old.**

So the last guard is not in my code. It is a limit on the key itself, on the site of the provider. Set that one first.

[All rules and numbers](https://github.com/Harshavardhan17/cartographer/blob/main/docs/cost.md) are in the repository, and [today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-27.md) explain the code.

## What I'd do

1. **Set a limit on the key,** at the provider.
2. **Make free the default,** and let a paid model need two settings.
3. **Treat unknown as paid.**
4. **Count a request before you send it.**
5. **Read what the list says about a model** before you plan a run with it.
6. **Keep the text of every refusal.**

---

*If this was useful, a clap helps other people find it. What I want to hear: what stops your agent from spending money while you sleep?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
