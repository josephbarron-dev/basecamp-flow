# Source: stop-slop

- Upstream: https://github.com/hardikpandya/stop-slop (whole repo)
- Commit: 8da1f030185bdfe8471220585162991eaeb970e9 (fetched 2026-12-12)
- Vetted: 2026-12-12, level A (see toolbox\vetting.md in Basecamp). Upstream SHA-256 starts with: SKILL.md 7432A1D9EBDD42B2, references/phrases.md 4CA1B7E97123B5C6, references/structures.md FFBF1316C7FB5AAF, references/examples.md 49C592899EB4457F, LICENSE 2E2B2BEAF41CC0CE.
- Left out: README.md and CHANGELOG.md (not needed by Claude).
- Our changes to SKILL.md:
  1. Added `disable-model-invocation: true`, so it runs only when typed (/stop-slop), never on its own.
  2. Added one line under the opening: for academic or technical writing, keep the passive voice and precise terms the field expects.
- The reference files and LICENSE are unchanged.
- Updates: never automatic. Re-vet what changed before taking a newer commit.

## License (MIT; the notice is also in LICENSE in this folder)

Copyright (c) 2025 Hardik Pandya. Released under the MIT License. The full text is in LICENSE.
