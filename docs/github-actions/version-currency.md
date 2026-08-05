# GitHub Actions version currency

## actions/checkout

- Verified latest stable major: **v7** (patch `v7.0.1`, released 2026-07-17), marked "Latest" on the releases page.
- Checked against: https://github.com/actions/checkout/releases and https://github.com/actions/checkout/tags
- v7 breaking change: blocks checking out fork PRs by default for `pull_request_target` and `workflow_run` events (safer pwn-request defaults). Shoal's workflows only trigger on `push` and `pull_request` — neither uses `pull_request_target` or `workflow_run` — so this change does not affect this repo. Re-check this if either workflow ever adds one of those triggers.

## actions/setup-node

- Verified latest stable major: **v7** (`v7.0.0`, released 2026-07-14), marked "Latest" on the releases page.
- Checked against: https://github.com/actions/setup-node/releases and https://github.com/actions/setup-node/tags
- v7 migrated the action to ESM and removed the `NODE_AUTH_TOKEN` export. Shoal's workflows don't reference `NODE_AUTH_TOKEN`, so this is a no-op here.
- `node-version: 22` was left unchanged in both workflows — `package.json`'s `engines.node` is `>=22`, and Node 22 is confirmed still in Maintenance LTS (EOL 2027-04-30) as of the 2026-08-05 check, so it isn't stale.

## Gotcha

WebFetch against `github.com/actions/setup-node/releases` initially reported the latest as `v7.0.0` dated "July 14, 2024" — a wrong year. Re-verifying via WebSearch and via `/tags` (not `/releases`) on both repos surfaced consistent 2026 dates and confirmed v7 as current for both actions. Don't trust a single WebFetch summarization pass on a releases page without cross-checking the date; GitHub release pages don't always get the date parsed correctly by the summarizer.

Date checked: 2026-08-05.
