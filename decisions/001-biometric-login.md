# ADR 001: Biometric login with rotating refresh tokens, not stored credentials

**Context:** A trading company's investing app (anonymised). Lead Engineer, Aleph Labs.
**Status:** Accepted and shipped.

## Context
The app needed biometric login, plus a new rule: one active session per user across web and mobile.
The existing mobile flow passed through a middleware layer; web went straight to the user service.
Any design had to keep a password fallback and work with the existing user service.

## Options considered
1. **Store credentials on the device and replay them after a biometric check.** Simple to build, but a stolen or compromised device exposes the password.
2. **Use the existing refresh and access tokens as the biometric key.** The biometric check unlocks a refresh token held in secure device storage, which then gets a new access token.
3. **A separate biometric token bound to the device**, outside the normal session flow.
4. **Fetch a refresh token using user ID, device ID and a device public key.**

## Decision
Option 2: biometric login unlocks a rotating refresh token, which issues short-lived access tokens.
Password login stays as the fallback, and the backend separates device management from session management.

## Consequences
- **Positive:** no password is stored on the device; sessions can be revoked centrally; it follows the industry-standard token pattern, so it is easier to audit.
- **Positive:** one session model serves web and mobile, which made the single-session rule enforceable.
- **Trade-off:** the user service needed changes (a platform flag on logins, separate device handling), so it was not a middleware-only change.
- **Trade-off:** short-lived access tokens mean more refresh calls, and the mobile app must tell a normal expiry apart from being signed out by a login elsewhere.
