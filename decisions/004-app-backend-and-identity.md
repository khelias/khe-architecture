# ADR-004: App backend and identity for the estate

- **Status:** Accepted (2026-12-31)
- **Related:** [ADR-007](007-automated-writers.md), [ADR-008](008-container-images.md), [ADR-010](010-one-host-docker-compose.md) (its edge exception, point 7), [ADR-022](022-home-route-for-access-only-apps.md), [ADR-037](037-childrens-stories-are-made-by-an-unattended-job.md) (points 2, 5 and 6 do not apply to its stories), [ADR-038](038-a-childs-device-is-paired-once-by-a-parent.md) (extends point 3: a child's paired device), [ADR-054](054-trek-holds-the-familys-trips-and-trips-reads-them.md) (points 1 and 8)

## Context

Two app repos planned a backend and had left the same questions open:
`khe-study` for single-learner sync
([roadmap](https://github.com/khelias/khe-study/blob/main/ROADMAP.md), Phase
2), and `khe-trips` for co-editing by invited friends, which TREK has since
taken over. Deciding these twice is how the estate ends up with two
auth stacks and two ways of running Postgres.

What already exists: one Postgres container per app, with an offsite backup
and a scheduled restore check; Cloudflare Access in front of the private
apps, which gives every request a signed identity (JWT)
([ADR-022](022-home-route-for-access-only-apps.md)); a self-hosted identity
provider waits on a RAM upgrade of the homelab host.

## Decision

1. **`khe-study`'s sync is the first backend on the homelab whose data we must
   not lose.** The stories service came before it, with state that can be
   made again (ADR-037). `khe-trips` builds no edit backend: its trips are edited in TREK,
   which has the multi-user need
   ([ADR-054](054-trek-holds-the-familys-trips-and-trips-reads-them.md)).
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
   in the app's own database. The edge answers "who is this", never "may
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
   cards it sells and the withdrawals it receives, and its order files in
   private buckets there: a code must be redeemed exactly once, on a public
   site that stays off the homelab. The snow globe, a Worker of its own too, keeps in its own D1
   what its short links open, locked in the sender's browser, and buildings made by hand, an exception
   to point 5: only a script by hand writes those, their log is git (khe-kuul ADR-002). Point 6
   applies to both, each with its repo's own restore script (the homelab's covers Postgres):
   one passing run on the live database comes before the first real card or short link.
8. **Points 1-7 are about backends the estate builds.** A ready-made family
   service keeps its own login (ADR-022 point 3) and database, under the
   homelab's backup, restore and monitoring rules. An attended agent may write to it
   as a client or user of its own that cannot delete what the service keeps; the fallback
   ADR-007 asks for is the nightly copy and a read-back saved before each batch.
   These are [TREK](https://github.com/khelias/khe-homelab/blob/main/docs/service-choices.md#trip-planner---trek), which holds the family's trips, and
   [Paperless](https://github.com/khelias/khe-homelab/blob/main/docs/service-choices.md#document-base---paperless-ngx), the document base, with no
   public address, where the agent reads everything, private papers included.

## Alternatives considered

- **Each app decides on its own.** Two auth stacks and two ways of running
  Postgres, for no gain.
- **Login in the app.** Passwords to protect, where the edge gives identity.
- **A self-hosted identity provider now.** Waits on the RAM upgrade; point
  3 keeps the swap to configuration when it comes.
- **One language for every backend.** Either a heavy runtime for a thin
  sync layer, or hand-built what a framework gives a relational core.

## Consequences

- `khe-trips` has no accounts of its own; who may edit a trip is TREK's to
  say.
- A second language would mean a second dependency tree and CVE stream to keep
  current; every server of ours on the homelab so far is TypeScript on Node.
