# Upstream sync blocked (2026-12-28)

DO NOT MERGE. This note exists only so a draft PR can report a blocked sync
(issues are disabled on this repository).

Still blocked by upstream commit 180f121 ("chore: remove server source; repo
now holds plugins and docs (#316)"), which deletes `plane_mcp/`, `tests/`,
packaging, Dockerfile and build workflows. The earlier report is draft PR #5.

New since then: upstream d2594db ("feat: add a Claude plugin (#326)"), which
only adds `claude/` and touches README/CONTRIBUTING. It does not change the
decision. See the PR body.

- Fork head: 3f6d1db8a9ee3a356a6636c7c36451cf0f2a813f
- Upstream tip: d2594db0a95b8b98f43cbd06522a36c7a7ff23b6
- Run: https://github.com/walzen-group/plane-mcp-server/actions/runs/52324592772
