# ADR-001: Repo-per-product, not monorepo

- **Status:** Accepted (2026-12-28)
- **Related:** [ADR-012](012-estate-architecture-is-public.md), [ADR-031](031-stories-public-app-private-stories-audio-outside-git.md) (a public app deployed by its private content repo)

## Context

The estate is the set of repos under
[github.com/khelias](https://github.com/khelias) and the homelab that runs
them. Each product started in a repo of its own, long before there was an estate
to organise. When the estate got a cross-repo layer, `khe-meta`, the first
question to settle was why six repos, not one.

The repos differ in ways a single repo could not hold without one of them
giving way:

- **Visibility.** Some repos are private, the rest public. GitHub sets
  visibility per repo.
- **Deploy target, CI and checks.** Each product deploys on its own path
  (static files on the homelab, container images pinned in `khe-homelab`,
  Compose stacks), runs its own CI, and has its own local check that runs
  before every commit.
- **History.** Each has its own, worth keeping.
- **Reference value.** The public repos are meant to stand alone as reference
  projects: a reader should be able to clone one and see the whole of it.

## Decision

One repo per product. A new product gets a new repo, with its own check, its own
CI and deploy where it has something to deploy, and an entry in the estate's
[list of repos](https://github.com/khelias/khe-workspace/blob/main/repos/repos.yaml)
in the workspace repo. Cross-repo concerns live in the cross-repo layer, now
`khe-architecture` and `khe-meta` ([ADR-012](012-estate-architecture-is-public.md));
nothing is shared through a common source tree.

A product publishes its own pages, also when they are a path of a site another
repo owns: a change reaches the visitor from the product's own `main`, and a
mistake in it holds back nothing else (amended 2026-12-24).

A public product with static pages has no homelab runner: its CI commits the built pages to a
branch, which holds only the newest build, and a ready-made container in the homelab fetches it
every two minutes, so neither side can start work on the other. The committing job is one reusable
workflow in `khe-homelab`, pinned by commit and moved by hand (amended 2026-12-28).
`khe-home-assistant` needs its runner for the house's config and publishes its demo with it.

Where a public app shows private data, the public repo's CI builds the app without
it, and the private repo's homelab runner adds the data. There only our own source
runs, from a commit whose checks passed, with no npm or PyPI package, so no build
puts others' code beside the family's data, and pages update when the hosted minutes
are spent. The price: a merge to that public repo runs its script at home within a
day. The trip atlas is an exception until it is split so too (amended 2026-12-26).

A new repo, and each part of one, is public unless family data, a licence or a
business keeps it private, and then only that part is private (amended
2026-12-24).

Deliberate exceptions:

- `khe-sites` holds two sites, `khe.ee` and the `games.khe.ee` launcher, in
  one repo. They share a build and assets, and are deployed as two
  independent sites.
- A product whose code is public and whose data is private has a repo for
  each: the stories ([ADR-031](031-stories-public-app-private-stories-audio-outside-git.md)), the workshop
  ([ADR-056](056-the-workshop-publishes-its-own-rooms.md)) and the trip atlas ([ADR-054](054-trek-holds-the-familys-trips-and-trips-reads-them.md)).
- `khe-meta` holds no product; it is the cross-repo layer.
- The [`khe-workspace`](https://github.com/khelias/khe-workspace) repo gives an AI
  coding agent one root over all repos, with the repos cloned into it. It
  holds no product code: git, CI, deploys and visibility stay per repo.

## Alternatives considered

- **A homelab runner per public product.** Faster by minutes, but installed by hand
  for each, and a stranger's pull request could reach for it.
- **Static pages as images ([ADR-008](008-container-images.md)), or as releases.** No runner, but a
  base image to patch, a scan, a GitHub App and a pin commit for every push, or a fetcher of our own.
- **One monorepo.** One visibility and one CI for unrelated products, and no public
  reference project that could be cloned on its own.

## Consequences

- Shared versions and shared code have no natural place, which is what
  [ADR-014](014-shared-ui-packages.md),
  [ADR-053](053-the-3d-house-engine-is-published-as-an-npm-package.md) and
  [ADR-003](003-adventure-proxy-stays-adventure-only.md) settle.
- Conventions are kept per repo: each product repo has its own `AGENTS.md`,
  CI and check, and branch rules are set per repo
  ([ADR-023](023-agent-pushes-where-its-session-allows.md)).
- Cross-repo work costs a commit and a push per repo.
- Revisit if two products start sharing enough code that keeping them apart
  costs more than visibility and standalone reference value are worth.
