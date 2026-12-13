# Docs

MkDocs sites for Kratapps products, one per folder in `subsites/`.

## One Logger release notes

Every One Logger release gets a release notes PR here, after the package version
is released and the `package.env` PR in the one-logger repo is merged.

1. Branch from `origin/main`: `one-logger-<version>-release-notes`.
2. Add `subsites/one-logger/docs/docs/release-notes/<version>.md`. Follow the
   previous file: `# <version>`, `**Version ID:** 04t...` (the released version
   ID, never a beta), then the sections that apply (`Fixes`, `API`, `Internal`,
   ...).
3. Copy the same content to `latest.md`.
4. Add the version at the top of `Release Notes` in
   `subsites/one-logger/mkdocs.yml`, below `latest`.
5. State whether global signatures changed (compare against the previous
   released version).
6. Do not include customer names, org names or class names from customer
   environments.
7. Open a PR against `main`. Commit message:
   `one-logger v<version> release notes`.
