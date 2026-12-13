# Customer Application Foundation and End-to-End Authentication Verification

Engineering journal for December 7–12, 2026.

## Parallel development

BOL established a customer application foundation alongside continued infrastructure security hardening. The customer application is developed separately from the public prototype, and its code is not included in the public prototype checkout. The application displays synthetic file listings scoped to the authorized account. This work used no real customer files or distributed storage.

The foundation includes invitation-based authorization and server-side sessions. Sign-in uses an established external identity provider using OpenID Connect (OIDC), Authorization Code with PKCE, and multi-factor authentication.

## Authentication milestones

**December 10, 2026 — First successful end-to-end sign-in to the BOL Customer App using the founder's test account in a controlled local development environment.**

The founder enrolled an authenticator application and accessed the protected My Files interface.

**December 12, 2026 — B3B.3 Controlled Local Authentication and Synthetic Account Isolation Verification formally accepted and closed.**

The controlled campaign verified a repeat MFA challenge, application denial of an authenticated but uninvited identity, logout with server-side revocation, and denial of protected access after logout. Two authorized test identities could each see their own synthetic file listings. Neither could see the other's listings. The final automated regression suite passed in full.

## Toward a controlled private beta

The milestone covers controlled local authentication and synthetic account isolation. Hosted deployment, live storage integration and isolation verification, infrastructure security hardening, and broader certification remain future work. The first 20 invited testers remain the objective for a future controlled private beta.

[Public prototype README](../../README.md) · [Previous engineering journal](2026-11-23_security_hardening_checkpoint.md)
