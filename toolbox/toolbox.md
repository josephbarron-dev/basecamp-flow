# Toolbox

Status: starter from the official release. Kept current by each install, each removal and each gear check.

Everything that is installed, approved, being considered, parked or rejected. Risk levels A, B and C are defined in vetting.md. gear check reads this file.

## Installed

- Git for Windows
  - Source: winget Git.Git, from github.com/git-for-windows. License GPL-2.0.
  - Version: recorded at setup.
  - Level: C.
  - Changed: C:\Program Files\Git; the system PATH; global git config (user.name, your GitHub noreply user.email, init.defaultBranch main, gh as credential helper).
- GitHub CLI
  - Source: winget GitHub.cli, from github.com/cli/cli. License MIT.
  - Version: recorded at setup.
  - Level: C.
  - Changed: C:\Program Files\GitHub CLI; the system PATH; signed in with gh auth login, with the token in the Windows credential store.
- Global CLAUDE.md (ours)
  - Original: templates\global-CLAUDE.md. Live copy: ~\.claude\CLAUDE.md.
  - Compared line by line outside This device and About me, which setup fills in.
- reviewer agent (ours)
  - Original: agents\reviewer.md. Live copy: ~\.claude\agents\reviewer.md.
  - Level: ours. Tools: Read, Grep, Glob only. Model: same as the chat.
- gear-checker agent (ours)
  - Original: agents\gear-checker.md. Live copy: ~\.claude\agents\gear-checker.md.
  - Level: ours. Tools: Read, Grep, Glob and the shell, limited by its instructions to a read-only command list. Model: Sonnet.
- grilling and grill-me skills (mattpocock/skills, MIT)
  - Source: commit 8497ce434abe59d36dc159ef47d46b4f84912c4f. Details and license in each folder's SOURCE.md.
  - Originals: skills\grilling and skills\grill-me. Live copies: ~\.claude\skills\grilling and \grill-me.
  - Level A. For the Understand phase. grilling can start on its own when you mention grilling; grill-me is typed only (/grill-me).
  - Our change: grilling caps a round at 5 questions. grill-me is unchanged.
- frontend-design skill (anthropics/skills, Apache 2.0)
  - Source: commit c82f95bc9d46711013adb11f692bcd915f559ce0. Details in SOURCE.md; the license is in LICENSE.txt.
  - Original: skills\frontend-design. Live copy: ~\.claude\skills\frontend-design.
  - Level A. Starts on its own for UI work. Best for web pages and web games; for engine UI, only the principles carry over.
  - Our change: none.
- stop-slop skill (hardikpandya/stop-slop, MIT)
  - Source: commit 8da1f030185bdfe8471220585162991eaeb970e9. Details and license in SOURCE.md and LICENSE.
  - Original: skills\stop-slop. Live copy: ~\.claude\skills\stop-slop.
  - Level A. Typed only (/stop-slop), for documents other people read: store pages, pitches, READMEs, school papers.
  - Our changes: typed only, plus one line keeping passive voice and precise terms in academic or technical writing.
- handoff skill (ours)
  - Original: skills\handoff. Live copy: ~\.claude\skills\handoff.
  - Starts when you type "handoff" in Basecamp. It turns an approved idea into an Expedition from templates\expedition, and only creates anything after "create expedition <name>".
- Built into the Claude desktop app
  - Examples: skill-creator, deep-research, code-review, security-review, simplify, and the document skills.
  - These come with the app and are updated by Anthropic. gear check lists them but doesn't vet or compare them.

## Approved, waiting for install

- None yet.

## Candidates

- None yet.

## Parked

- None yet.

## Rejected

- None yet.
