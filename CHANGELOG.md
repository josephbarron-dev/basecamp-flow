# Changelog

Each version, newest first. Official releases start at v1.2. Earlier versions were dev only.

## v1.2 (2026-12-14)

The first official release.

- Plug and play: a CLAUDE.md in Basecamp and in each new Expedition points a fresh chat to START.md, and typing setup walks you through installing or updating, with backups and no overwrites. Setup records itself in the tracker and the log.
- About me has its own section in the global CLAUDE.md. Setup fills it in, and an update copies it back whole, however many lines it has.
- gear check skips This device and About me when comparing, catches a blank left anywhere, and points out versions not recorded yet.
- The README has requirements, how to make your own copy, a first-15-minutes walkthrough, and how to take a later version.
- An MIT license for Basecamp's own files.

Known issues:

- handoff doesn't copy the idea's own sections or its linked research yet, so copy them by hand. Due in v1.3.
- Git on Windows can change line endings in a fresh clone, so file fingerprints can differ between PCs. gear check compares copies on the same PC, so it isn't affected. Due in v1.3.
- Windows only. Mac and Linux come later.

## v1.1 (2026-12-14, dev only)

- Portable layout: one home folder per device holds basecamp, every Expedition and a tools folder, side by side. Files point at each other with relative paths.
- Only the global CLAUDE.md's This device section knows the device. Setup steps work on any Windows PC.

## v1.0 (2026-12-13, dev only)

- The flow: understand, plan, execute, with reviewer gates and named approvals.
- The toolbox and its vetting checklist, gear check, and the reviewer and gear-checker agents.
- The skills: grilling, grill-me, frontend-design, stop-slop and handoff.
- The Expedition template and handoff, tested by a dry run.
