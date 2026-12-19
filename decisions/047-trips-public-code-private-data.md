# ADR-047: Trips: public app code, private trips, deployed by the data repo

- **Status:** Accepted (2026-12-19)
- **Related:** [ADR-054](054-trek-holds-the-familys-trips-and-trips-reads-them.md) (supersedes points 3 to 6), [ADR-001](001-repo-per-product.md) (deviates, as ADR-031 does: a public app deployed by its private data repo), [ADR-004](004-app-backend-and-identity.md) (point 5: the agent's edits arrive as proposals), [ADR-007](007-automated-writers.md), [ADR-008](008-container-images.md), [ADR-031](031-stories-public-app-private-stories-audio-outside-git.md)

## Context

`khe-trips` is private because the family's trips are in it: every trip,
the photos, the household's planning criteria, and a history in which each
of these has been committed many times. The code itself holds nothing
private once the trips are out of it, and it is meant to be a reference
project and, later, a template others can fork.

Three changes make the split due now. The backend, TypeScript on Node in
khe-trips' own decisions, ships as a container image, and
[ADR-008](008-container-images.md)'s attestation check needs a public repo,
since a private one on GitHub Free has none. Invited friends will reach the
app, so trip data leaves the client bundle anyway. And the agent that
authors most trips runs where it cannot reach the trips API behind
Cloudflare Access; it needs a route that does not hand it a credential to
the family's data.

The stories app solved the same shape in
[ADR-031](031-stories-public-app-private-stories-audio-outside-git.md):
public code, private content, the content repo owning the deploy.

## Decision

Points 1 and 2 wait: with the trips in TREK, what stays private is small, so
`khe-trips` stays one private repo until a template or an attested image is
wanted, and then they apply as written.

1. **Two homes.** The code lives in a new public `khe-trips` whose history
   starts clean: no commit in it has ever held family data. It carries the
   public demo's invented trips as fixtures and runs CI on GitHub-hosted
   runners (amended 2026-12-10).
   The family's trips are in TREK
   ([ADR-054](054-trek-holds-the-familys-trips-and-trips-reads-them.md));
   their photo picks, the planning criteria, what the atlas keeps of its
   own, the archive of the family's old trip copies, the app's secrets and
   the deploy live in a private `khe-trips-data`. The old repo's history is archived privately, not
   deleted.
2. **Files enter the public repo by allowlist.** No upcoming trip's name or
   dates appear in it, in its docs or in an estate ADR, since a public date
   says when the house is empty.
3. Superseded by ADR-054.
4. Superseded by ADR-054.
5. Superseded by ADR-054.
6. Superseded by ADR-054.

The public demo is invented trips, a decision of khe-trips' own. The atlas
stays behind Access, and the family's planning data and upcoming trips
never leave TREK, the data repo and the atlas's own devices.

## Alternatives considered

- **Keep one private repo.** No attestations for the image, no reference
  project, and the template would still need the data taken out first.
- **Publish the old repo after rewriting its history.** A filter that
  misses one file or one commit publishes it for good, and the history
  holds every trip in many versions.
- **One public repo with the data encrypted in it.** One wrong commit puts
  the plain text in a public history, and the keys become a secret every
  machine has to hold.

## Consequences

- The code can be read and cloned on its own, with demo trips in place of
  the family's.
- A deploy needs both repos, and moving the pinned code commit in the data
  repo is a deliberate commit.
