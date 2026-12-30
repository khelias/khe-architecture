# ADR-059: The factory finishes ready cards on agent-vm and publishes them

- **Status:** Accepted (2026-12-30)
- **Supersedes:** [ADR-058](058-the-night-agent-opens-pull-requests-for-labelled-cards.md)
- **Related:** [ADR-007](007-automated-writers.md) (its envelope and fallback), [ADR-023](023-agent-pushes-where-its-session-allows.md) (how a change reaches main), [ADR-027](027-attended-and-unattended-agent-tiers.md) (the tiers this is an exception to), [ADR-057](057-work-state-lives-on-cards-in-one-private-repo.md) (the cards it takes)

## Context

We want small, ready work to be finished without us. The first answer, the
night agent, ran on GitHub's machines and could only open pull requests: each
card took a label, a look and a merge from us, more than telling a session to
do it. The same day one normal session took a card from the queue to the live
page alone.

ADR-027 kept unattended work off agent-vm because its user has sudo, so no
boundary inside the VM held, and because the VM reaches the house and the
homelab. Both are properties of a session there, not of every process: the
operating system can start one with less.

What an unattended session reads is the other half of the risk. The factory's
task is a card only we and our own sessions write, not an issue, a comment or a
web page.

## Decision

1. **At night unattended sessions on agent-vm take the cards marked as an
   agent's own, one session a card and one after another, and finish them: each
   builds, has it reviewed, commits through the workspace's gate, publishes and
   closes the card.** We label, review and merge nothing. The night ends when no
   card fits, when two sessions in a row died, or at a set number of cards or
   cost.
2. **What a person would see, hear or read differently waits for us,** as a pull
   request that does not merge itself, a few at a time and never two of the same
   page or game. Money, prints, deletions of data, secrets, workflows and major
   versions are not its work.
3. **The operating system holds it, not Claude's sandbox or its prompt,** because
   the gate runs a repo's check outside that sandbox. It is a user of its own
   with its own copies of the repos: no sudo, no sight of our home folder and
   its keys or of other processes, no route to the home network, and the
   workspace's rules, hooks and tools are not its to write. A person installs
   its set-up.
4. **Its GitHub token is its own and covers chosen repos:** code, pull requests
   and cards, never workflows, secrets or settings, and never the workspace,
   whose rules hold it, or the homelab, where a push runs on the server.
5. **It uses no connector, no web and no tool that reaches the house, the
   printer or the homelab.** Those change only through what it pushes and the
   deploy that follows, as for any other change.
6. **It never skips a part of the gate,** and it reverts its own change when that
   broke a check or a deploy.
7. **We can stop it from the phone,** also in the middle of a night, before its
   next push.

What it runs, its limits and how to switch it off are in the
[agent-vm runbook](https://github.com/khelias/khe-homelab/blob/main/infrastructure/agent-vm.md#the-factory).

## Alternatives considered

- **Keep the night agent and let it merge.** Its two identities, its patch check
  and its public logs exist because it runs where strangers can look; it would
  still lack the gate, the review agents and the private repos.
- **A second VM.** A cleaner wall than a restricted process, but one more machine
  to keep, on a host with no memory to spare.
- **The laptop's scheduler.** Nothing to set up, but only when the laptop is awake.
- **Cloud scheduled tasks.** They push as the account's owner, past the branch
  rules.

## Consequences

- A wrong change can go live at night with nobody watching, in our apps and in
  the house's automation too. The gate, the review, CI and the revert are
  what stand before it.
- A model holds a write token while it runs, which ADR-027 point 4 forbids to
  the other unattended jobs. A misled run could push bad code or send its two
  keys and our private notes out; it could not change a workflow or reach the
  house.
- What it writes in a repo is later run by our own sessions, which have more
  rights than it had.
- It commits under our name, so only the card and the VM's log tell its work
  from ours.
- It is as good as the queue: a card marked as an agent's own that is not costs
  a session. It hands such cards back, and a short queue ends the night early.
- Several changes can go live in one night, so a mistake the checks miss may have
  others built on it by morning. Each is still a commit of its own to revert.
- Revisit if it finishes fewer than three cards in seven nights that had one
  ready, or if it is to read text that strangers write.
