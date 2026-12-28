# ADR-055: Large files stay out of git, private ones on the homelab and public ones on releases

- **Status:** Accepted (2026-12-28)
- **Related:** [ADR-056](056-the-workshop-publishes-its-own-rooms.md) (the parts and their private record), [ADR-031](031-stories-public-app-private-stories-audio-outside-git.md) (story audio already lives outside git), [ADR-023](023-agent-pushes-where-its-session-allows.md) (the agent's key on docker-vm)

## Context

Git keeps every version of a file for good. Sliced print files and downloaded
models made the private workshop record grow fast enough to reach GitHub's
advised size within months. A slice can be made again from its sources; the
proof of a print and a model finished by hand cannot.
The estate has a homelab with disk to spare, a tightly limited way for the
agent to reach it, and GitHub releases for files that are public anyway. The
terms of the free CDN tier in front of khe.ee keep video and large files off it.

## Decision

1. **Git takes no large file.** The workspace's commit gate refuses a file over
   its size limit ([commit gate](https://github.com/khelias/khe-workspace/blob/main/docs/commit-gate.md)).
2. **The private workshop's large files go to a store on the homelab,** never
   served, copied offsite every night and reached by the agent's verbs on
   docker-vm: slices, downloads, and our own models, plates and proofs of a print
   once they are large. Sources, records and small files stay in git. A file that
   cannot be made again leaves git only once an offsite copy holds it (amended
   2026-12-28).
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

- Losing the disk costs at most the files of the last day; the rest comes back
  from the offsite copy, which also keeps a deleted file until its next prune.
- The agent's key on docker-vm gains its first verb that deletes, bounded to one
  named file whose hash the caller must give.
- The record in git names each stored file and its hash, so a missing or changed
  one shows.
- Public release files are as permanent and visible as the repo itself.
