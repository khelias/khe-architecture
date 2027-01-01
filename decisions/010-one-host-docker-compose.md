# ADR-010: One host, one Docker VM, every service a Compose stack

- **Status:** Accepted (2027-01-01)
- **Related:** [ADR-008](008-container-images.md), [ADR-016](016-static-fallback-at-the-edge.md), [ADR-022](022-home-route-for-access-only-apps.md)

## Context

The estate runs on hardware at home: one physical machine, for a family of
a few active users, operated by one person in spare time. Everything the
estate serves runs there: the family services, the static sites and the
estate's own apps. The first exception was a private side project's sales site,
which takes payments and customer addresses, and whose link is printed on
the product it sells.

The setup was in place by 2026-04-13, the first commit of
[`khe-homelab`](https://github.com/khelias/khe-homelab); it was not recorded
as a decision on a given day. The first exception was added on 2026-11-25, the second on 2026-12-30. The question it answers came back once the
estate started building its own container images
([ADR-008](008-container-images.md)) and two app backends were planned: is
it time for Kubernetes?

## Decision

One Proxmox host runs one Docker VM, and every service is a Docker Compose
stack in `khe-homelab`, deployed from git by a push to `main`. Kubernetes is
not adopted, neither for the family services nor, for now, for the estate's
own apps.

**Exceptions:** the sales site of a private side project runs on
Cloudflare Workers, one Worker with static assets, and not on the homelab. Payments and
customer addresses stay off the home server, and a printed link must not
depend on the home connection. [ADR-016](016-static-fallback-at-the-edge.md)
rejects edge-primary hosting for the estate's own sites; this site is not one
of them. The site's repo records the design in its own decision.

The second is the snow globe, `kuul.khe.ee`, a public page that shows any
building of Estonia in a snow globe (`khe-kuul`, [ADR-060](060-what-a-house-is-lives-in-one-public-package.md)). It is made to be passed from hand to
hand, so its visitors may come thousands in a day, and they should neither
load nor depend on the home connection. It keeps nothing of the family's: static
files, the state's open building shapes and what its short links open, locked in the
sender's browser ([ADR-004](004-app-backend-and-identity.md) point 7), with a Worker
of its own that binds only those. Its openings are counted in the homelab
([ADR-061](061-one-statistics-tool-counts-every-public-site-at-the-edge.md)), and it opens the same when that is down. On the home network `khe.ee` skips
Cloudflare, so the page has its own hostname, and `khe.ee/kuul` leads to it.
Its cost is the free quota of 100,000 Worker requests a day, which it shares
with the fallback copy: once that is spent, new houses do not open until
midnight UTC. Undone by deleting the Worker and the redirect, and every link sent with them. Nothing else
moves to the edge.

The tool choices that follow from this, such as Proxmox over other
hypervisors, are compared in `khe-homelab`'s
[service choices](https://github.com/khelias/khe-homelab/blob/main/docs/service-choices.md),
whose first constraint is this decision.

## Alternatives considered

- **Kubernetes for everything.** On one host and one VM a cluster adds no
  resilience: the host is the single point of failure either way. It costs
  RAM that is already short, and it would mean rewriting every Compose stack
  and the deploy around it.
- **A separate small k3s VM for the estate's own apps only** (the adventure
  game and the stories service, then `khe-study`'s backend), with Flux image
  automation and signature checks in place of the pin PRs, health-gated
  rollouts and a namespace per app. This is the named next step, not a
  rejected one. The pin model, the guard and the attestation check of
  ADR-008 carry over to it, so nothing built on Compose now is wasted.

## Consequences

- Operations stay small: one VM to back up, patch and rebuild, one deploy
  path, one place to read logs.
- A service that needs a control plane or many companion containers has a
  high bar to clear.
- There is no rolling update or automatic rescheduling: a deploy recreates
  a container, and a host outage takes everything down until the host is
  back.
- Revisit, starting with the apps-only k3s VM, when one of these holds:
  - a second physical host arrives (a Proxmox cluster comes before
    Kubernetes);
  - a third backend of our own runs, and its deploys or migrations hurt on
    Compose;
  - learning Kubernetes becomes a goal in itself, for which an apps-only VM
    is a safe place.
