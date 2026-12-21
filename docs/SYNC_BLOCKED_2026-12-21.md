# DO NOT MERGE — upstream sync blocked (2026-12-21)

This file exists only so the draft PR that reports the blocked sync has a commit.
Delete it (or close the PR) once a human has decided how to proceed.

Upstream `makeplane/plane-mcp-server` commit `180f121a1c9dc5fe6fb55fca5ce4430d6be45e7b`
("chore: remove server source; repo now holds plugins and docs (#316)") removed
`plane_mcp/`, `tests/`, `pyproject.toml`, `uv.lock`, `Dockerfile`, the build/publish
workflows and `CLAUDE.md`. The server is now developed in a private upstream repository
and only published to PyPI.

Merging it would delete the fork's whole server, including the auth providers. Keeping
our side for everything would stop upstream sync for good. Choosing between those is a
decision about the fork's future, not a conflict resolution, so it needs a human.
See the PR description for options.
