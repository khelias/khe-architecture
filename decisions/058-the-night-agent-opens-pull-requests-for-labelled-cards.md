# ADR-058: The night agent opens pull requests for the cards we label, and merges none

- **Status:** Accepted (2026-12-29)
- **Related:** [ADR-007](007-automated-writers.md) (its envelope and fallback), [ADR-023](023-agent-pushes-where-its-session-allows.md) (who may push), [ADR-027](027-attended-and-unattended-agent-tiers.md) (the unattended tier this is the next stage of), [ADR-057](057-work-state-lives-on-cards-in-one-private-repo.md) (the cards it takes)

## Context

Small, well described work waits for an evening when somebody has time to
start a session. The night has hours when no session competes for the
subscription. ADR-027 names the next stage of its unattended tier: a builder
that opens a pull request for work we label, behind required checks and our
merge.

Through 2026, instructions hidden in issue titles, bodies and comments have
turned coding agents in CI against their owners at every vendor. What held was
a model that can only read, holds no secret worth taking, and whose every
write another job checks.

The cards are private and the repos that run and receive the work are public,
so a card's text can leak as well as mislead.

## Decision

1. **An unattended job may push a branch and open a pull request, never merge.**
   It runs once a night for at most a few cards. The merge is ours, after the
   repo's required checks.
2. **It lives in khe-workspace, and what enforces its rules lies in that repo's
   workflow folder.** The identity that opens the pull requests has no
   right to change workflows, and a person pushes every change to the job, so
   neither the job nor a session can loosen its own limits.
3. **The jobs with a model hold only the subscription token.** One makes the
   change, a second on a machine of its own reviews it. Three environments,
   each usable from `main` alone, keep the keys apart: the model's, those of the
   identity that writes code, and those of the one that writes cards. No job
   holds two of them. The model leaves a patch and a text; a job with no model
   checks both (size, file kinds, protected files, secrets, personal data) and
   makes the commit without running anything the model wrote.
4. **Two identities, so that no key both writes code and opens the private
   repo.** One writes contents and pull requests in public repos whose `main`
   has required checks, never in this repo or khe-workspace, nor in a private one
   before outbound traffic is held to a list. The
   other writes issues in khe-meta and can read no file there.
5. **A card is work when we gave it the night label and nobody has changed it
   since.** A job with no model reads that from GitHub's own event history, and
   again before it writes. Only the card's section marked public leaves the
   private repo; its number and the rule that refused it are public too, which we
   accept, and a pull request does not name it. No agent gives the label.
6. **No change merges itself, whatever its class.** Should that be asked again:
   nothing that a self-hosted runner deploys, no source of the public site, no
   instruction or runbook file, and a named way back come first.

Which repos, cards and checks, and how to switch it off, are in its
[guide](https://github.com/khelias/khe-workspace/blob/main/docs/night-agent.md).

## Alternatives considered

- **Cloud scheduled tasks.** They push as the account's owner, past the branch
  rules that would hold a separate identity.
- **The vendor's own GitHub App.** It may change workflows, so it could rewrite
  the job that limits it.
- **A caller workflow in each repo.** The keys and the rules would be copied to
  every repo the job writes to.
- **The plan's API credits** (ADR-027 point 8). They do not cover Claude Code,
  and a client of our own would have to edit and test code as well as it does.
- **GitHub Agentic Workflows.** The same split into a reading job and a writing
  one, maintained by GitHub and with a firewall on outbound traffic, but it runs
  Claude Code on a paid API key only. The firewall is the reason to look again
  if a job reads less trusted text (ADR-027 point 5).

## Consequences

- A pull request can be wrong and pass its checks: they see no look, sound or
  touch, so such cards do not get the label.
- The scan finds patterns, not names or street addresses. What the public
  section says rests on our reading it before we label the card.
- Agents and we share one account, so a session that gave a card the label
  could not be told from us; only a rule forbids it.
- The model's outbound traffic is open but for its shell, so an injected run
  could send the subscription token out; accepted as in ADR-027 point 5.
- The commits carry the App's name and no agent trailer, and the nights spend
  from the subscription's limits.
- Whoever got the code identity's key could merge a change whose checks are
  green, the residual risk ADR-008 accepts for its own such identities.
- A taken card shows as running with no machine named, and the job commits
  outside the workspace's gate; its own checks stand in for it.
- Revisit if the pull requests are mostly closed unmerged.
