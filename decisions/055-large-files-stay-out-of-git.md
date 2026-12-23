# ADR-055: Large files stay out of git, private ones on the homelab and public ones on releases

- **Status:** Accepted (2026-12-23)
- **Related:** [ADR-043](043-household-parts-are-public-source-built-into-khe-sites.md) (the parts and their private record), [ADR-031](031-stories-public-app-private-stories-audio-outside-git.md) (story audio already lives outside git), [ADR-023](023-agent-pushes-where-its-session-allows.md) (the agent's key on docker-vm)

## Context

Git keeps every version of a file for good. Sliced print files and downloaded
models made the private workshop record grow fast enough to reach GitHub's
advised size within months, and a slice can be made again from its sources.
The estate has a homelab with disk to spare, a tightly limited way for the
agent to reach it, and GitHub releases for files that are public anyway. The
terms of the free CDN tier in front of khe.ee keep video and large files off it.

## Decision

1. **Git takes no large file.** The workspace's commit gate refuses a file over
   its size limit ([commit gate](https://github.com/khelias/khe-workspace/blob/main/docs/commit-gate.md)).
2. **Private slices and downloaded models go to a store on the homelab,** never
   served and never copied offsite, reached by the agent's verbs on docker-vm.
   Our own sources, models and records stay in git, as does a slice kept as
   proof of a print, packed. So the store holds only what
   can be sliced or downloaded again.
3. **A public print file that outgrows git goes to a GitHub release** of its
   repo, and the page links there. A film goes to YouTube, but a page's own short clips stay with the page. Neither passes
   through the homelab.
4. **We revisit an object store** when something other than an agent session
   must write large files.

## Alternatives considered

- **An object store on the homelab** (versitygw, Garage). A service to run,
  update and back up for files only one writer makes.
- **Git LFS.** A second quota on GitHub, and history still grows in the LFS
  store.
- **One store for public and private files.** It would put public downloads
  behind the homelab's connection or the CDN terms.

## Consequences

- A file in the store has no offsite copy: losing the disk costs a re-slice or a
  download.
- The agent's key on docker-vm gains its first verb that deletes, bounded to one
  named file whose hash the caller must give.
- The record in git names each stored file and its hash, so a missing or changed
  one shows.
- Public release files are as permanent and visible as the repo itself.
