# Learnings: architect

## Codebase Patterns
- Project is Jira-only (Atlassian REST API v3); a GitHub Issues provider was built and reverted (2026-06-30) — do not reintroduce `src/github/` without an explicit decision to re-add that provider
- Single entry point: `src/index.ts`, single bin command `shoal`
- The spec (`shoal-jira-spec.md`) is the authoritative design reference for Jira behavior

## Gotchas
- The old team.yaml described a hosted server with deploy infra (Dockerfile, auth layer, HTTP routing) — that vision was abandoned; the project is local stdio only
- `createJiraIssue` must never use retry logic — Atlassian's double-create bug (#132) is caused by double-invocation
- CLAUDE.md's `## Project layout` tree orders `src/tools/` entries by registration order in `src/jira/server.ts`, not alphabetically, and only lists registered MCP tools — non-tool helper modules (`adf-utils.ts`, `errors.ts`, `issue-fields.ts`, `issue-type-hints.ts`, `pagination.ts`) are intentionally omitted, not a gap (added: 2026-07-14, dispatch: implement-subtask-type-hints)
- A worktree can have a stray untracked `node_modules/` that `git check-ignore` reports as not ignored (no matching gitignore rule in that worktree) — stage explicit paths (`git add CLAUDE.md`), not `git add -A`, to avoid accidentally committing it (added: 2026-07-14, dispatch: implement-subtask-type-hints)

## Preferences
- (none yet)

## Gotchas (continued)
- `tsc` preserves a leading shebang line verbatim on emit into `dist/`, but does not carry over or set the executable permission bit — a fresh build always produces `dist/index.js` as `-rw-r--r--`. A bin entrypoint needs an explicit `chmod +x` appended to the build script (`"build": "tsc && chmod +x dist/index.js"`), not just the shebang line (added: 2026-08-05, dispatch: 1.1.0-release-prep)
- A missing shebang on a Node bin entrypoint doesn't fail with a Node error — the OS falls back to shell interpretation (ENOEXEC → bash), producing a confusing `import: command not found` rather than any hint the shebang is the actual problem (added: 2026-08-05, dispatch: 1.1.0-release-prep)

## Cross-Agent Notes
- (none yet)
