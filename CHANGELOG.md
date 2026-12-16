# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This repository has no `vX.Y.Z` release tag yet. The notes below summarize `main`.

## [Unreleased]

### Added

- Meerkat adoption statistics page, with a weekly workflow that refreshes the public metrics snapshot.
- Open Graph, Twitter card, JSON-LD, `robots.txt`, and `llms.txt`.
- Worked ice-analysis examples, and a Diataxis layout for tutorials, how-to, explanation, and reference.
- seams-core 2.14.0 CLI and binding pages, including per-atom output, signature guests, shell rings, and IceFeaturizer columns in `feature_names` order.

### Fixed

- Fingerprint `--library` accepts one file and the earlier comma-separated list, and each library is read at the hop count it was built with.
- Lua cages pass type 2 through on the nucleation dump.
- Lychee checks the source Markdown, and the GNU FDL licenses URL is allowlisted.

### Changed

- Antics analytics on the published site.
- Repository links point at the d-SEAMS organisation.
- Community pages moved out of the main learning path, and the 2020 SQM plan is archived as a course artifact.
- Documentation checks run on the uv lock, with a monthly dependency update for actions and the lockfile.

### Earlier history

The first commits created the MkDocs site, the license, the style guide, and the initial Lua, Python, and example pages. Those subjects used `<area>: <summary>` rather than Conventional Commits.
