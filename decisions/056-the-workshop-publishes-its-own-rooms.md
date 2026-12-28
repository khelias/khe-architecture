# ADR-056: The workshop publishes its own rooms, the public one from its public repo

- **Status:** Accepted (2026-12-28)
- **Supersedes:** [ADR-043](043-household-parts-are-public-source-built-into-khe-sites.md)
- **Related:** [ADR-001](001-repo-per-product.md) (a product publishes its own pages), [ADR-012](012-estate-architecture-is-public.md) (the same split of public and private), [ADR-016](016-static-fallback-at-the-edge.md) (both the server and the edge copy serve the public room), [ADR-023](023-agent-pushes-where-its-session-allows.md) (why a public repo is better off without a homelab runner), [ADR-035](035-family-shell-and-design-check-with-its-exceptions.md) (the room's stage is a canvas with its own look)

## Context

We design 3D-printable parts for the household and print them on our own
printer. The parts are worth showing: each has a reason to exist, a check that
proves it fits, and a real print behind it. A part can also carry family
detail, and once a detail reaches a public repo it has to be treated as seen
for good.

The parts' public room, Riiul (Töökoda until 2026-12-26) at khe.ee/workshop, was built by khe-sites
from a checkout of the parts' repo. That was right for a page of a few parts.
Since then the room has become a product with games of its own and the largest
part of khe.ee's build. A new part showed only when somebody also started
khe-sites' deploy, a mistake in the room could hold back every other page of
khe.ee, and the private room waited for a pinned commit that somebody moved by
hand.

## Decision

1. **The parts live in a public repo,
   [khe-workshop](https://github.com/khelias/khe-workshop).** It holds each
   part's source, its checks, the tools that build its page data and both
   rooms' code. Maps generated from open data, of a country, a region or a
   city, belong there too.
2. **Family data stays in the private repo
   [khe-workshop-data](https://github.com/khelias/khe-workshop-data).** That is
   the family's own texts, the slicer projects, the printed files kept as
   proof, every project that is not public and the printer's job history. A
   public part carries neutral defaults, and the family's values are
   parameters applied from outside the repo. The printer's identity and config
   stay in the private house documentation, and the large files, the proofs among
   them, in the homelab's print store, named by hash in the repo's record
   ([ADR-055](055-large-files-stay-out-of-git.md), amended 2026-12-28).
   A published part may carry 3MF projects made from its slicer projects
   ([khe-workshop ADR-001](https://github.com/khelias/khe-workshop/blob/main/docs/decisions/001-published-parts-carry-their-proof.md)).
3. **The lists of terms and names that must not appear publicly are private
   too.** The public check searches every file for them when the lists are
   beside the checkout, a history search runs before a push, and the lists are
   never copied into a public repo.
4. **khe-workshop builds the public room, and the server fetches it.** Its own
   push reaches khe.ee/workshop after its check, with the family header and
   footer from the shared package ([ADR-014](014-shared-ui-packages.md)). A
   hosted runner builds the room and the homelab fetches it, as for every public
   product with static pages ([ADR-001](001-repo-per-product.md)). The private
   repo has no part in it, so no family data can enter the public build.
5. **khe-workshop-data builds and publishes the private room** at
   `workshop.khe.ee`, behind Cloudflare Access with a home route
   ([ADR-022](022-home-route-for-access-only-apps.md)). It adds the family's
   projects at home to what khe-workshop's CI made of its newest commit whose
   check passed, on its own push and once a night when there is a new one
   (amended 2026-12-26, [ADR-001](001-repo-per-product.md)).

## Alternatives considered

- **khe-sites keeps building the room.** One deploy path fewer, but the
  product's changes wait for another repo, and its mistakes hold that repo back.
- **One repo, or one room with a login, for both sides.** One place to look,
  but a public repo cannot hold the family's projects, and the public pages
  would then depend on what is private.
- **khe-workshop-data publishes both rooms.** It already has a runner, but the
  public room would come from a build that has the family's data beside it, and
  every public change would spend the private repo's CI minutes.
- **A private parts repo.** No detail could leak, and visitors could not read,
  download or check the parts, which is the reason for the room.

## Consequences

- A part's public history cannot be taken back, so a part is added only after
  the terms search passes on the whole repo.
- Generated page data has to be committed, because G-code cannot be made in
  CI. The repo's own decisions set its size budget.
- The public repo has no homelab runner, and the homelab needs no credential to
  read it. Its room is only fetched, but the private room's build runs its
  script at home, so a merge there reaches the homelab within a day.
- A push shows a few minutes later than the check, and only the homelab notices
  when the fetching stops.
- The rooms use the shared package's version that khe-workshop has, so for a
  while the header there can differ from the one on khe.ee's other pages.
- khe-sites still owns khe.ee's front page, the consent banner's file and the
  picture that the room's index is shared with.
