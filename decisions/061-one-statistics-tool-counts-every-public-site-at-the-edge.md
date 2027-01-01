# ADR-061: One statistics tool counts every public site, at the edge

- **Status:** Accepted (2027-01-01)
- **Related:** [ADR-010](010-one-host-docker-compose.md), [ADR-016](016-static-fallback-at-the-edge.md), [ADR-019](019-consent-banner-from-the-origin-root.md), [ADR-022](022-home-route-for-access-only-apps.md)

## Context

Each public site counted its visitors in its own way, or not at all: a query
over the web server's logs, sums in the snow globe's database, and a
third-party beacon for those who consent. The numbers could not be compared,
most went back 30 days, and two sites shared one.

The usual way is a script on the page that reports to a statistics tool. Under
the ePrivacy Directive such a script needs the visitor's consent, with or
without cookies ([EDPB Guidelines 2/2023](https://www.edpb.europa.eu/documents/guideline/guidelines-22023-on-technical-scope-of-art-53-of-eprivacy-directive_en)),
so it asks everybody a question and counts only those who say yes. The EU is
negotiating an exemption for measuring one's own audience; it is not law.
Whether counting by the address alone falls under the same rule, the guidelines
leave to the case (points 54 to 56): it may, when the address comes from the
visitor's own equipment.

A server already sees each page it is asked for. The sites are served from
two places, the homelab and Cloudflare Workers, but every public visit to
either passes Cloudflare.

## Decision

1. **One ready-made tool, [Umami](https://umami.is), holds the visits of every
   public site**, each site apart. It runs in the homelab behind Access. A new
   public site joins it and brings no counter of its own.
2. **Openings are counted at the edge, by one Worker.** Pages load nothing for
   it. `khe-homelab` owns the Worker, its rules and the tool:
   [notes](https://github.com/khelias/khe-homelab/blob/main/docs/operational-notes.md#umami).
3. **A page never waits for the count.** It is sent after the answer, and a
   counter that is down loses a count. The Worker's routes fail open.
4. **Only what the numbers need is sent, and no address is stored.** An
   address that is itself a key is cut before it leaves the edge. The tool
   keeps a code that changes each month in place of the visitor's address. That is
   pseudonymous, not anonymous, and the privacy pages say so, on the basis of
   legitimate interest, with how long it is kept.
5. **Visitors are not asked, and can leave.** Nothing is stored on or read from
   a visitor's device to count them, and the address arrives with any request. The
   guidelines do not rule consent out, so this is our reading, not a settled
   one. It rests on what Estonia's data protection authority does on
   [its own site](https://www.aki.ee/kupsised) (seen 2027-01-01: visits counted with the address,
   no cookies, no question) and on the
   [conditions](https://www.cnil.fr/fr/cookies-solutions-pour-les-outils-de-mesure-daudience)
   under which France's lets a site measure its own audience unasked: a code per site that
   changes, at most 25 months, nothing shared, a link that stops the counting. We
   go past those in two: links that we post ourselves carry a mark, and the tool
   shows its owner exact figures and single visits. A
   link on the privacy pages, or a browser that says it does not want to be
   tracked, leaves a visitor out; only that choice is kept on the device.
6. **What a visitor does inside a page is another question.** A script has to
   send it, so it waits for consent or for a ruling that it needs none.
   Lallipall's rounds stay as they are, sent only when a parent allows it: this tool
   sees that its page was opened, never what a child played.

## Alternatives considered

- **The tool's own script, behind the consent banner:** the least code, but
  those who decline are missing, and the banner stays.
- **Reading the web server's logs:** no code at the edge, but the sites on
  Workers have no such log.
- **A third-party service:** nothing to run, and visitors' data leaves the estate.
- **GoatCounter, Plausible:** compared in `khe-homelab`'s
  [service choices](https://github.com/khelias/khe-homelab/blob/main/docs/service-choices.md#visitor-statistics---umami).

## Consequences

- People who would have declined are now counted, without an address kept. The
  privacy page tells them so, and how to be left out.
- No visitor is counted before that page is live.
- The sites on Workers now send a count to the homelab. They do not depend on
  it: with the homelab down they open as before, uncounted.
- A Worker in front of a site spends the free daily quota. Cloudflare says a
  route that fails open then acts as if no Worker were there; for a site that
  is itself a Worker on a custom domain it does not say so outright, and we
  have not seen it happen.
- The consent banner ([ADR-019](019-consent-banner-from-the-origin-root.md))
  now asks only about Cloudflare's own analytics, which measure loading speed
  on real devices. Whether they are worth a question is decided after a week of
  both side by side.
- Home visits to `khe.ee` skip Cloudflare and are not counted. One person on
  two devices is two, and a robot that runs a whole browser is a person.
- Revisit when the EU's exemption becomes law: the tool's own script may then
  be the simpler way. Revisit point 5 if Estonia's authority or a court says that counting
  by the address needs consent; the routes come off in a minute.
