# ReoOS-Repository

Package recipes (`ReoAPI = 2`), templates, kernel configs, and patch series for ReoOS.

## Channels
- `core/` — base system packages and kernels (must not depend on `extra/` or `testing/`)
- `extra/` — desktop, userland, and optional driver packages
- `testing/` — staging area before promotion to `core/` or `extra/`

Binary `.reopkg` and signed `.reorepo` catalogs are published via GitHub Releases, not committed to Git.
