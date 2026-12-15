# START: read this first

Status: Basecamp official release (version in CHANGELOG.md).

This folder is Basecamp, the general flow. Every Expedition has its own START.md in its own folder.

## Read in this order, and only this much

1. FLOW.md, all of it. These are the rules.
2. basecamp.md, all of it. Its tracker is the current state.
3. decisions.md and log.md, the newest 10 lines of each. Read older lines only when a task needs them.

Don't open research\ or the other folders unless the task points to them.

## Then

- First check that this device is set up. It isn't if ~\.claude\CLAUDE.md is missing, has no This device section, still has a {{ blank, or names a home folder that doesn't hold this basecamp folder. Then say Basecamp isn't set up on this device yet, offer setup (FLOW.md, Commands), and wait.
- Check the tracker against the files and fix it if they disagree.
- Print the tracker, say in one or two lines where we are, and give the word to type next.
- Don't start any work until the user types a command (see FLOW.md, Commands).

## Where things are

- The home folder holds basecamp, every Expedition and tools, side by side. The global CLAUDE.md's This device section says where it is on this device, plus any rules for the device's drives.
- Basecamp: the basecamp folder in the home folder. Backed up to its own private GitHub repo (git remote -v shows which).
- Expeditions: ..\<idea-name>, beside basecamp, each with its own private repo.
- GitHub is the backup, so commit and push whenever a part or phase finishes.

## Machine notes

- Windows with PowerShell.
- Git: C:\Program Files\Git\cmd\git.exe. GitHub CLI: C:\Program Files\GitHub CLI\gh.exe. If a shell says either one isn't found, its PATH is older than the install, so use these full paths.
- Windows PowerShell 5.1's > and Out-File change a file's bytes, so save downloads with Invoke-WebRequest -OutFile, gh release download or Git Bash. Write files in a repo with LF line endings, since Set-Content and Out-File write CRLF.
- gh prompts that wait for Enter stall in the app's terminal panel. Run them from Claude's own shell instead, and give the user the one-time code to approve in the browser.
