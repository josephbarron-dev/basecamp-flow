---
name: handoff
description: Turn an idea whose plan was approved in Basecamp into its own Expedition folder, ready for a new chat. Use when the user types "handoff" in Basecamp (the basecamp folder in the home folder).
---

# Handoff

Creates an Expedition from Basecamp's template, fills it in, backs it up, and records it in Basecamp. It runs only from Basecamp, and it creates nothing until the user's message names the creation.

In this skill, <home> is the home folder: the folder that holds this basecamp folder. Use its full path in commands, and write it out in full for the user.

## 1. Check it's ready

Stop at the first check that fails. Say which one failed and what would fix it.

1. This chat is in the basecamp folder (it holds FLOW.md, basecamp.md and templates\expedition), and FLOW.md and basecamp.md have been read.
2. The idea is clear: the one the user named, or the only approved idea in basecamp.md's ideas list. If more than one could fit, ask which.
3. The idea has a file in ideas\ with a title, a one-line goal, who it's for, and a big-picture plan. Never guess a missing piece; ask for it.
4. Basecamp decisions.md has a line where the user approved this idea's plan in their own words, for example "approve the plan for <name>". Note that line's date.
5. The idea hasn't been handed off already: neither its ideas-list line nor its file says it was handed off.

## 2. Work out the names

- Folder: <home>\<folder>, beside basecamp, with the name in lowercase-with-hyphens, short, and taken from the idea title. It must not exist yet, and it can't be basecamp or tools.
- GitHub repo: the same name, private, on the signed-in account (gh api user gives the login). Check that it doesn't exist yet with gh repo view. If it does, stop and ask for another name.
- No repo is allowed only if the user asks for it, for example for a dry run. Then REPO is "none (no GitHub repo)".

## 3. Show the preview, then wait

Show, in plain lines:

1. The folder that will be created and the repo (private), or "no repo".
2. The filled values: title, goal, who it's for, the plan's approval date, and everything settled in Basecamp (grill decisions and plan), exactly as it will be copied.
3. The rest of the idea: the handoff file's name and the sections going into it, every research file and folder that will be copied, with its path in the Expedition, each path that will be rewritten, before and after, and any Basecamp paths written inside those research files, which are copied word for word. If a research file or folder the idea names doesn't exist in Basecamp, stop here and say so.
4. The Basecamp files that will change: the ideas-list line in basecamp.md, the idea file, decisions.md and log.md.

Then wait for the user's message naming the creation: create expedition <folder>. "yes" or "do it" is not enough, because this makes a GitHub repo. If the user changes anything, show the preview again.

## 4. Create it

Use full paths if a shell can't find them: C:\Program Files\Git\cmd\git.exe and C:\Program Files\GitHub CLI\gh.exe.

1. Copy templates\expedition from this basecamp folder to <home>\<folder>, keeping the dotfiles and folders.
2. Fill every placeholder in the copied .md files:
   - IDEA_TITLE, GOAL and WHO come from the idea file. BASECAMP_PLAN is everything settled there: each ## section whose heading starts with "Settled in grill", in file order, then the "## Big-picture plan" section, copied exactly except for paths (item 3 below). Their headings drop one level to sit under From Basecamp.
   - FOLDER and REPO come from step 2. REPO is the repo's GitHub web address.
   - IDEA_FILE is the idea file's name.
   - DATE is today (YYYY-MM-DD), and PLAN_APPROVED is the date from check 4.
   - Write the files as UTF-8 without a BOM.
3. Bring the rest of the idea, so the Expedition loses nothing:
   - The handoff file is research\<DATE>-<folder>-handoff.md in the new folder. It starts with the idea file's title line, then: "Copied word for word from ..\basecamp\ideas\<IDEA_FILE> at handoff on <DATE>, except paths, which now work from this Expedition's root. The grill decisions and the big-picture plan are in expedition.md, From Basecamp. Copied research files keep their own text, so any path inside them is read from Basecamp's root, ..\basecamp\." Then everything in the idea file before its first ## heading, after the title, then every ## section that BASECAMP_PLAN doesn't take, in file order, with their headings unchanged. Each part of the idea file lands exactly once, either here or in BASECAMP_PLAN.
   - Paths in idea files are read from Basecamp's root, and paths in an Expedition from its own root. In the handoff file and in BASECAMP_PLAN, copy each research file or folder that a research\ path names into the new folder's research folder under the same name, whole folders included, so the path works unchanged. Rewrite every path into another Basecamp folder (ideas, toolbox, templates, skills, agents or _superseded), and every bare name of a file in Basecamp's root (FLOW.md, START.md, README.md, CHANGELOG.md, basecamp.md, decisions.md or log.md) that means Basecamp's own file, not one the idea's project will have, to ..\basecamp\<path>. Copied research files stay word for word.
4. Search the new folder for "{{". Anything found means a placeholder was missed: fill it before going on. Then check that every research\ and ..\basecamp\ path in expedition.md and the handoff file resolves from the new folder's root.
5. In the new folder: git init with main as the branch, add everything, and make the first commit: "Expedition created by handoff from Basecamp".
6. With a repo: gh repo create <name> --private --source . --remote origin --push. Then confirm the repo is private (gh repo view <owner>/<name> --json visibility, read with ConvertFrom-Json) and that the remote's main matches the local commit.

## 5. Record it in Basecamp

1. basecamp.md ideas list: change the idea's line to say it was handed off on today's date, with the folder and the Expedition's status (Understand).
2. The idea file: add one line at the end saying it was handed off on today's date to the <folder> folder beside basecamp, and that the Expedition owns it from now on. Change nothing else in it.
3. decisions.md: one line with the date and the user's words that named the creation.
4. log.md: one line listing what was created and where, including the handoff file, each research file and folder copied, and any Basecamp paths inside the copied research.
5. Commit Basecamp and push, then confirm the remote matches.

## 6. Finish

- Check, then report what was confirmed: the folder exists with every template file, no placeholders are left, the handoff file and BASECAMP_PLAN together hold every part of the idea file once, every research\ and ..\basecamp\ path in expedition.md and the handoff file resolves, the first commit exists, the repo is private and matches (or "no repo"), and Basecamp is pushed.
- End with the exact next move: start a new Claude Code session and, before sending anything, change its folder to <home>\<folder>, written out in full, because the app reuses the last folder, which is Basecamp. Then type understand. The first thing it prints should be the Expedition's tracker, not Basecamp's.

## If something fails

- Follow FLOW's failure rule: quote the real error, name one cause with its evidence, propose one fix.
- Never delete or overwrite anything to get unstuck, including a half-made folder or repo. Say what exists and what's missing, and let the user decide.
- Never make the repo public. Never push to a repo that existed before this handoff.
