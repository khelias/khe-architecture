# ADR-053: The 3D house engine is published as an npm package

- **Status:** Accepted (2026-12-10)
- **Supersedes:** [ADR-052](052-the-3d-house-engine-has-a-repo-of-its-own.md)
- **Related:** [ADR-001](001-repo-per-product.md) (one repo per product), [ADR-007](007-automated-writers.md) (the bump workflows), [ADR-012](012-estate-architecture-is-public.md) (the same split of public and private), [ADR-014](014-shared-ui-packages.md) (versioned packages, pinned per app), [ADR-043](043-household-parts-are-public-source-built-into-khe-sites.md) (a public part with neutral defaults)

## Context

ADR-052 gave the 3D house engine a repo of its own and had each consumer
carry a vendored copy pinned to a commit. A copy fitted an engine of plain
modules with no build step, served as files from Home Assistant's folder,
and ADR-014 kept shared packages to presentation.

Measured on our house, the engine draws over a million triangles in over a
thousand draw calls with some two hundred materials, and switching the
future layer on recompiles shaders for up to seconds; tablets and phones
stutter. The fix is a batched scene and a cached material library, which a
module tree without a bundler, imports between scene modules or types
makes hard. The geometry maths is written twice, in the viewer and again in
the Python that builds the print model and the dashboard, and every engine
change copies the engine, its textures and three.js into two consumers.

The engine is being rebuilt as a compiled TypeScript library
([khe-house3d ADR-002](https://github.com/khelias/khe-house3d/blob/main/docs/decisions/002-v2-compiled-typescript-webgpu-architecture.md)).
Once it has a build, a consumer would copy build output rather than source,
and a versioned package with the pinning ADR-014 already uses carries that
with less machinery than a copy script and a hash list.

## Decision

1. **The engine keeps its public repo,
   [khe-house3d](https://github.com/khelias/khe-house3d).** It holds the
   engine, the model format and its validator, the shared parametric house
   geometry used by both the viewer and 3D-print consumers, the viewer
   build with its privacy scan, and the engine's tests. Print manufacturing
   rules, tolerances, bed packing and product branding stay in the
   consumer. This supersedes khe-home-assistant ADR-001 point 5.
2. **The made-up houses live with it.** The engine's tests and baselines
   run on the test houses. The khe.ee/ha demo shows a made-up demo house of
   its own, drawn to look good rather than to test the engine, with the main
   test house's device ids, so the card's tests and the demo read the same
   devices; a demo that needs a new device takes an engine change in both
   houses and a new release.
3. **Consumers take a versioned npm package, `@khelias/house3d`,**
   published through trusted publishing with provenance and no stored
   token, pinned in each consumer, whose bump that consumer merges itself:
   Renovate never automerges it, as under ADR-014. The package also ships
   the model schema, the made-up houses and a command-line interface for
   validation, the viewer build, the privacy scan and roof-geometry
   queries, so a consumer that is not JavaScript reads the same geometry
   instead of a copy of it. khe-home-assistant builds its card into one
   static bundle that Home Assistant serves as before. A consumer that has
   not yet moved to the rebuilt engine keeps its pinned vendored copy and
   its proposal-only bump workflow under ADR-007; both retire when that
   consumer moves.
4. **khe-house3d deploys nothing.** Its CI runs the check and, on a release
   tag, publishes the package, on GitHub-hosted runners only: no homelab
   runner, no stored token and no deployed service.
5. **It holds only made-up houses.** A real house's model, devices and look
   stay in private documentation, and the repo's check scans for our
   house's data whenever the private model is at hand.

## Alternatives considered

- **Keep the vendored copy of ADR-052.** A copy of a compiled library's
  output keeps the copy script, the hash list and the full copy on every
  bump, and the Python consumers still carry a second geometry.
- **GitHub Packages:** a token is needed to install even a public package,
  as ADR-014 found.
- **A checkout at build time,** as ADR-043 has khe-sites build the
  workshop. The consumer's build would depend on a second checkout, and a
  revert in the consumer would no longer undo an engine change.

## Consequences

- An engine change is a release and then one reviewed bump per consumer; a
  consumer that does not merge it stays on its pin, and reverting the bump
  undoes it, as with a copy.
- Each consumer gains an npm build: the Home Assistant card is bundled, and
  khe-makett's Python calls the command-line interface through Node.
- Until the last consumer moves, both ways exist side by side. Each
  consumer's hash list and bump workflow leave with its copy, and the
  engine's copy script with the last copy.
- ADR-014's presentation-only rule has one named exception, this package.
