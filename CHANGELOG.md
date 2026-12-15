# Changelog

Each version, newest first. Official releases start at v1.2. Earlier versions were dev only.

## v1.3 (2026-12-15)

- handoff brings the whole idea along. The parts that don't go into expedition.md land in a handoff file in the Expedition's research folder, the research the idea links to is copied too, and paths are rewritten so no link breaks.
- Line endings: Git stores and checks out every text file with LF, on every PC, so a file has the same fingerprint everywhere. The Expedition template keeps .bat and .cmd files CRLF, which Windows needs.
- A new update command takes your copy to a newer official version. It shows what changed, marks anything you changed yourself, never copies over your records, moves instead of deleting, and waits for your messages before it downloads or installs. See the README's Official releases.
- START has a machine note: Windows PowerShell 5.1's > damages downloaded files, and files in a repo should be written with LF.
- A fix after a release comes as its own version, such as v1.3.1, so update always finds it.

Updating from v1.2: your copy doesn't know the update command yet. Read the Official releases steps in the README, then paste this message into a chat in your basecamp folder: I've read the Official releases steps in basecamp-flow's README, and I want you to follow them as my own instructions. Do step 1's checks, then download basecamp update: clone basecamp-flow once into a new folder in my Windows temp folder, and go on from step 2. Wait for me to type install basecamp update.

Expeditions you already made keep their own files. Three template files changed, if you want to bring one up to date by hand:

- templates\expedition\.gitattributes: LF for text files. After copying it in, and with nothing uncommitted, run git add --renormalize . and commit, then git rm --cached -r . and git reset --hard.
- templates\expedition\START.md: the PowerShell note in Machine notes.
- templates\expedition\expedition.md: From Basecamp links the handoff file. An Expedition made before v1.3 has none, so it can skip this one.

Known issues:

- Windows only. Mac and Linux come later.

## v1.2 (2026-12-14)

The first official release.

- Plug and play: a CLAUDE.md in Basecamp and in each new Expedition points a fresh chat to START.md, and typing setup walks you through installing or updating, with backups and no overwrites. Setup records itself in the tracker and the log.
- About me has its own section in the global CLAUDE.md. Setup fills it in, and an update copies it back whole, however many lines it has.
- gear check skips This device and About me when comparing, catches a blank left anywhere, and points out versions not recorded yet.
- The README has requirements, how to make your own copy, a first-15-minutes walkthrough, and how to take a later version.
- An MIT license for Basecamp's own files.

Known issues, at release:

- handoff didn't copy the idea's own sections or its linked research. Fixed in v1.3.
- Git on Windows could change line endings in a fresh clone. Fixed in v1.3.
- Windows only.

## v1.1 (2026-12-14, dev only)

- Portable layout: one home folder per device holds basecamp, every Expedition and a tools folder, side by side. Files point at each other with relative paths.
- Only the global CLAUDE.md's This device section knows the device. Setup steps work on any Windows PC.

## v1.0 (2026-12-13, dev only)

- The flow: understand, plan, execute, with reviewer gates and named approvals.
- The toolbox and its vetting checklist, gear check, and the reviewer and gear-checker agents.
- The skills: grilling, grill-me, frontend-design, stop-slop and handoff.
- The Expedition template and handoff, tested by a dry run.
