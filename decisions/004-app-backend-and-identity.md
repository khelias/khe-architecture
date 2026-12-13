# ADR-004: App backend and identity for the estate

- **Status:** Accepted (2026-12-13)
- **Related:** [ADR-007](007-automated-writers.md), [ADR-008](008-container-images.md), [ADR-010](010-one-host-docker-compose.md) (its edge exception, point 7), [ADR-022](022-home-route-for-access-only-apps.md), [ADR-037](037-childrens-stories-are-made-by-an-unattended-job.md) (points 2, 5 and 6 do not apply to its stories), [ADR-038](038-a-childs-device-is-paired-once-by-a-parent.md) (extends point 3: a child's paired device)

## Context

Two app repos plan a backend and have left the same questions open:
`khe-study` for single-learner sync
([roadmap](https://github.com/khelias/khe-study/blob/main/ROADMAP.md), Phase
2), and `khe-trips` for co-editing by invited friends, which a JSON file in
git cannot support. Deciding these twice is how the estate ends up with two
auth stacks and two ways of running Postgres.

What already exists: one Postgres container per app, with an offsite backup
and a scheduled restore check; Cloudflare Access in front of the private
apps, which gives every request a signed identity (JWT)
([ADR-022](022-home-route-for-access-only-apps.md)); a self-hosted identity
provider waits on a RAM upgrade of the homelab host. The two backends pull
toward different languages: a relational core for trips, a thin sync layer
beside a TypeScript game engine for study.

## Decision

1. **`khe-trips` builds the first backend, `khe-study` reuses it as a
   pattern.** Trips has the real multi-user need (per-trip roles,
   concurrent edits, invitations); study's Phase 2 is single-learner sync
   with last-write-wins. The harder case sets the pattern. On hold since
   2026-12-13, while the family tries a ready-made planner (point 8).
2. **Postgres, one container per app,** on the homelab, added to the backup
   job in the same change that adds the database. Schema changes go
   through versioned migrations checked into the app repo.
3. **Authentication stays at the edge and is swappable.** The app does not
   store passwords or run its own login. It verifies a JWT from a
   configured issuer against that issuer's JWKS and maps the subject and
   email to its own user row. The first issuer is Cloudflare Access with
   an email one-time PIN, enough for invited friends. An app that admits
   invited people gets an Access application of its own, with its own
   allowlist and without the shared policy's country rule (ADR-022 point
   4). After the RAM upgrade the issuer can be Authentik over OIDC, and the
   swap is configuration, not code.
4. **Authorization is the app's job.** Who may see or change what is data
   in the app's own database (for trips: membership per trip with owner,
   editor and viewer roles). The edge answers "who is this", never "may
   they do this".
5. **One write path per app.** Every change, from any source (a person, an
   importer, an AI assistant), goes through the same API and lands in a
   revision log that records who changed what and when. Automated sources
   write proposals that a person accepts; they never write directly.
6. **Operational baseline from day one:** a health endpoint in the uptime
   monitor, structured logs in the log pipeline, and a restore test: the
   app's database joins the restore check in the same change that creates
   it, and one passing run comes before any data that is not the family's
   own enters it.
7. **One backend language per app, on one shared platform.** Each app picks
   the language that fits it and records the choice in its own docs. What
   stays shared, so a second backend is not a second platform: the
   container platform of [ADR-008](008-container-images.md), the JWT
   contract of point 3, and OpenAPI as the API contract. The sales site in
   ADR-010's exception runs as a Cloudflare Worker, not on the container
   platform. It keeps one database, Cloudflare D1 in the EU, for the gift
   cards it sells: a code must be redeemed exactly once, on a public site
   that stays off the homelab. Point 6 applies, with the app repo's own
   restore script (the homelab's covers Postgres): one passing run on the
   live database comes before the first real card.
8. **Points 1-7 are about backends the estate builds.** A ready-made family
   service keeps its own login (ADR-022 point 3) and database, under the
   homelab's backup, restore and monitoring rules. An attended agent may write to it
   with a key of named scopes that cannot delete a trip; the fallback
   ADR-007 asks for is the nightly copy and a read-back saved before each
   batch. The first is a
   [trip planner on trial](https://github.com/khelias/khe-homelab/blob/main/docs/service-choices.md#trip-planner---trek-on-trial).

## Alternatives considered

- **Each app decides on its own.** Two auth stacks and two ways of running
  Postgres, for no gain.
- **Login in the app.** Passwords to protect, where the edge gives identity.
- **A self-hosted identity provider now.** Waits on the RAM upgrade; point
  3 keeps the swap to configuration when it comes.
- **One language for every backend.** Either a heavy runtime for a thin
  sync layer, or hand-built what a framework gives a relational core.

## Consequences

- The `khe-trips` scope changes from "no accounts" to invite-only
  accounts. Open sign-up and a public hosted service stay out of scope.
- Friends' names and emails live on the homelab: hence point 6's restore test.
- Two languages mean two dependency trees and two CVE streams to keep
  current; revisit point 7 if that costs more than the fit is worth.
