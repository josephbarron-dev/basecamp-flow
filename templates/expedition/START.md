# START: read this first

This folder is the Expedition "{{IDEA_TITLE}}" ({{FOLDER}}), in the home folder beside basecamp. Basecamp is ..\basecamp.

## Read in this order, and only this much

1. ..\basecamp\FLOW.md, all of it. These are the rules.
2. FLOW.md in this folder: the extra rules for this idea.
3. expedition.md, all of it. Its tracker is the current state.
4. decisions.md and log.md, the newest 10 lines of each. Read older lines only when a task needs them.

Don't open research, assets or src unless the task points to them.

## Then

- Check the tracker against the files and fix it if they disagree.
- Print the tracker, say in one or two lines where we are, and give the word to type next.
- Don't start any work until the user types a command (see Basecamp FLOW.md, Commands).

## Where things are

- Code: src (or the engine project; if it lives somewhere else, say where here).
- Shared portable programs, such as a game engine: ..\tools, outside every repo.
- Art, audio, photos and references: assets.
- Saved research: research.
- GitHub: {{REPO}}
- Pinned versions (engine, language, key libraries): written here during Plan.

## Machine notes

- Windows with PowerShell. Device rules are in the global CLAUDE.md's This device section. GitHub is the backup, so commit and push whenever a part or phase finishes.
- Git: C:\Program Files\Git\cmd\git.exe. GitHub CLI: C:\Program Files\GitHub CLI\gh.exe. Use these full paths if a shell says either one isn't found.
- Windows PowerShell 5.1's > and Out-File change a file's bytes, so save downloads with Invoke-WebRequest -OutFile, gh release download or Git Bash. Write files in a repo with LF line endings, since Set-Content and Out-File write CRLF.
