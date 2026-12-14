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

To update a device after taking a new version, type setup again. It backs up ~\.claude\CLAUDE.md the same way, copies the changed files, copies This device and About me back from the backup, and adds a line to log.md.

## Your first 15 minutes

1. After setup and gear check, type understand. Claude reads START.md and prints the tracker.
2. Tell Claude an idea in a sentence or two. It saves the idea and interviews you about it, a few questions at a time, each with a recommended answer.
3. When the questions are settled, type plan. Claude writes a plan in parts, the reviewer checks it, and nothing gets built until you approve it, for example: approve the plan for <name>.
4. Type handoff to move the approved idea into its own Expedition folder and repo. Known issue: handoff doesn't copy the idea's own sections or its linked research yet (see CHANGELOG.md), so copy those by hand.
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

Official releases come from the basecamp-flow repo, and CHANGELOG.md lists each one. To take a later version, copy its changed files into your copy, commit, then type setup to update this device. Your own records are never among them: basecamp.md, decisions.md, log.md, toolbox\toolbox.md, ideas, research and _superseded. For toolbox.md, add any new entries by hand.

## Test

There's no code to test here. gear check confirms that the installed copies in ~\.claude match the originals here and that tools are up to date. handoff was tested by a dry run.

## Licenses

Basecamp's own files are under the MIT license (LICENSE). The 4 copied skills keep their own licenses, in their folders: skills\grilling and skills\grill-me (MIT), skills\frontend-design (Apache 2.0) and skills\stop-slop (MIT). Details: toolbox\toolbox.md.
