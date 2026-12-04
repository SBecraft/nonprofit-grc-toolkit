# HANDOFF

Current state of the toolkit and next steps, for whoever (human or Claude) picks this up next.

## Status — 2026-12-04

- Repo initialized on `main` with remote `origin` → https://github.com/SBecraft/nonprofit-grc-toolkit.git
- Submodules added:
  - `nonprofit-policy-builder`
  - `nonprofit-cyber-report`
- `README.md`, `CLAUDE.md`, and `HANDOFF.md` created.
- First commit made and pushed to GitHub (`origin/main`).
- GitHub security settings enabled on all three repos (toolkit, policy-builder, cyber-report):
  - "Protect main" ruleset (blocks force-push and branch deletion)
  - Private vulnerability reporting
  - Dependabot alerts and security updates
  - Secret scanning + push protection (already on)

## Next steps

- [x] Push to GitHub: `git push -u origin main`
- [ ] Add a repo description and topics on GitHub
- [ ] Add a LICENSE
- [ ] Add new GRC tool repos as submodules as they are built (see CLAUDE.md for the checklist)
- [ ] Enable two-factor authentication on the GitHub account (passkey or authenticator app)
- [ ] **Later, if needed:** add `.github/dependabot.yml` to a tool repo once it has npm dependencies or GitHub Actions workflows. Not added yet because neither tool repo currently has any (no packages in `package.json`, no CDN/vendored libraries, no workflow files), so it would have nothing to update. Add it in the tool's own repo, not via the submodule folder here.

## Notes

- Clone with `--recurse-submodules` or the tool folders will be empty.
