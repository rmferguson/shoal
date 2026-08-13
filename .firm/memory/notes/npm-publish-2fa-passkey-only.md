---
name: npm-publish-2fa-passkey-only
description: npm account 2FA is passkey-only — OTP-based `npm publish --otp=` cannot be completed from a Claude Code session
metadata:
  type: feedback
---

The user's npm account 2FA accepts passkeys only, not TOTP/authenticator codes. `npm publish --otp=<code>` has no code to provide — there is no fallback code-based factor.

**Why:** npm passkey (WebAuthn) 2FA requires a browser/platform authenticator ceremony; it doesn't produce a readable code the user could pass through the CLI.

**How to apply:** When a Shoal (or other `@aquarium-tools/*`) `npm publish` hits `EOTP`, don't ask the user for a one-time code. Tell them to complete the publish from a browser, outside the Claude Code session (npmjs.com's own publish/2FA flow), then confirm success with `npm view <pkg> versions`. See also the personal-memory `npm-publishing.md` note for the rest of the publish checklist — once a package has one completed manual publish, its OIDC Trusted Publisher can be configured so future `git tag` pushes skip this entirely.
