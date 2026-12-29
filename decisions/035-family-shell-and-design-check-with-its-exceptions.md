# ADR-035: khe.ee and the workshop share one look, an app may draw its own, and a design check watches both

- **Status:** Accepted (2026-12-23)
- **Supersedes:** [ADR-021](021-family-shell-and-design-check.md), [ADR-025](025-the-house-dashboard-keeps-its-own-look.md), [ADR-028](028-the-stories-room-keeps-its-own-look.md), [ADR-030](030-the-portfolio-frame-and-the-product-view.md), [ADR-032](032-unejanku-owns-its-header-and-footer.md)
- **Related:** [ADR-014](014-shared-ui-packages.md), [ADR-031](031-stories-public-app-private-stories-audio-outside-git.md)

## Context

The pages of khe.ee read as one family, but what stood behind them read as
generated (gradients, shadows, large radii, default colours, emoji), and a
rule in a document is skipped by the next agent, so it needs a check. At first
the rule covered every app's shell too, with an exception per app. By December
2026 most apps had one, since a game, a bedtime story, a trip and a house
each have a mood of their own, so the exception became the rule.

## Decision

1. **The khe.ee pages, the games hub, the house demo's frame and the workshop
   follow the family whole:** ground, type, surfaces, controls, dialogs,
   notifications, menus and lists. Each room has one accent, in the mark's
   `.ee`; the mark's block is Home red in every room. Canvases, maps and
   drawings keep their own look; state colour is meaning, not an accent.
2. **A page has a light and a dark theme following the system setting.** An
   app may commit its content to one theme, which its header then takes, marked on `<html data-theme>`, and may offer an override.
3. **[`khe-sites`](https://github.com/khelias/khe-sites) owns the family
   `DESIGN.md`**, the one source of the family values; other repos keep
   only their room in their own design docs and cite it.
4. **The header's and footer's values and the typeface are the shared
   package's defaults** ([ADR-014](014-shared-ui-packages.md)), in
   both themes; a room sets its own accent. A check in `khe-sites` compares
   the package's colours with `DESIGN.md`.
5. **An app may draw its own look,** its content only or its header and footer
   too, by its own repo's decision. Its `AGENTS.md` says how far that goes and what the
   check reads. What it does not claim, and a new app until it decides, follows the family.
   A page under point 1 that departs in one thing says so in its `AGENTS.md` too.
6. **Every KHE header reads the same:** the mark to the khe.ee front page,
   the menu's chevron, the page's logo and name (no name on the privacy and 404
   pages, the mark alone on the front page). The menu is the front page's boxes with
   each app's logo, and the front page itself; on a product page in its frame view only.
   A page links its own code on GitHub, not the profile: in the header where the row has
   room, on a phone in the menu and in the footer. The front page links the profile beside the
   name. Unejänku and AI Seiklus do not have the header's link yet, and a page
   with a button of its own to the same address goes without it.
7. **The room list lives in [`khe-ui`](https://github.com/khelias/khe-ui)
   and is presentation** (ADR-014 points 2 and 6): chrome, not app state.
8. **`@khelias/ui` carries a design check of presentation rules,**
   presentation under ADR-014 point 2. Every web app lints with it against
   a committed baseline that only shrinks; a line may opt out with a reason
   ([khe-ui `AGENTS.md`](https://github.com/khelias/khe-ui/blob/main/AGENTS.md)).
9. **Home Assistant's dashboard** has its own look under point 5, glass and
   blur included; the house demo's frame around it follows point 1.
10. **Unejänku's content** has its own look on both builds
    ([ADR-031](031-stories-public-app-private-stories-audio-outside-git.md)), outside the check.
11. **An app that keeps the KHE header has two views.** The header is the
    portfolio frame, always on khe.ee pages, the games hub and the demos' front
    pages. The app shows it for a visit from a frame page; otherwise, and always when
    installed, the product view: its own logo, title, language switcher, a theme
    toggle where it has one, and a khe.ee link in the footer, decided by the
    shared package before first paint. A game may hide it during play. A demo says
    what is made up in two or three words under its name, and its rooms menu ends in a
    link for the family ([khe-ui ADR-006](https://github.com/khelias/khe-ui/blob/main/docs/decisions/006-the-demo-line-links-the-real-site.md)).
12. **Unejänku's family build** also draws its own header and footer, in its night
    theme only. The public build keeps the family's over its sky and says what
    it holds under the list of stories, not under its name; both show the footer there only.
13. **The adventure game** has its own look below the header.
14. **khe-makett's side business** is outside the family: no header, no check.
15. **The trip atlas** draws all of it, header included (khe-retk ADR-015 to 017),
    also on a plan share and the demo's trip pages. The demo's shelf and the
    look-back shares always show the KHE header.
16. **swipe.khe.ee is a tool:** no header, family values, the check (khe-albums ADR-002).
17. **Lallipall, the study games** (Nupukas until 2026-12-26), draws all of it, with no header and light
    only ([khe-study ADR-0009](https://github.com/khelias/khe-study/blob/main/docs/decisions/0009-nupukas-one-lit-shell.md)).
    His face and voice stay in that app, so the rooms menu has his name with a mark without a face.

## Alternatives considered

- **A stricter `DESIGN.md`, a gate script or Stylelint:** agents skip
  documents, no CI runs a script, Stylelint adds dependencies, lacks emoji rules.
- **One look for every app, with an exception for each that differs:** most
  apps ended up excepted, and each new look was an edit here.
- **Always hide the header on products, or a parameter on frame links:** a
  visitor loses the way between rooms, or a copied link opens the frame.

## Consequences

- A new room, accent or check rule is a `khe-ui` release plus each app's
  bump, which may raise a baseline; it does not reach Unejänku's family build.
- The check reads source, not rendering: a centred hero stays for review, as
  does `khe-home-assistant`, whose npm project builds only the 3D card.
- An app with its own look can drift from the family; it still honours reduced
  motion and transparency. No referrer: the product view; no Popover API: the mark alone.
- Revisit when a room needs its own menu links, the menu outgrows nine boxes, or
  two rooms need the same state colours (then shared tokens).
