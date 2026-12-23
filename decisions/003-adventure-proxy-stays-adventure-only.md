# ADR-003: The adventure proxy stays adventure-only; the pattern is copied, not the code

- **Status:** Accepted (2026-12-23)

## Context

`khe-ai-adventure`'s proxy was the estate's first AI backend. It holds the
provider key and the game's rooms, and guards the one use of a model: the page
sends short texts, never a prompt, each text is screened before other players
see it, and there are limits per address and a daily spend cap
([khe-ai-adventure's decision 0007](https://github.com/khelias/khe-ai-adventure/blob/main/docs/decisions/0007-the-server-holds-the-room.md),
[0008](https://github.com/khelias/khe-ai-adventure/blob/main/docs/decisions/0008-the-judge-is-claude-sonnet.md)).

Other repos want AI too: hints or authoring assist in `khe-study`, and the
stories service, which turns a child's recorded idea into text. They need the
proxy's guards, not its game. The question is whether the proxy
becomes a shared AI spine:

- (a) extract a shared AI repo that the apps consume;
- (b) copy the pattern, not the code;
- (c) no AI outside the game;
- (d) share a service, not code: one model gateway on the homelab behind a
  versioned HTTP contract, holding provider keys, a local model and per-app
  cost accounting, while each app keeps its own guards and schemas.

## Decision

(b): the proxy stays inside `khe-ai-adventure` and serves only the game. An
app that adds AI output copies the guard pattern into its own backend, with
its own schemas, keys and limits. No shared AI library and no shared AI
service for now. The stories service follows this: one transcription call,
with its own key and limits, which is too little to share a gateway for.

**Revisit** as (b) plus (d) when a second app generates text for its users or a
local model passes the game's benchmark for Estonian output quality, whichever
comes first.

## Alternatives considered

- (a) **Shared repo:** rejected; one library ties the apps' release cycles
  together, which [ADR-014](014-shared-ui-packages.md) allows only for a
  versioned UI package that each app pins.
- (c) **No AI outside the game:** not chosen; AI output in the other apps is
  wanted, and (b) allows it without coupling.
- (d) **Shared model gateway:** deferred to the revisit trigger above. A
  service with a versioned contract couples deploys far less than a library,
  so it is the likely next step, not a rejected one. Today there is no local
  model to share.

## Consequences

- A second AI backend repeats the guard work. What can be shared without
  coupling is shared as documents instead: the eval rubric, the judge prompt
  and the golden set.
- A study feature with AI output does not have to wait for an extraction.
- Cost control and per-app cost accounting stay inside each app until (d)
  exists.
