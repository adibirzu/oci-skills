# HANDOVER.md - adibirzu/oci-skills

## 2026-12-07 status snapshot

Verified against origin/main at `ebe7c07b5e9c` on 2026-12-07.

## Development workflow

Start from a fresh checkout of `main`. Follow the repository's validation instructions and submit changes for review. Use synthetic data for examples and live validation.

## Authoritative files

| File | Purpose |
| --- | --- |
| [README.md](README.md) | Project overview |
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Installation and basic verification |
| [docs/SKILL_CATALOG.md](docs/SKILL_CATALOG.md) | Supported skills |
| [docs/INSTALL_ROLLBACK.md](docs/INSTALL_ROLLBACK.md) | Rollback and removal |

## Recently landed on main

- #58 added a package checksum manifest and delivery gate.
- #57 replaced retired Oracle documentation links.
- #56 added package and SBOM freshness checks.

## Currently open PRs

The open PR query returned no results at verification time.

## What remains to be done

- Run `make check` before publishing a package. Verify the manifest covers the package being delivered.
- Review the directory-listing proposal in [issue #42](https://github.com/adibirzu/oci-skills/issues/42).
