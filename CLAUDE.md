# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

**Mission Ready: A Nonprofit GRC Toolkit** is an umbrella repo. It contains no application code of its own — each GRC tool is a separate GitHub repo linked here as a Git submodule.

- Remote: https://github.com/SBecraft/nonprofit-grc-toolkit.git
- Default branch: `main`

## Submodules

| Path | Repo |
|------|------|
| `nonprofit-policy-builder/` | https://github.com/SBecraft/nonprofit-policy-builder |
| `nonprofit-cyber-report/` | https://github.com/SBecraft/nonprofit-cyber-report |

## Rules

- **Do not edit code inside submodule folders from this repo.** Make tool changes in the tool's own repo, then bump the submodule pointer here.
- When adding a new tool:
  1. `git submodule add https://github.com/SBecraft/<repo>.git <repo>`
  2. Add a row to the Tools table in `README.md` (name, link, short description).
  3. Add it to the Submodules table above.
  4. Update `HANDOFF.md`.
- To bump a tool to its latest commit: `git submodule update --remote <path>`, then commit the updated pointer.
- Keep README descriptions short and plain-language — the audience is small nonprofits, not security specialists.
- Tools should stay consistent with the toolkit's shared principles: run in the browser, store/send nothing online, map to CIS Controls v8.1 IG1 and NIST CSF 2.0.
