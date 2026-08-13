---
name: npm-publish-2fa-passkey-only
description: npm account 2FA is passkey-only — `npm publish` must run in the user's own interactive terminal, not through Claude Code
metadata:
  type: feedback
---

The user's npm account 2FA accepts passkeys only, not TOTP/authenticator codes. The passkey ceremony needs to open a browser from an interactive terminal; run through Claude Code's Bash tool, the process ends immediately instead of completing that flow.

**Why:** the user stated this firsthand after observing `npm publish` die early when run from a Claude Code session — the browser-launch + wait-for-passkey-confirmation step doesn't work through Claude Code's non-interactive terminal.

**How to apply:** never run `npm publish` for Shoal (or other `@aquarium-tools/*` packages) from inside a Claude Code session — it will not complete. Tell the user to run it themselves in their own real terminal, where the browser can open for the passkey prompt. Confirm success afterward with `npm view <pkg> versions`. See also the personal-memory `npm-publishing.md` note for the rest of the publish checklist — once a package has one completed manual publish, its OIDC Trusted Publisher can be configured so future `git tag` pushes skip this entirely.
