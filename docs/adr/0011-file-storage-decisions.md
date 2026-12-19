# 0011 · Decisions from core's file storage

- Status: accepted
- Date: 2026-12-19
- Deciders: repository owner
- Guide version: 2.5.0
- Rules concerned: BE-FILE-001, 002, 004, 005, 008, 009, DOM-CAP-021 (new); guide 208
  architecture; open decisions 18 and 19 (new)

## Context

Core built file storage (guide 208): SeaweedFS behind Frappe's File, file policies as code,
antivirus through the `virus_scanner` capability, a download route and transfers in parts. The
work met questions the guide did not answer, and the requirements of the apps expected next: PLM
(suppliers downloading STEP and PDF files), a drive, a chat, and revision-tracked Word and Excel
documents.

- BE-FILE-005 asked every feature for its own upload endpoints. Each would repeat the same
  checks: permission on the record, policy, size, type, scan, transfers in parts.
- BE-FILE-001 allowed disk storage in "development" without saying what that is.
- Frappe's sidebar attachments have no field (BE-FILE-004), and a System Manager may upload a
  website image as public in Desk, to a doctype with no policy (BE-FILE-002).
- Reading the whole object to recompute its SHA-256 on every download (BE-FILE-009) is too costly
  for CAD and FE files of gigabytes.
- Frappe's attachment code accepts only `/files/` and `/private/files/` URLs, so a separate
  download URL would break Desk attachments and email.
- The SeaweedFS endpoint the server uses is not the one browsers reach.
- Core's ClamAV provider is installed everywhere core is, but ClamAV runs only where configured;
  the capability had no way to say "installed but not available".
- Suppliers without an account, desktop sync, WebDAV and Office online editing were asked for
  but not designed.

## Decision

- **Core's file endpoints** apply the policy of the record's doctype and field (field, then
  doctype, then core's default) after a write-permission check on the record; a feature may still
  store through `sdk.files.store` from its own endpoint (BE-FILE-005).
- **Development** is a site in developer mode with no object store configured; any other site
  without one refuses uploads (BE-FILE-001).
- **Public Desk uploads** by a System Manager to a doctype without a policy use core's public
  policy (BE-FILE-002). **Sidebar attachments** are attachments without a field (BE-FILE-004).
- **Audited reads** also cover every read by an external user or an integration client
  (BE-FILE-008): supplier downloads of drawings are always on record.
- **Verification on read** compares the store's ETag with the recorded one; a daily job recomputes
  the SHA-256 of immutable objects of controlled classifications (BE-FILE-009). For transfers in
  parts the server computes the SHA-256 itself; the client's, when sent, must match.
- **The download route** answers on Frappe's own file URLs; links are signed for the store's
  browser-facing endpoint; public-class files need no permission check.
- **Revisions** are new Files held by the owning feature's revision records; objects never change
  in place. This serves PLM, drive and tracked Office documents alike.
- **DOM-CAP-021:** a provider MAY implement `available()`; when it returns `False` the fallback
  answers and the capability is not published as active.
- **Open decisions 18 and 19:** external sharing of files; desktop sync, WebDAV and Office online
  editing. Until closed: no anonymous links, no sync or editing outside the platform.

## Consequences

- BE-FILE-008 and BE-FILE-009 are stricter, which would make the version major. Core is the only
  app and does not conform yet, so the version is minor (2.5.0), as for 2.4.0 (ADR 0010).
- Features declare policies in `files.py` and rarely need upload endpoints of their own.
- Core's conformance file targets 2.5.0 and cites DOM-CAP-021 for `available()`.
