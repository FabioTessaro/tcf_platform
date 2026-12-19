# Architecture Decision Records

Decisions of this repository, every deviation from a SHOULD rule of the
Platform Architecture Guide (rule `FND-GOV-004`), and the proposals that change
the guide, which lives here (rule `FND-GOV-010`). Template:
[guide/90-appendices/adr-template.md](../../guide/90-appendices/adr-template.md).

- One file per decision: `NNNN-<slug>.md`, numbered in order, never renumbered.
- An ADR cannot override a MUST rule of the guide: change the guide instead.

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-pre-production-inactive-steps.md) | Pre-production: steps with nothing to act on are inactive | accepted |
| [0002](0002-app-only-recipes.md) | Standard recipes that only apply to app repositories | accepted |
| [0003](0003-upstream-vulnerabilities.md) | Vulnerabilities in the platform image that come from Frappe | accepted |
| [0004](0004-multimodal-semantic-search.md) | Multimodal semantic search with swappable models (formerly dev environment 0006) | accepted |
| [0005](0005-search-options-and-restricted-collections.md) | Search options, bounded results and restricted collections (formerly dev environment 0007) | accepted |
| [0006](0006-release-promotion-and-rollback.md) | Releases promote the tested image; deploys can be rolled back (formerly dev environment 0008) | accepted |
| [0007](0007-core-auth-endpoints.md) | Core's auth endpoints are guest-reachable (formerly dev environment 0009) | accepted |
| [0008](0008-logging-and-guide-candidates.md) | Logging levels and format, the development reset-link log, and the last guide candidates (formerly dev environment 0010) | accepted |
| [0009](0009-guide-in-the-platform-repository.md) | The guide lives in the platform repository and is published as a website | accepted |
| [0010](0010-core-builds-infrastructure-desk-gate.md) | Core builds the infrastructure, feature apps the screens; Desk is gated | accepted |
| [0011](0011-file-storage-decisions.md) | Decisions from core's file storage | accepted |
