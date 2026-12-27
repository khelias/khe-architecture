# ADR-057: The state of all work lives on cards in one private repo, and plans only say how

- **Status:** Accepted (2026-12-27)
- **Related:** [ADR-001](001-repo-per-product.md) (many repos, so no one repo's list shows everything), [ADR-012](012-estate-architecture-is-public.md) (the private half of the cross-repo layer), [ADR-023](023-agent-pushes-where-its-session-allows.md) (agents change the repos on their own), [ADR-027](027-attended-and-unattended-agent-tiers.md) (an agent that starts by itself takes labelled issues)

## Context

One person and several AI coding agents work on about twenty repos. What was
open stood in the headers of some hundred plan files, in a shared roadmap, in
each repo's own roadmap and in the closing words of agent sessions. Nobody saw
all of it. A sixth of the plans that read as open were finished, dropped or
replaced, because the person who did the work had no reason to go back to a
header.

A board had been tried a month earlier. Its cards were a copy of the plan
files, and the copy was out of date the same day. The lesson is about copies,
not about boards: a fact kept in two places is wrong in one of them.

Agents make this sharper. Several run at once, each starts with no memory of
the others, and one that reads an old list does finished work again.

## Decision

1. **Every piece of work is one card, a GitHub issue in the private repo
   khe-meta.** It says what is wanted, whose turn it is and what it waits for.
   Work in every repo is there, whatever that repo's visibility, because the
   list also holds the house, money and the family.
2. **A card is state, a plan is how.** A plan file keeps the approach, its
   reasons and, once finished, its outcome. It says nothing that changes while
   the work goes on. A plan done in parts at different times has a card for
   each part. Small work has a card and no plan.
3. **The state is one label, the assignee and the issue's own "blocked by".**
   An issue assigned to the owner waits for them. Work with nothing to do
   before a certain day is paused with that day on the card, and comes back to
   whoever's turn it was when the day comes. There is no project board
   beside the issues, since its status field would be a second state.
   Every card has one form, so the owner finds the same thing in the same
   place on a phone and an agent gets a clear end: the next thing to do, why,
   the owner's steps, the agent's steps, when it is finished and where it
   stands. What only an agent needs is folded under that.
4. **An agent cannot commit code without a running card for that repo.** The
   workspace's commit gate asks GitHub
   ([commit gate](https://github.com/khelias/khe-workspace/blob/main/docs/commit-gate.md)),
   so the card is moved because the work cannot go on otherwise, not because
   an instruction says so.
5. **Public repos keep the issues that arise there,** a stranger's report or a
   bot's dashboard. What we decide to do about one gets a card.
6. **We revisit the labels** when GitHub's phone app shows an issue's own
   status, which would then hold the state.

## Alternatives considered

- **State in the plan files' headers.** One fact, one place, and it works
  offline, but nothing outside a session checks or shows it, and work without
  a plan has no home. This is what we had.
- **Issues in each repo.** A pull request would close its issue by itself, but
  most repos are public, work across repos would be split, and no list would
  show everything.
- **Linear.** The better phone app and made for agents, but one more service
  and account, with a limit on the number of issues that the free plan reaches
  within weeks at our pace.
- **Beads or another tracker inside the repo.** Fast and made for many agents
  on one machine, but with no view for a person on a phone.

## Consequences

- The owner's list is the issues assigned to them, on any device.
- A commit of code needs GitHub. When it cannot be reached the commit passes
  and the owner is told.
- A public pull request does not name its private card, so an agent closes the
  card, not the merge.
- Agents and the owner share one account, so a card cannot show which of them
  wrote something. Agents write only in the card's body, and a comment is the
  owner's.
- Cards that nobody touches still go stale. A daily check compares running
  cards with commits and open plans with open cards, and names what differs.
