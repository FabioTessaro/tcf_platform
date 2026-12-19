# 0009 · The guide lives in the platform repository and is published as a website

- Status: accepted
- Date: 2026-12-19
- Deciders: repository owner
- Guide version: 2.3.0
- Rules concerned: FND-GOV-006, FND-GOV-010, DEL-TOOL-004; guide 500, 504; open decision 6

## Context

The guide started in the development-environment repository (`tcf_frappe_dev`,
`architecture/`) because no platform repository existed. Guide 500 and open decision 6 always
meant it to move to `platform` and be published with MkDocs. Until then its versions were not
tagged (FND-GOV-006): the guide changed every few days and a tag in the development
environment would have had to move with it.

## Decision

- The guide lives in `guide/` of this repository. Its history comes with it: the commits that
  touched `architecture/` in the development environment were rewritten to the guide's root and
  merged here as a subtree. `git log fe053ed` shows them.
- The guide's ADRs live in this repository's `docs/adr/` (FND-GOV-010). ADRs 0006–0010 of the
  development environment, which changed the guide, are 0004–0008 here, each noting its old
  number. The development environment keeps a pointer file under each old number. Its other
  ADRs (0001–0005) decide how the development environment works and stay there.
- Each version is tagged `guide-vX.Y.Z` on the commit that releases it. **CD · Guide · Tag &
  publish site** runs `just tag-guide` once level 1 passes on `main`: it tags the version in
  `guide/README.md` unless that tag exists. The first tag is `guide-v2.3.0`; earlier versions
  stay untagged.
- The same workflow builds the website with MkDocs and the Material theme (`mkdocs.yml`,
  `just docs`, strict) and publishes it to GitHub Pages. Level 1 (`just ci`) runs the guide
  check (`just check-guide`) and the strict build on every pull request. MkDocs and the theme
  are pinned in the CI image; `just docs-serve` runs the same versions on the host.
- The PDF and EPUB book is built here too (`just book`, on the host: it runs pandoc in Docker).
- The development environment keeps no copy. It reads the guide from its `platform/`
  checkout. A new platform made by `new-platform.sh` starts with the guide of the latest
  `guide-v*` tag of its upstream.

## Consequences

- A guide change is a pull request on this repository. A change that also touches an app or
  the development environment is two pull requests, the guide first.
- Repositories that cite a guide version can point at a tag and at a stable web page.
- Material for MkDocs announced its end of life for May 2027, with Zensical as its successor,
  which reads the same `mkdocs.yml`. Replacing it is a toolchain change (504): decide before
  then.

## Review

Before May 2027 (the theme's end of life), or when the guide moves to another host
(open decision 7).
