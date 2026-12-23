# Changelog

All notable changes to this project will be documented in this file.

## [1.1.1] - 23-12-2026

### Security

- Updated the Keycloak base image from `26.8.2` to `26.8.4`.

## [1.1.0] - 21-11-2026

### Changed

- Updated the Keycloak base image from `26.7.2` to `26.8.2`.
- Enabled the `stateless` feature (`KC_FEATURES=stateless`) and set the embedded cache cluster name to `keycloak-prod` (`KC_CACHE_EMBEDDED_CLUSTER_NAME`) in both the build and runtime stages.
- The database vendor is now set in the build stage with `KC_DB=postgres` instead of the `--db=postgres` argument of `kc.sh build`.
- Set the maximum database connection pool size to `20` (`KC_DB_POOL_MAX_SIZE`).

### Removed

- Removed the explicit clustering configuration added in 1.0.3: `KC_CACHE=ispn`, `KC_CACHE_STACK=jdbc-ping` and the `JAVA_OPTS_APPEND` options that bound JGroups to a site-local address and preferred the IPv4 stack.

## [1.0.4] - 17-11-2026

### Changed

- Set PostgreSQL as the database vendor: the image is now built with `--db=postgres` instead of the `db_vendor` build argument, and `KC_DB=postgres` is set in the runtime image.

### Documentation

- Updated the README build command, which no longer requires the `db_vendor` argument.
- Replaced the README section on AWS Secrets Manager, which described the credential resolution removed in 1.0.3.

## [1.0.3] - 17-11-2026

### Changed

- Configured Keycloak clustering with the Infinispan (`ispn`) cache and the `jdbc-ping` discovery stack, binding JGroups to a site-local address and preferring the IPv4 stack.
- The container now starts Keycloak directly with `kc.sh start --optimized` using `/opt/keycloak/conf/keycloak.conf`.

### Removed

- Removed the runtime resolution of database credentials from AWS Secrets Manager added in 1.0.2, together with the AWS CLI, `jq` and the custom `docker-entrypoint.sh`. `db-url` and `db-password` are no longer resolved inside the container and are passed to Keycloak as received.

## [1.0.2] - 14-10-2026

### Added

- Added runtime resolution of database credentials from AWS Secrets Manager when `db-url` or `db-password` is configured with an ARN.
- Added support for Secrets Manager JSON payloads with `jdbc` and `password` fields, while preserving direct plaintext database values.

### Changed

- Included AWS CLI and `jq` in the container image to retrieve and parse database secrets before Keycloak starts.

## [1.0.1] - 01-09-2026

### Fixed

- Adjusted the container configuration to operate behind a proxy using `X-Forwarded` headers, enable HTTP on port `8180`, and keep the dynamic backchannel disabled.

### Documentation

- Updated the local setup instructions to use Keycloak `26.7.2`, mount the repository themes, and disable their cache during development.
- Documented how to select the `nuvu-login` and `nuvu-admin-console` themes from the administration console.
- Renamed environment variables in `keycloak.conf` example for clarity:
  - `hostname-url` → `hostname`
  - `hostname-admin-url` → `hostname-admin`

## [1.0.0] - 28-08-2026

### Changed

- Updated the Keycloak base image from `25.0` to `26.7.2`.
- Parameterized the Keycloak version through the `KEYCLOAK_VERSION` build argument, used in both Docker image stages.
- Adapted the proxy and backchannel configuration to the current Keycloak 26 options.

### Security

- Updated to Keycloak `26.7.2`, which includes security fixes published by the project, including CVE-2026-18963: a potential unauthenticated account takeover through a reset-credentials flow bypass.

## [0.1.3] - 05-06-2026

### Added

- Truststores directory and Dockerfile support to copy truststores into the Keycloak image.
- CI/CD pipeline steps to conditionally update DynamoDB, upload the CHANGELOG, and invalidate CloudFront based on development or stable versions.
- IAM product version update in the `houndoc_product_master` DynamoDB table during the build process.

### Fixed

- Correct product key from `AIPlatform` to `IAM` in the DynamoDB update.

## [0.1.2] - 28-10-2025

### Changed

- Custom layer is supported in the customize view on aiplatform component (images and colors).


## [0.1.1] - 28-12-2023

### Fixed

- Bug with special characters on spanish lang.

## [0.1.0] - 13-12-2023

### Added

- Creation for the component and add custom layer.
