# ADR-060: What an Estonian house is lives in one public package

- **Status:** Accepted (2026-12-31)
- **Related:** [ADR-001](001-repo-per-product.md) (one repo per product), [ADR-010](010-one-host-docker-compose.md) (its exceptions), [ADR-014](014-shared-ui-packages.md) (versioned packages, pinned per app), [ADR-053](053-the-3d-house-engine-is-published-as-an-npm-package.md) (the engine of made-up houses)

## Context

Two products draw the building at an Estonian address from the state's open
data: the address preview of khe-makett's sales site, and the snow globe. Both
look up the address, read the building register, load the building's shape and
think out what the data lacks: which way the roof goes, where a front door and
windows fit. The globe grew inside khe-makett, which is private and tests a
printed model for minutes. Every small change of the globe waited for that.

A globe also has a promise that a preview does not: a link that somebody was
sent opens the same house for ever. So the code that places a window is as
much a part of old links as the link's own form.

## Decision

1. **The globe is a product with a repo of its own,
   [khe-kuul](https://github.com/khelias/khe-kuul),** public, as ADR-001 has it.
2. **What a house is exists once, in
   [khe-geo](https://github.com/khelias/khe-geo), published as `@khelias/geo`:**
   the address search, the register, the map tiles with what builds and serves
   them, and where roofs, doors and windows are. It is published, pinned and
   bumped as under ADR-014, and no consumer automerges it.
3. **How a house looks is each product's own:** boards, snow and light stay
   with the globe, the printed look with the shop.
4. **The tiles have one builder and one writer,** khe-geo. The consumers serve
   them from the same store through the package's handler; there is no service
   between them.
5. **A new version reaches the globe only after links that earlier versions
   made have opened the same houses with it.**
6. **A house is one description, and a thing in it that more than one source
   can tell of says where it is known from** (added 2027-01-01; the chimneys so
   far, while windows and doors are guessed until the buyer changes them): measured by laser, seen on a photo, told by the
   register, or guessed. The surest source that knows is taken whole, and "has
   none" is an answer too. What the state's laser points tell of a house is
   read ahead and served beside the tiles, by the same builder and writer
   (point 4). The colours that a photo tells are the product's to read, since
   they end in its own palette (point 3). The globe's old links keep the rules
   that they were made with.

## Alternatives considered

- **Inside `@khelias/house3d`:** that engine draws made-up parametric houses and
  deploys nothing. Map data with a write key would tie the Home Assistant card's
  releases to it.
- **A copy in each product:** a correction in one would be missing in the other,
  and the two would soon place the same door differently.
- **A public service for the tiles:** one more address that can be down, and it
  saves none of the free quota, which is the account's.

## Consequences

- A change of a house's shape is a release and one bump in each product.
- ADR-014's presentation-only rule has a second named exception, this package.
- The state's data is named as the source by each page that shows it.
