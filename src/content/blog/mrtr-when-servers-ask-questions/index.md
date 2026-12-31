---
title: "Day 12: How an MCP server asks you a question now that it cannot call you"
description: "The map I reviewed on Day 07 does not say which commit it describes."
pubDate: 2026-12-31
heroImage: ./cover-day-12.png
day: "12"
order: 13
---
*The map I reviewed on Day 07 does not say which commit it describes. I wrote the commit into the review by hand. Compare that map with one made next month, and nothing in either file tells you whether the code changed or the agent did.*

*The fix is to record the commit, which raises the question of who picks it. `HEAD` is a poor default when the working tree has uncommitted changes, because then the map describes a state nobody can check out again. A person should choose, and to choose they have to be told.*

*So the server has to ask. And it cannot call the client to do it. As of the 2026-07-28 revision, the spec says, the previous pattern of server-initiated requests "is no longer supported".*

*What "asking" means instead is worth knowing well beyond this protocol.*

---

## The Short Version

**Code for this day:** [cartographer at day-12](https://github.com/Harshavardhan17/cartographer/tree/day-12)

- **A server cannot call a client.** `elicitation/create`, `sampling/createMessage` and `roots/list` now travel through Multi Round-Trip Requests (MRTR).
- **A question is a result, not a pause.** The server returns `resultType: "input_required"`, the request ends, and the client retries the *original* request carrying `inputResponses`.
- **The JSON-RPC `id` MUST differ between the initial request and the retry.** Two independent requests, not one resumed.
- **A server MUST NOT assume the retry ever arrives.** Anything kept in memory waiting for it can leak.
- **`requestState` comes back as attacker-controlled input.** Sign it whenever it influences what you do, with the expiry and the originating request *inside* the signed part.

---

## What a server used to do, and cannot

Under the old model this was a nested call: mid-execution the tool sent the client an `elicitation/create` request, got the answer, and carried on. One operation, suspended in the middle.

That is gone. So the tool has to return, which leads to the obvious version:

```python
import secrets

PENDING: dict[str, str] = {}

def pending_question(root: str) -> str:
    token = secrets.token_urlsafe(8)
    PENDING[token] = root
    return f"which revision of {root}? call again with commit set, and token={token}"

def resolve_pending(token: str) -> str:
    return PENDING.pop(token)  # Broken. Four different ways.
```

Keep the context on the server, hand out a key, look it up on the way back.

**Restart the process and every outstanding question is unanswerable.**

**Run two replicas and the retry lands on the one that never asked.** `Mcp-Session-Id` is gone from Streamable HTTP and nothing is left to make routing sticky.

**The dict only shrinks when a client comes back**, and servers **MUST NOT** assume clients retry at all. Unclaimed entries are a slow leak.

**The token is a bearer capability with no expiry and no binding**, good for whatever the server filed under it for as long as the process lives.

## Put the state in the answer, and sign it

The protocol's answer is to keep nothing. The server returns an `InputRequiredResult`: an `inputRequests` map describing what it needs, and a `requestState` string meaningful to nobody but the server. At least one of the two must be present.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "input_required",
    "inputRequests": {
      "which_revision": {
        "method": "elicitation/create",
        "params": {
          "mode": "form",
          "message": "Which revision should be mapped?",
          "requestedSchema": {
            "type": "object",
            "properties": { "commit": { "type": "string" } },
            "required": ["commit"]
          }
        }
      }
    },
    "requestState": "v1.T8IASCN2sU4XxwK4MNJi..."
  }
}
```

The client collects the answers, then sends `tools/call` — same name, same arguments — with `inputResponses` keyed by the same identifiers and the `requestState` echoed back byte for byte. Under a **different** JSON-RPC id, which is a `MUST`: two independent requests that share a handle.

Clients are forbidden from inspecting or modifying `requestState`, but forbidden is not prevented. Servers **MUST** treat it as attacker-controlled input, and where it influences access or logic they **MUST** protect its integrity and reject what fails.

## Which layer I used, and why

That JSON is real: SDK 2.4.1 sent it from a small test tool, shortened here. With a scripted answer in place of a person, the full round trip worked in process and over stdio.

cartographer does not use it yet. A server must not send a question type the client has not said it supports, so that version still needs a fallback for clients that cannot show a form. I built the fallback. `map_repo` returns the question as ordinary text, and takes the answer and the sealed state back as ordinary arguments, `commit` and `request_state`. The spec describes such handles in its guidance on stateful tools.

The cost is real: a text result can only ask the *model* to ask you. The model could answer for you. A form shown by the client is the stronger version.

The signing is the same idea either way. It lives in a new file, `src/cartographer/mrtr.py`: `seal` signs the note, `unseal` verifies it, `input_required` formats the question. (The SDK seals its own `requestState` for you.)

```python
def seal(payload: dict[str, object], *, request: str, now: float | None = None) -> str:
    issued = time.time() if now is None else now
    body = json.dumps(
        {"payload": payload, "request": request, "expires": issued + TTL_SECONDS},
        sort_keys=True,
        separators=(",", ":"),
    ).encode()
    signature = hmac.new(secret(), body, hashlib.sha256).digest()
    return base64.urlsafe_b64encode(signature + body).decode()
