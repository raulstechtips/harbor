# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add our `cnpg-cluster` chart as a dependency, so Harbor has its own CNPG cluster `harbor-cnpg-cluster` (3 instances, 5Gi data, 2Gi WAL, `max_connections` 200, default resources). Harbor now connects to `harbor-cnpg-cluster-rw`, database `app`, with the Secret `harbor-cnpg-cluster-app` that CNPG generates, over TLS with `sslmode=verify-full` and the internal CA ([DEVSECOPS-232](https://raulstechtips.atlassian.net/browse/DEVSECOPS-232)).

### Changed

- Update the `cnpg-cluster` dependency to `0.2.0-feature-devsecops-233-89f6b4c-1554b62-1`. The default `storage` and `walStorage` StorageClass is now `longhorn-storage-class-cnpg`. Existing PVCs keep their class; only new PVCs get it ([DEVSECOPS-233](https://raulstechtips.atlassian.net/browse/DEVSECOPS-233)).

- Limit the Harbor database pool to 25 open and 5 idle connections for each pod ([DEVSECOPS-232](https://raulstechtips.atlassian.net/browse/DEVSECOPS-232)).
- Read the S3 credentials from Infisical `/minio/users/harbor/rw` (not recursive) instead of `/minio/users/longhorn` ([DEVSECOPS-232](https://raulstechtips.atlassian.net/browse/DEVSECOPS-232)).
- Turn off `argo-deploy` in CI; the prod Application version is set by hand ([DEVSECOPS-232](https://raulstechtips.atlassian.net/browse/DEVSECOPS-232)).

### Fixed

## [0.1.0] - 2026-11-08

### Changed

- Add our custom Redis chart as a dependency ([DEVSECOPS-190](https://raulstechtips.atlassian.net/browse/DEVSECOPS-190)).

[Unreleased]: https://github.com/raulstechtips/harbor/compare/0.1.0...HEAD
[0.1.0]: https://github.com/raulstechtips/harbor/releases/tag/0.1.0
