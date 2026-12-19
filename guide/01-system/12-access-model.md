# 12 · Access model

## Purpose

Who can reach what, and the independent layers that enforce it. Details of the security model
are in [30-security-and-compliance/300-security-model](../30-security-and-compliance/300-security-model.md).

## User populations

| Population | Frappe user type | Desk | Portal | Scoping |
|---|---|---|---|---|
| Employees | System User | Only with a role an installed app gives Desk screens (SYS-ACC-008) | Yes | Roles + document permissions |
| Supplier / customer contacts, applicants, other external parties | Website User | **Never** | Yes | Roles + **party scoping** |
| Integration service accounts | Website User (API key) | Never | No (integration API only) | Party scoping + scopes |
| Guests | — | No | Login pages only | Guest API and core's auth endpoints only |

## Areas

| Area | Access |
|---|---|
| Public website | Public |
| Portal login, forgot-password and set-password | Public, guests only. Logged-in users are redirected to the launcher |
| App launcher (portal root) | Session required |
| Feature app pages | Session + role (and party type, when declared) allowed by the app's registration |
| Unknown portal routes | Guests → login; logged-in users → 404 |
| Desk (`/desk`; `/app` redirects there) | System Users with a Desk role (SYS-ACC-008); owned by Frappe |

## Rules

- `SYS-ACC-001` Inside the portal only the auth routes are public. Every other route MUST be
  protected unless explicitly marked public.
- `SYS-ACC-002` Protection MUST be enforced in three independent layers: the portal page
  controller (server redirect), the router guard (UX), and the API layer (authoritative).
- `SYS-ACC-003` After login the user returns to the remembered destination, which MUST be
  validated as an internal portal path.
- `SYS-ACC-004` Guest boot data MUST contain nothing user-specific or sensitive. The built bundle
  is public and MUST NOT contain secrets.
- `SYS-ACC-005` External users MUST be Website Users and MUST only see records of parties they are
  members of ([02-domain-foundations/21-party-model](../02-domain-foundations/21-party-model.md)).
- `SYS-ACC-006` A central request guard MUST block Website Users from Frappe's generic endpoints
  outside an allowlist ([SEC-MOD-020](../30-security-and-compliance/300-security-model.md)).
- `SYS-ACC-007` The portal path MUST NOT be `/desk` or `/app` (owned by Desk).
- `SYS-ACC-008` Desk MUST be closed to users with nothing to do there. An app lists in its
  `hooks.py` the roles it gives Desk screens (`desk_roles`). Core's request guard sends a System
  User who opens Desk to the portal unless they hold one of the installed apps' `desk_roles`, or
  are System Manager or Administrator. This is an entry gate: permissions still decide what
  anyone may read or change (SYS-PRIN-005).

## Verification

Integration tests `login-wall`, `role-guard`; backend tests on the portal page controller and
request guard (the Desk gate included); the `hooks_schema` contract test checks `desk_roles`;
e2e journeys ([40-testing/404-e2e](../40-testing/404-e2e.md)).