```

It wraps the payload in an envelope with the request digest and an expiry, computes an HMAC-SHA256 (a keyed checksum) over those bytes with a key only the server holds, and base64-encodes the two into one string. It is signed, not secret: anyone can decode and read it.

Note what is *inside* the signed body. The spec recommends three things go there and get verified on receipt: the authenticated principal, a short expiry, and an identifier for the originating request — "the method name and a digest of its salient parameters". Put the expiry beside the blob instead and the client can rewrite it. There is no principal here: one local user, no login.

`sort_keys=True` is the quiet one. Without it a request digest depends on the order a dictionary happened to be built in, and a retry that is identical in every way that matters fails for no reason a log will explain.

## Four rejections, in order

```python
def unseal(state: str, *, request: str, now: float | None = None) -> dict[str, object]:
    if not state:
        raise StateError(
            "this call answered the question without echoing request_state, so the "
            "answer cannot be trusted; call again with an empty request_state to start over"
        )
    try:
        raw = base64.urlsafe_b64decode(state)
    except ValueError:
        raise StateError("request state is not decodable and was rejected") from None
    signature, body = raw[:SIGNATURE_BYTES], raw[SIGNATURE_BYTES:]
    expected = hmac.new(secret(), body, hashlib.sha256).digest()
    if not hmac.compare_digest(signature, expected):
        raise StateError("request state failed its signature check and was rejected")
    envelope = json.loads(body)
    if envelope["request"] != request:
        raise StateError(
            "request state was issued for a different request; call again with an "
            "empty request_state to start over"
        )
    if (time.time() if now is None else now) > envelope["expires"]:
        raise StateError("request state expired; call again with an empty request_state")
    payload: dict[str, object] = envelope["payload"]
    return payload
```

The signature is verified before anything parses the body, so `json.loads` never sees bytes the server did not produce. `hmac.compare_digest` rather than `==`, because a signature check is where a timing side channel is worth caring about. Most messages also say how to start over, because the reader is a model.

On stdio one process *is* the server, so a random key made at import needs no configuration. I restarted the server between the question and the answer, and the old state was refused. An environment variable overrides the key, for the day two copies have to verify each other's state.

Then the question of where to keep it at all:

| | In memory on the server | A row in a database | A signed blob in `requestState` |
|---|---|---|---|
| **Survives a restart or a second replica** | no | yes | yes |
| **Infrastructure you operate** | none | a table, a TTL sweep, a migration | none |
| **What an attacker gets to try** | guessing a token | guessing a row id | replaying inside the TTL |
| **Right when** | one local process, and losing it is fine | the state is large, or must be single-use | the state is small and re-derivable |

The third column does not stop a replay inside the window. Mapping a commit twice costs money, not correctness, so that is enough here. A one-time code needs a different answer.

## What the sealed payload is actually for

The request digest already binds the retry, so why carry a payload at all?

```python
def mapped(target: pathlib.Path, budget: int, request: str, commit: str, request_state: str) -> str:
    if not (target / ".git").exists():
        raise revisions.RevisionError(
            f"{target} is not a git checkout. cartographer pins every map to a commit, "
            f"so it maps git repositories only."
        )
    head = revisions.commit_for(target, "HEAD")
    if not commit:
        return mrtr.input_required(
            f"which revision of {target.name} should be mapped",
            revisions.candidates(target, head),
            mrtr.seal({"head": head}, request=request),
        )
    if mrtr.unseal(request_state, request=request)["head"] != head:
        raise mrtr.StateError(
            f"HEAD is now {head[:12]}, which is not what those revisions were listed "
            f"from; call again with an empty request_state"
        )
    sha = revisions.commit_for(target, commit)
    if sha != head:
        raise revisions.RevisionError(
            f"{commit} is {sha[:12]}, but the files on disk are HEAD {head[:12]}; "
            f"check that revision out first, or answer HEAD"
        )
    label = f"{sha} plus uncommitted changes" if revisions.dirty(target) else sha
    return rendered_map(target, budget, label)
```

Its git calls live in a second new file, `src/cartographer/revisions.py`. With an empty `commit` the function returns the question and a seal over `{"head": head}`, and the request is over. On the retry it unseals, compares HEAD with now, resolves the answer, refuses a revision the disk is not on, and maps.

I ran it against click over stdio. A script gave the answers, and a stand-in replaced the mapper, so no model was called:

```text
ask                   -> input required: which revision of click should be mapped
answer HEAD           -> Mapped from .../click at 8b19813f2bfca99f1018a587a8cf54fc959f2e5d
one character changed -> request state failed its signature check and was rejected
no state              -> this call answered the question without echoing request_state...
different turn budget -> request state was issued for a different request...
answer HEAD~1         -> HEAD~1 is 2c8cd3ac958a, but the files on disk are HEAD 8b19813f2bfc...
```

The options a person chose from were a snapshot. If someone commits between being asked and answering, then "HEAD" no longer means what it meant when the list was printed. The tests run real git in a throwaway repository. [Today's dev notes](https://github.com/Harshavardhan17/cartographer/blob/main/docs/devnotes/day-12.md) explain every line.

`requestState` is not a session smuggled through the client. It is the server's own note to itself about the world at the moment it asked, and it has to be signed because it travels through hands that can write.

## What I'd do

1. **Treat a question as a result.** Return, and be re-entered. If your server is "waiting", it is the old design.
2. **Put the request identity in the signed payload**, digested from the method plus sorted arguments — and digest the *clamped* values, so your own validation does not invalidate state.
3. **Bind a short expiry inside the seal.**
4. **Verify integrity before parsing**, with `compare_digest`.
5. **Mint the key per process by default**, with a shared one from the environment for the day there are two of you.
6. **Write the test where the world moves between the question and the answer.**

---

*If this was useful, a clap helps other people find it. I want the opposite case: where have you seen state pushed out to the client and regretted it?*

---

*All views in this post are my own. The scenarios are illustrative composites, and code examples are not drawn from any specific codebase.*
