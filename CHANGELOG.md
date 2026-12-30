# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

### Fixed

## [1.3.1] - 2026-12-30

### Changed

- Dependency updates
  - Upgrade the `cnpg-cluster` chart from `1.1.0` to `1.1.1`.

## [1.3.0] - 2026-12-29

### Changed

- Dependency updates
  - Upgrade the `cnpg-cluster` chart from `1.0.1` to `1.1.0`.

## [1.2.0] - 2026-12-28

### Changed

- Dependency updates
  - Upgrade the `harbor` chart from `1.18.0` to `1.20.0`.
  - Upgrade `jenkins-shared-library` from `1.2.0` to `1.3.0`.
  - Upgrade the `redis` chart from `0.1.0-main-4353890-1` to `0.1.0`.

### Fixed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Check the image name in the chart tests, but not its exact version. A version update no longer fails the tests.

### Removed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Remove the optional `appVersion` from `charts/Chart.yaml`, and the dependency version numbers from `README.md` and `charts/values.yaml`. Renovate updates the version in `charts/Chart.yaml`, so these copies became out of date.

## [1.1.0] - 2026-12-26

### Changed

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Upgrade the `cnpg-cluster` chart from `0.2.0-main-60e1817-6` to `1.0.1`. The database certificate is now valid for 90 days instead of 1 year. The backup cleanup job also gets the image `alpine/k8s` `1.37.3`.

- [DEVSECOPS-250](https://raulstechtips.atlassian.net/browse/DEVSECOPS-250)
  - Upgrade `jenkins-shared-library` from `1.1.0` to `1.2.0`.

- Hotfix: Upgrade `jenkins-shared-library` from `1.0.0` to `1.1.0`.

## [1.0.0] - 2026-12-12

### Added

- [DEVSECOPS-245](https://raulstechtips.atlassian.net/browse/DEVSECOPS-245)
    - Fix CHANGELOG formatting.
    - Update Jenkins Shared Library to 1.0.0

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
    - Add `activeProfile` (default `prod`, `global.activeProfile` wins). With `prod`, NetworkPolicies deny all traffic to and from the Harbor pods except: traffic between Harbor pods; Traefik to nginx on 8080; egress to DNS, the own Postgres and Redis, Traefik, and public internet addresses (private and link-local ranges blocked). The `cnpg-cluster` dependency lets only Harbor pods connect to the database.

- [DEVSECOPS-232](https://raulstechtips.atlassian.net/browse/DEVSECOPS-232)
    - Add our `cnpg-cluster` chart as a dependency, so Harbor has its own CNPG cluster `harbor-cnpg-cluster` (3 instances, 5Gi data, 2Gi WAL, `max_connections` 200, default resources). Harbor now connects to `harbor-cnpg-cluster-rw`, database `app`, with the Secret `harbor-cnpg-cluster-app` that CNPG generates, over TLS with `sslmode=verify-full` and the internal CA.

### Changed

- [DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)
    - Set `argo-release-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a release opens a `cluster-config` pull request for `argo/prod/harbor.yaml`. The library no longer uses `project-name` as a default target.

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
    - Update the `cnpg-cluster` dependency to `0.2.0-main-60e1817-6`, the version with NetworkPolicies.

- [DEVSECOPS-233](https://raulstechtips.atlassian.net/browse/DEVSECOPS-233)
    - Update the `cnpg-cluster` dependency to `0.2.0-feature-devsecops-233-89f6b4c-1554b62-1`. The default `storage` and `walStorage` StorageClass is now `longhorn-storage-class-cnpg`. Existing PVCs keep their class; only new PVCs get it.

- [DEVSECOPS-232](https://raulstechtips.atlassian.net/browse/DEVSECOPS-232)
    - Limit the Harbor database pool to 25 open and 5 idle connections for each pod.
    - Read the S3 credentials from Infisical `/minio/users/harbor/rw` (not recursive) instead of `/minio/users/longhorn`.
    - Turn off `argo-deploy` in CI; the prod Application version is set by hand.

## [0.1.0] - 2026-11-08

### Changed

- [DEVSECOPS-190](https://raulstechtips.atlassian.net/browse/DEVSECOPS-190)
    - Add our custom Redis chart as a dependency.

[Unreleased]: https://github.com/raulstechtips/harbor/compare/1.3.1...HEAD
[1.3.1]: https://github.com/raulstechtips/harbor/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/raulstechtips/harbor/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/raulstechtips/harbor/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/raulstechtips/harbor/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/raulstechtips/harbor/compare/0.1.0...1.0.0
[0.1.0]: https://github.com/raulstechtips/harbor/releases/tag/0.1.0
