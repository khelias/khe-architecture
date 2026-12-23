# ADR-035: The family covers the application shell, a design check enforces it, and named rooms keep their own look

- **Status:** Accepted (2026-12-19)
- **Supersedes:** [ADR-021](021-family-shell-and-design-check.md), [ADR-025](025-the-house-dashboard-keeps-its-own-look.md), [ADR-028](028-the-stories-room-keeps-its-own-look.md), [ADR-030](030-the-portfolio-frame-and-the-product-view.md), [ADR-032](032-unejanku-owns-its-header-and-footer.md)
- **Related:** [ADR-014](014-shared-ui-packages.md), [ADR-031](031-stories-public-app-private-stories-audio-outside-git.md)

## Context

The shared chrome reads as one family, but the rooms behind it read as
generated (gradients, shadows, large radii, default colours, emoji), and a
rule in a document is skipped by the next agent, so it needs a check. Some
are better outside it: the house dashboard, the stories room, the two games,
Unejänku's children's build, a product opened directly, a side business.

## Decision

1. **The shared chrome, the khe.ee pages (the games hub and the house demo's
   frame included) and every room's shell use the family values and rules:** a
   room's ground, type, surfaces, controls, dialogs, notifications, menus and
   lists around its content. Each room has one accent, in the mark's `.ee` and
   as its rooms-list dot; the mark's block is Home red in every room. Play
   areas, canvases, maps and the house drawing keep their own look within the
   check's ratchet (point 8); state colour is meaning, not an accent.
2. **Every room has a light and a dark theme following the system
   setting.** A room may commit its content to one theme, which its header
   then takes, marked on `<html data-theme>`, and may offer an override.
3. **[`khe-sites`](https://github.com/khelias/khe-sites) owns the family
   `DESIGN.md`**, the one source of the family values; other repos keep
   only their room in their own design docs and cite it.
4. **The room accents are defaults in the shared header package,** since
   every header shows them all. The other values reach the apps as the
   header's custom properties ([ADR-014](014-shared-ui-packages.md)), and a
   check in `khe-sites` compares the package's copy with `DESIGN.md`.
5. **A room off the rule says so in its `AGENTS.md`**, citing any exception.
6. **The header names the room in a rooms menu.** The mark leads to the
   khe.ee front page; every other page shows the room's name (and an app's
   after a slash) as a button that opens every room with its dot and note,
   on a product page in its frame view only (points 11 and 12).
7. **The room list lives in [`khe-ui`](https://github.com/khelias/khe-ui)
   and is presentation** (ADR-014 points 2 and 6): chrome, not app state.
8. **`@khelias/ui` carries a design check of presentation rules,**
   presentation under ADR-014 point 2. Every web app lints with it against
   a committed baseline that only shrinks; a line may opt out with a reason
   ([khe-ui `AGENTS.md`](https://github.com/khelias/khe-ui/blob/main/AGENTS.md)).
   An excepted room's `AGENTS.md` says what of it the check reads.
9. **Home Assistant's dashboard keeps its own look** (glass, blur, gradients,
   its own controls); the house demo's frame around it follows point 1.
10. **The stories room's content keeps its own look** on both builds
    ([ADR-031](031-stories-public-app-private-stories-audio-outside-git.md)):
    system type, a reading serif, large radii, translucent materials, no check.
11. **A product page has two views.** The KHE header is the portfolio frame,
    always on khe.ee pages, the games hub and the demos. A product page shows
    it for a visit from a frame page; otherwise, and always when installed, the
    product view: its own title, theme toggle and language switcher, and a
    khe.ee link in the footer, decided by the shared package before first
    paint. On a phone a game screen may hide it during play; the picker keeps
    it. A demo's frame has a neutral line on what it shows and keeps private,
    with a link on for the family ([khe-ui ADR-006](https://github.com/khelias/khe-ui/blob/main/docs/decisions/006-the-demo-line-links-the-real-site.md)).
12. **Unejänku's family build draws its own header and footer** (mark, name,
    language switch; voice credit, privacy notice, a khe.ee link) outside
    points 1, 6 and 8, with no theme toggle in its night theme. The public
    build keeps the family's over its sky; both show the footer on the list
    of stories, one tap away, not on the path they open on.
13. **The adventure room's content, all below the header, keeps its own look.**
14. **khe-makett's side business is not a room:** no header, own look, no check.
15. **The trips room's atlas draws its own look** (khe-trips ADR-015 to 017):
    own type, header and nav, a colour per trip, the check with reasoned
    opt-outs, also on a plan share; other share sites and the demo keep point 11.
16. **swipe.khe.ee is a tool:** no header, family values, the check (khe-albums ADR-002).
17. **Nupukas, the study games, draws its own look** ([khe-study ADR-0009](https://github.com/khelias/khe-study/blob/main/docs/decisions/0009-nupukas-one-lit-shell.md)):
    name, mark, type, no header, light only, the check with reasoned opt-outs.

## Alternatives considered

- **A stricter `DESIGN.md`, a gate script or Stylelint:** agents skip
  documents, no CI runs a script, Stylelint adds dependencies, lacks emoji rules.
- **Fix every room at once:** the ratchet stops them getting worse instead.
- **Always hide the header on products, or a parameter on frame links:** a
  visitor loses the way between rooms, or a copied link opens the frame.

## Consequences

- A new room, accent or check rule is a `khe-ui` release plus each app's
  bump, which may raise a baseline; it does not reach Unejänku's family build.
- The check reads source, not rendering: a centred hero stays for review, as
  does `khe-home-assistant`, with no npm project.
- Excepted rooms can drift from the family and honour reduced motion and
  transparency. No referrer: the product view; no Popover API: the mark alone.
- Revisit when a room needs its own menu links, the rooms outgrow a list, or
  two rooms need the same state colours (then shared tokens).
