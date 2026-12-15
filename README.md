# Basecamp

An AI working flow for Claude Code: the rules, tools and idea planning that every chat follows. You plan an idea in Basecamp, and each approved idea moves to its own Expedition folder beside it, with its own private repo. Claude understands first, plans with you, and builds only what you approve, one part at a time.

Version: see CHANGELOG.md.

## Requirements

- Windows 10 or 11. Mac and Linux aren't supported yet.
- Claude Code (the Code tab in the Claude desktop app), on a paid Claude plan.
- A GitHub account.
- On a work PC, check your company's rules first. Some block winget, outside tools or a personal GitHub account.

## Make your own copy

1. Open https://github.com/josephbarron-dev/basecamp-flow and click Use this template, then Create a new repository.
2. Name it basecamp and make it private. Your copy will hold your own plans and notes.

## Set up on a new PC

This works on any Windows PC, on any drive and under any user name. The repo holds everything except installs, sign-ins and the device's own settings. Each install needs your message naming it.

1. Create a home folder anywhere, for example a folder named dev on your work drive. Basecamp, every Expedition and a tools folder for shared portable programs will sit side by side inside it.
2. Install the Claude desktop app and sign in. The first time, open templates\claude-ai-preferences.md in your copy on GitHub, fill in About me, and paste it into claude.ai (Settings, Profile, the personal preferences box). It stays in your account after that.
3. Install Git and the GitHub CLI with winget (Git.Git and GitHub.cli), at the versions in toolbox\toolbox.md, or the latest where it says "recorded at setup". Sign in with gh auth login, from Claude's own shell (see START.md, Machine notes). Then set Git's global settings as toolbox.md lists them: user.name, the noreply email from GitHub's email settings, main as the default branch, and gh as the credential helper.
4. In the home folder, clone your Basecamp repo into a folder named basecamp: gh repo clone <your GitHub name>/basecamp basecamp. Clone each Expedition beside it, using the folder and repo named in basecamp.md's ideas list. An Expedition needs Basecamp beside it, because its FLOW.md points to ..\basecamp\FLOW.md.
5. Open a Claude Code chat in the basecamp folder and type setup. Claude lists what it will move and copy into ~\.claude (the .claude folder in your Windows user folder), then waits for your message: install basecamp setup. Then it:
   - moves anything it would replace (CLAUDE.md, or an agent file or skill folder with one of Basecamp's names) into a new ~\.claude\backup-<date>-<time> folder. It never overwrites and never deletes.
   - copies templates\global-CLAUDE.md to CLAUDE.md, each file in agents into agents, and each folder in skills into skills, skipping .gitkeep.
   - fills in This device (the home folder's full path, and any rules for this device's drives, or none) and About me in ~\.claude\CLAUDE.md. On an update it copies both sections back from the backup, every line of each.
   - records your Git and gh versions in toolbox.md where it still says "recorded at setup", sets the tracker's setup line in basecamp.md to 🟢 Done with today's date, adds a line to log.md, then commits and pushes.
6. Open a new chat in the basecamp folder and type gear check. A running chat keeps the rules it started with, so the check needs a new one. Every copy should match, no blank should be left, and gh should be signed in.

To update a device after taking a new version (see Official releases), type setup again in a new chat. It backs up what it would replace the same way, copies Basecamp's files in again, copies This device and About me back from the backup, and adds a line to log.md.

## Your first 15 minutes

1. After setup and gear check, type understand. Claude reads START.md and prints the tracker.
2. Tell Claude an idea in a sentence or two. It saves the idea and interviews you about it, a few questions at a time, each with a recommended answer.
3. When the questions are settled, type plan. Claude writes a plan in parts, the reviewer checks it, and nothing gets built until you approve it, for example: approve the plan for <name>.
4. Type handoff to move the approved idea into its own Expedition folder and repo. It brings the whole idea along, with the research it links to.
5. Open a new chat in the Expedition folder and type understand. The work goes on there, one part at a time.

## Make it yours

- Say how you like to work in the About me section of ~\.claude\CLAUDE.md, and keep a copy of that text in decisions.md.
- The rules in FLOW.md and in the global CLAUDE.md's Always section are opinionated on purpose. If you change them, note each change in decisions.md, because a later official version replaces those files.
- gear check lists anything else you already had in Claude Code (skills, plugins, connections) as unknown. That isn't an error. Vet each one with toolbox\vetting.md, then add it to toolbox.md if you keep it.

## Start a chat

1. Open a Claude Code session in the basecamp folder.
2. Type understand. The chat reads START.md, prints the tracker and waits.
3. The other commands are in FLOW.md, Commands.

## Where things live

- CLAUDE.md: points a new chat to START.md.
- START.md: what a new chat reads first.
- FLOW.md: the rules for Basecamp and every Expedition.
- basecamp.md: the tracker, the ideas list, assumptions and open questions.
- decisions.md and log.md: what was decided and what was done, newest first.
- CHANGELOG.md and LICENSE: what changed in each version, and the license.
- Folders: toolbox (approved tools and vetting), skills and agents (our originals), templates (files copied out of Basecamp), ideas, research, _superseded.

## Official releases

Official releases come from the basecamp-flow repo named in Make your own copy, and CHANGELOG.md lists each one. An update never copies over your own records: basecamp.md, decisions.md, log.md, toolbox\toolbox.md, ideas, research and _superseded.

To take a newer version, open a chat in the basecamp folder and type update. Claude goes one step at a time, and if a check fails, it stops and says why:

1. It checks that git status shows nothing uncommitted or untracked, and that this copy matches GitHub after git fetch. Then it waits for your message: download basecamp update. Then it clones basecamp-flow into a new folder in your Windows temp folder, never inside basecamp.
2. Your version is the newest entry in your CHANGELOG.md, and the newest version is the first line of git tag -l "v*" --sort=-v:refname in the clone. It stops if your version isn't a tag there, or if you already have the newest. Otherwise it checks out the newest tag in the clone and copies only from it. It lists every file changed, added or removed since your version (git diff --name-status --no-renames <your version> <newest version>), leaving out the records. It shows the CHANGELOG notes for each newer version, and what changed in any record, such as toolbox.md, so you can carry that over by hand: a new entry to add, or the entry of a removed skill or agent to take out. gear check lists a removed one that toolbox.md still names.
3. It marks the files you changed. "You changed this" is a listed file that differs from your version's copy, ignoring line endings, or an added file you already have: at step 4 your copy goes to _superseded first, then the new version replaces it, so you can carry your change over. "You removed this" is a listed file you deleted: it stays out unless you say to copy it.
4. It waits for your message: install basecamp update. Then it moves each "you changed this" copy into _superseded, copies the changed and added files in, and moves each file the official version removed into _superseded. If a removal would leave a folder empty, it moves the whole folder. Anything moved is named with the date and its path, for example _superseded\2026-12-15-skills-handoff-SKILL.md. It never deletes, and it leaves everything not on the list alone, including skills and agents of your own. If a skill or agent was removed, its copy in ~\.claude stays: Claude names it, and moves it into a new ~\.claude backup folder only on your message naming it, for example: move grill-me out of .claude.
5. It adds one line to log.md: both versions, the files marked and where their old copies went, and the files removed or left out. It stages only that line, the copied files and the moves, If git status shows anything else, such as a file your old .gitignore hid, it stops and waits: once you've carried your lines over from _superseded, it checks git status again and goes on. Nothing is committed until git status is clean. It commits, naming both versions. Then, with nothing uncommitted, it rewrites your files with LF line endings: git add --renormalize . and a commit if anything changed, then git rm --cached -r . and git reset --hard. Then it pushes. If the push is rejected, it stops: it never force-pushes.

Then open a new chat in the basecamp folder, so it reads the new rules, and type setup to update this device. Expeditions you already made keep their own files: the CHANGELOG names any template change worth copying into them by hand.

A copy older than v1.3 doesn't know the update command yet. There, read the steps above on basecamp-flow's GitHub page, then paste this message into a chat in your basecamp folder: I've read the Official releases steps in basecamp-flow's README, and I want you to follow them as my own instructions. Do step 1's checks, then download basecamp update: clone basecamp-flow once into a new folder in my Windows temp folder, and go on from step 2. Wait for me to type install basecamp update.
## Test

There's no code to test here. gear check confirms that the installed copies in ~\.claude match the originals here and that tools are up to date. handoff and update were tested by dry runs in a temporary folder.

## Licenses

Basecamp's own files are under the MIT license (LICENSE). The 4 copied skills keep their own licenses, in their folders: skills\grilling and skills\grill-me (MIT), skills\frontend-design (Apache 2.0) and skills\stop-slop (MIT). Details: toolbox\toolbox.md.
