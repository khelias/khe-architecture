# ADR-023: The agent pushes and merges its own work where its session allows

- **Status:** Accepted (2026-12-29)
- **Supersedes:** [ADR-020](020-agent-work-through-pull-requests.md)
- **Related:** [ADR-007](007-automated-writers.md), [ADR-008](008-container-images.md), [ADR-014](014-shared-ui-packages.md), [ADR-027](027-attended-and-unattended-agent-tiers.md), [ADR-037](037-childrens-stories-are-made-by-an-unattended-job.md) (a job that commits stories with nobody in the session)

## Context

- `khelias` is a personal GitHub account on the Free plan with one
  collaborator, its owner, as admin. Rulesets, required checks and
  auto-merge exist only for its public repos.
- Before this, the agent committed and a person pushed, because its session
  could not. That became one copy-pasted block per change, run unread: the
  look it was meant to give had stopped, and every change waited for it.
- The agent now also runs in a session that may push, use `gh` and reach
  the homelab VM over ssh, without the other session's guardrails.
- The agent runs in more than one harness: Claude Code, and on the laptop
  also Antigravity, whose hooks call the same gate through an adapter.
- The workspace commit gate loads in every session from the shared project
  settings and already runs each repo's check, the personal-data scan and
  the review requirement, so it is where an envelope for the agent's pushes
  can be enforced rather than only stated in prose.
- Branch rules do not cover the other route onto the home network: a fork
  PR to a public repo with a self-hosted runner can edit a workflow to
  target that runner.

## Decision

1. **Every public repo blocks deletion and non-fast-forward pushes on its
   default branch**, with no bypass. The settings are in
   [`ESTATE.md` "Adding a repo"](https://github.com/khelias/khe-architecture/blob/main/ESTATE.md#adding-a-repo).
2. **A repo whose push to `main` deploys also requires its CI check.**
   Admins are not bound by it, so an emergency push stays possible (khe-stories
   is stricter and binds them). A private repo (point 4) deploys only after its
   check.
3. **The agent pushes, opens pull requests and turns on auto-merge itself
   where its session allows it; where it does not, it hands the same
   commands to a person.** A public repo on the pull request route takes
   agent work to `main` through a pull request that merges only when its
   CI check and the personal-data scan pass, with no review, and with a
   merge commit so the shas the working notes cite survive. Other repos
   commit to `main` and push, release tags included (amended 2026-12-22).
   The routes and what stays with a person (a push that waits for their look,
   a workflow change that widens access, secrets, destructive commands) are in the
   [workspace `AGENTS.md`](https://github.com/khelias/khe-workspace/blob/main/AGENTS.md),
   the gate's push refusals, the envelope this decision relies on, in its
   [commit gate rules](https://github.com/khelias/khe-workspace/blob/main/docs/commit-gate.md).
   On the homelab VM the agent is a user without sudo or the docker group
   whose key runs only the fixed commands of a root-owned [dispatcher](https://github.com/khelias/khe-homelab/blob/main/docs/service-choices.md)
   a person installs (amended 2026-12-05), and one of its commands runs a job
   from `main` inside the reach it fixes (2026-12-21). The way back is a
   revert commit pushed the same way. The agent is Claude Code or, on the
   laptop, also Antigravity, each pushing only through the workspace gate; a
   harness that cannot load it does not commit or push (ADR-027).
4. **Private repos stay without branch rules.** What protects them is access
   (one collaborator) and backup. GitHub Pro is not bought for this.
5. **Every repo with a self-hosted runner requires approval of fork PR runs
   from all external contributors**, and a run is approved only after
   reading its workflow diff. Private repos need no such setting, because
   only collaborators can fork them.

Under ADR-007 the agent Acts where its session may push, else Proposes.

## Alternatives considered

- **Keep the person's push, or wait for a month of delivery data first.**
  The look before the push had already stopped being a look.
- **Rely on the session's permission rules alone.** Those live per machine
  and per instance; the gate is shared, versioned and runs in every session.
- **Required review, or checks that bind admins.** Protect against nobody
  with one collaborator, and block an emergency push.

## Consequences

- A change can reach `main` and deploy with no person in the loop, behind
  the gate and, on the pull request route, CI. A fix is a new commit.
- The CI scan runs after the branch is public, so it guards `main` and the
  deploy, not exposure; the local gate stays the guard against publishing
  personal data at all.
- A pull request can weaken its own required job, so a workflow diff takes a
  security review first, and a person when it widens access (2026-12-22).
- Root work on the homelab VM goes through a deploy, a pre-written workflow,
  a dispatcher job or a person; deploys and jobs are in git and logged.
- The gate matches the command line: a push inside a script or an alias is
  not seen; branch rules (point 1) still stop a force push or a deletion,
  short of a settings change. CI's rules lag until a repo moves its scan pin.
- The account is the single point of failure: whoever holds it can run code
  on the home network through any runner. It has two-factor authentication.
- The factory pushes with nobody in the session, under limits of its own ([ADR-059](059-the-factory-finishes-ready-cards-on-agent-vm.md)).
  Revisit if a second collaborator joins, or the repos move to an organisation.
