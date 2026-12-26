# ADR-054: TREK holds the family's trips and trips reads them

- **Status:** Accepted (2026-12-26)
- **Supersedes:** [ADR-047](047-trips-public-code-private-data.md)
- **Related:** [ADR-004](004-app-backend-and-identity.md) (points 1 and 8), [ADR-007](007-automated-writers.md), [ADR-008](008-container-images.md) (point 17), [ADR-022](022-home-route-for-access-only-apps.md) (point 4)

## Context

The family tried TREK, a ready-made trip planner, under ADR-004 point 8,
while `trips.khe.ee` kept its own copy of the same trips in git. Every
booking and changed day went into both. We chose one place for the
data and the atlas's own look for reading it. A backend of the atlas's own,
with its own database and editing, would take months to build much of what
TREK already does.

## Decision

1. **TREK holds every trip and its journal,** and a trip is edited only
   there. TREK is no longer on trial.
2. **Trips reads TREK through a read-only reader** that the trips repo
   builds, as a machine client over TREK's MCP interface with read scopes
   only. It is not a backend in ADR-004's sense: it has no identity, writes
   nothing and keeps no data of its own beyond a cache.
3. **The reader is an allowlist.** TREK's answers carry booking codes, notes
   and member accounts, so only what the atlas's trip document names leaves
   the reader, and every booking code it has read is removed from every
   string. TREK's raw answers never reach a browser.
4. **The atlas keeps only what TREK has no place for, one place per fact:**
   presentation (colours, cover drawings, base names and photos, photo picks,
   share settings) in a private overlay, and generated weather and roads.
   What TREK has no named field for is held in TREK by conventions the reader
   understands, so a family edit in TREK needs no change here.
5. **A plan share reads the reader live,** through the atlas's share filter
   and the same scrub, only for a trip marked for it and never with its
   journal. It is the reader's first public path; no rebuild schedule and no
   automated writer are added for it.
6. **The reader runs as an exception to ADR-008** (point 17 there), since it
   needs private data beside it.
7. **The atlas builds no edit backend** (ADR-004 point 1).
8. **The private trips repo owns the deploy** of the atlas, the reader and the
   share sites, which it builds from the public code; the public repo publishes
   the demo. What to look for comes only from the family's data, so the private
   repo's search reads the public one before each commit there and each deploy.
9. **The trips app's code becomes public, and the family's part stays
   private.** The code and the invented demo trips are in a public repo,
   [khe-retk](https://github.com/khelias/khe-retk), whose history starts clean,
   since the old history holds every trip in many versions; the family's part
   and the deploy of its pages are in the private one (split 2026-12-26). A
   test's trip is invented from nothing: a real one under other names still
   shows its nights and hours.
10. **No upcoming trip's name or dates appear in a public repo, its docs or an
    estate ADR,** since a public date says when the house is empty. A plan share
    (point 5) shows them to whoever we give its link.

## Alternatives considered

- **The atlas's own backend and database** (ADR-047): months
  of work to build much of TREK again.
- **TREK for plans, the atlas's own copy for memories:** two places for the
  same facts.
- **TREK's public REST API:** it returns no images, tags, flight endpoints,
  budget, to-dos or journal.
- **The web server passing TREK's JSON through:** every device would hold
  booking codes and account emails.
- **A fork of TREK, or a plugin for the look:** TREK's phone interface
  changes often, which would be a standing upkeep.
- **A scheduled copy of TREK into git:** an automated writer, and a page as
  old as its last copy.

## Consequences

- An edit in TREK shows on the next reload, with no commit.
- A TREK update can change what its tools return. The reader then serves the
  last good read until it is fixed.
- A plan share now depends on the homelab for current data, and falls back
  to the data its page was built with.
- Trip text from TREK is in Estonian only; the language toggle translates the
  page's own words.
- Journal photos linked from the photo library are shown, photos uploaded into
  TREK are not, since TREK serves them only to a signed-in browser.
- Every trip is TREK's, the older ones moved by a script, and the atlas's
  bundled document is retired. Their old copies stay as a private archive.
  This replaces the comparison with a ready-made planner that was to end on
  2027-01-31.
