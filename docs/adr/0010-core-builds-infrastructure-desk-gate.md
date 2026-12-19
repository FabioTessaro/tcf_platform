# 0010 · Core builds the infrastructure, feature apps the screens; Desk is gated

- Status: accepted
- Date: 2026-12-19
- Deciders: repository owner
- Guide version: 2.4.0
- Rules concerned: SYS-APP-003, SYS-APP-004, SYS-APP-010 (new), SYS-ACC-007, SYS-ACC-008 (new),
  SEC-MOD-007 (new), FND-CONF-007 (new), SEC-AUD-011, DOM-PTY-011; open decision 17 (new)

## Context

Core already holds the audit trail, the party model and the classification levels. The next
candidates for core were the auditors' reports (SEC-AUD-011) and admin pages for Party Types and
Identifier Types (DOM-PTY-011), which would be core's first screens beyond the portal shell.

The owner wants core to build only the infrastructure, and every screen people work with to come
from a feature app: an administration and audit app for auditors and admins, and business apps
(a CRM, for example) for business work on parties. Everything shown in Desk should come from
feature apps too. Users should not reach Desk at all until a feature app gives their role
something to do there.

Simply switching off Frappe's *Desk access* flag on core's roles does not work. Frappe derives the
user type from it: a user whose roles all lack the flag becomes a Website User, and the platform
treats every Website User as an external party contact (SEC-MOD-003, SYS-ACC-005, SEC-MOD-020). An
employee holding only Auditor would be treated as a supplier's contact.

Frappe 16 serves Desk at `/desk`; `/app` only redirects there. The guide still said `/app`.

## Decision

- **Core shows only the portal shell** (SYS-APP-003): sign-in and password pages, launcher,
  account menu, error pages, shell feedback. Screens for core's primitives and services come from
  feature apps. **Core adds no curated Desk UI** (SYS-APP-004); its doctypes stay reachable
  through Frappe's own Desk pages as the System Manager's fallback.
- **`<governance-app>`** (SYS-APP-010, SHOULD): one feature app for administration and audit
  screens. Business work on parties belongs to business apps such as a CRM.
- **Desk gate** (SYS-ACC-008): apps list the roles they give Desk screens in `desk_roles`; core's
  request guard sends other System Users from Desk to the portal. System Manager and Administrator
  always enter. The flag keeps marking employees (SEC-MOD-007), so their user type does not change.
- **Delegated rules** (FND-CONF-007): a rule whose user-facing part belongs to a feature app is
  listed as delegated in the infrastructure repository's conformance file, naming the app. It does
  not block that repository; it stays open for the platform until the app is in `platform.lock`.
  SEC-AUD-011 and DOM-PTY-011 name `<governance-app>`.
- **Desk path:** `/desk` (with `/app`) in the glossary, SYS-ACC-007 and the registry manifests.
- **Open decision 17:** whether to hide Frappe's and core's doctypes from Desk search for everyone
  but System Managers.

## Consequences

- Core's Auditor and Party Manager roles keep Desk access but their holders cannot enter Desk until
  `<governance-app>` lists them in `desk_roles`. Core needs the gate in its request guard, the
  `desk_roles` check in the `hooks_schema` contract test, and a *Delegated* section in its
  conformance file. Core is the only app and does not conform yet, so the version is minor (2.4.0)
  and core is brought in line in its next change.
- The auditors' reports and the reference-list admin pages are no longer core's open work; they
  are `<governance-app>`'s, which is expected to be the first feature app.
