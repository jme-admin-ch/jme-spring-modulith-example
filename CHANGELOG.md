# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [10.1.1] - 2027-01-02

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.7.0 → 12.7.1 (patch)

## [10.1.0] - 2027-01-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.6.1 → 44.7.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 14.3.1 → 14.4.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 30.1.0 → 30.1.2 (patch)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.6.0 → 12.7.0 (minor)

## [10.0.0] - 2026-12-31

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.5.0 → 44.6.1 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 14.2.0 → 14.3.1 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 29.1.0 → 30.1.0 (major)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.5.0 → 12.6.0 (minor)

## [9.2.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.2.0 → 44.5.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 14.1.0 → 14.2.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 29.0.0 → 29.1.0 (minor)

## [9.1.0] - 2026-12-24

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.1.0 → 44.2.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 14.0.0 → 14.1.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.4.0 → 12.5.0 (minor)

## [9.0.0] - 2026-12-22

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 13.4.0 → 14.0.0 (major)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 28.0.0 → 29.0.0 (major)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.3.0 → 12.4.0 (minor)

## [8.0.0] - 2026-12-22

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.4.0 → 44.1.0 (major)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 27.3.0 → 28.0.0 (major)

## [7.3.0] - 2026-12-21

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 13.3.0 → 13.4.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.2.0 → 12.3.0 (minor)

## [7.2.0] - 2026-12-20

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.1.1 → 12.2.0 (minor)

## [7.1.0] - 2026-12-19

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.3.0 → 43.4.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 13.1.0 → 13.3.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 27.1.0 → 27.3.0 (minor)

## [7.0.0] - 2026-12-18

### Added
- Flyway migration `V2__outbox_message_headers.sql`: the table `deferred_message_header`, which the
  transactional outbox of jeap-spring-boot-parent 43 needs to start.

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.8.1 → 43.3.0 (major)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 12.4.0 → 13.1.0 (major)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 26.3.0 → 27.1.0 (major)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 12.0.0 → 12.1.1 (minor)

## [6.1.1] - 2026-12-16

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.8.0 → 42.8.1 (patch)

## [6.1.0] - 2026-12-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.7.0 → 42.8.0 (minor)

## [6.0.0] - 2026-12-14

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 12.3.0 → 12.4.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 11.1.0 → 12.0.0 (major)

## [5.1.0] - 2026-12-13

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 11.0.0 → 11.1.0 (minor)

## [5.0.0] - 2026-12-12

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.6.1 → 42.7.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 10.5.0 → 11.0.0 (major)

## [4.8.0] - 2026-12-11

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.6.0 → 42.6.1 (patch)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 26.2.0 → 26.3.0 (minor)

## [4.7.0] - 2026-12-10

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.5.0 → 42.6.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 12.2.0 → 12.3.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 10.4.0 → 10.5.0 (minor)

## [4.6.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.3.1 → 42.5.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 12.1.0 → 12.2.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 26.1.1 → 26.2.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 10.3.0 → 10.4.0 (minor)

## [4.5.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.3.0 → 42.3.1 (patch)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 26.0.0 → 26.1.1 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 10.1.0 → 10.3.0 (minor)

## [4.4.0] - 2026-12-08

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.2.0 → 42.3.0 (minor)

## [4.3.0] - 2026-12-07

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 12.0.0 → 12.1.0 (minor)

## [4.2.0] - 2026-12-06

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 10.0.0 → 10.1.0 (minor)

## [4.1.0] - 2026-12-05

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.0.0 → 42.2.0 (minor)

## [4.0.0] - 2026-12-04

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.14.0 → 10.0.0 (major)

## [3.0.0] - 2026-12-04

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.46.0 → 42.0.0 (major)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.24.0 → 12.0.0 (major)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.24.0 → 26.0.0 (major)
- **io.rest-assured:json-path-gpath**: added as test dependency, REST Assured 7 no longer brings a JSON path engine with `rest-assured`

## [2.42.0] - 2026-12-03

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.45.1 → 41.46.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.22.0 → 11.24.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.22.0 → 25.24.0 (minor)

## [2.41.1] - 2026-12-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.45.0 → 41.45.1 (patch)

## [2.41.0] - 2026-12-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.44.0 → 41.45.0 (minor)

## [2.40.0] - 2026-11-27

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.21.0 → 11.22.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.21.0 → 25.22.0 (minor)

## [2.39.0] - 2026-11-26

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.42.0 → 41.44.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.20.0 → 11.21.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.20.0 → 25.21.0 (minor)

## [2.38.0] - 2026-11-26

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.13.0 → 8.14.0 (minor)

## [2.37.0] - 2026-11-25

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.41.0 → 41.42.0 (minor)

## [2.36.0] - 2026-11-24

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.19.0 → 11.20.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.19.1 → 25.20.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.12.0 → 8.13.0 (minor)

## [2.35.0] - 2026-11-23

### Dependencies
- **org.springframework.modulith:spring-modulith-bom**: 2.1.2 → 2.2.0 (minor)

## [2.34.0] - 2026-11-22

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.11.0 → 8.12.0 (minor)

## [2.33.0] - 2026-11-20

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.39.0 → 41.41.0 (minor)

## [2.32.0] - 2026-11-19

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.38.0 → 41.39.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.18.0 → 11.19.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.18.0 → 25.19.1 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.10.0 → 8.11.0 (minor)

## [2.31.0] - 2026-11-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.37.0 → 41.38.0 (minor)

## [2.30.0] - 2026-11-16

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.17.0 → 11.18.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.17.0 → 25.18.0 (minor)

## [2.29.0] - 2026-11-15

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.9.0 → 8.10.0 (minor)

## [2.28.0] - 2026-11-14

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.8.0 → 8.9.0 (minor)

## [2.27.0] - 2026-11-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.36.0 → 41.37.0 (minor)

## [2.26.0] - 2026-11-12

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.35.0 → 41.36.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.16.0 → 11.17.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.16.0 → 25.17.0 (minor)

## [2.25.0] - 2026-11-10

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.34.0 → 41.35.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.15.2 → 11.16.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.15.0 → 25.16.0 (minor)

## [2.24.0] - 2026-11-08

### Dependencies
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.7.2 → 8.8.0 (minor)

## [2.23.0] - 2026-11-07

### Dependencies
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.13.0 → 25.15.0 (minor)

## [2.22.0] - 2026-11-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.33.0 → 41.34.0 (minor)

## [2.21.0] - 2026-11-05

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.31.0 → 41.33.0 (minor)

## [2.20.0] - 2026-11-04

### Changed

- Enable strict audience validation (`strict-audience-validation: "on"`) with explicit resource IDs `https://resources.jme.admin.ch/jme/<name>` for `jme-spring-modulith-scs`, `jme-spring-modulith-error-scs`.
- The OAuth mock server issues the matching token audiences and checks the audience on token introspection.

## [2.19.0] - 2026-11-04

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.30.0 → 41.31.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.15.1 → 11.15.2 (patch)

## [2.18.0] - 2026-11-03

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.29.1 → 41.30.0 (minor)

## [2.17.1] - 2026-11-02

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.15.0 → 11.15.1 (patch)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.7.1 → 8.7.2 (patch)

## [2.17.0] - 2026-10-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.29.0 → 41.29.1 (patch)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.12.0 → 25.13.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.7.0 → 8.7.1 (patch)

## [2.16.0] - 2026-10-29

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.27.0 → 41.29.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.14.0 → 11.15.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.9.1 → 25.12.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.6.0 → 8.7.0 (minor)

## [2.15.0] - 2026-10-28

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.24.0 → 41.27.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.12.0 → 11.14.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.5.0 → 8.6.0 (minor)

## [2.14.0] - 2026-10-27

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.23.0 → 41.24.0 (minor)

## [2.13.1] - 2026-10-26

### Dependencies
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.9.0 → 25.9.1 (patch)

## [2.13.0] - 2026-10-22

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.11.0 → 11.12.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.8.2 → 25.9.0 (minor)
- **org.springframework.modulith:spring-modulith-bom**: 2.1.1 → 2.1.2 (patch)

## [2.12.0] - 2026-10-21

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.22.0 → 41.23.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.4.0 → 8.5.0 (minor)

## [2.11.0] - 2026-10-19

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.21.0 → 41.22.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.8.0 → 25.8.2 (patch)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.3.1 → 8.4.0 (minor)

## [2.10.0] - 2026-10-18

### Dependencies
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.10.0 → 11.11.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.6.1 → 25.8.0 (minor)

## [2.9.0] - 2026-10-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.20.0 → 41.21.0 (minor)

## [2.8.0] - 2026-10-14

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.19.0 → 41.20.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.9.0 → 11.10.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.6.0 → 25.6.1 (patch)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.3.0 → 8.3.1 (patch)

## [2.7.0] - 2026-10-12

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.18.1 → 41.19.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.7.0 → 11.9.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.5.0 → 25.6.0 (minor)

## [2.6.0] - 2026-10-11

### Dependencies
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.4.0 → 25.5.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.2.0 → 8.3.0 (minor)

## [2.5.0] - 2026-10-08

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.17.1 → 41.18.1 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.3.1 → 25.4.0 (minor)

## [2.4.0] - 2026-10-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.17.0 → 41.17.1 (patch)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.3.0 → 25.3.1 (patch)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.1.3 → 8.2.0 (minor)

## [2.3.0] - 2026-10-05

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.14.0 → 41.17.0 (minor)

## [2.2.0] - 2026-10-02

### Dependencies
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.2.0 → 25.3.0 (minor)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 8.1.1 → 8.1.3 (patch)

## [2.1.0] - 2026-10-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.13.0 → 41.14.0 (minor)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 11.5.0 → 11.7.0 (minor)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 25.0.0 → 25.2.0 (minor)

## [2.0.0] - 2026-10-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.10.1 → 41.13.0 (major)
- **ch.admin.bit.jeap:jeap-oauth-mock-server**: 10.5.0 → 11.5.0 (major)
- **ch.admin.bit.jeap:jeap-error-handling-service**: 22.6.0 → 25.0.0 (major)
- **ch.admin.bit.jeap.jme:jme-spring-boot-integration-test**: 5.12.0 → 8.1.1 (major)
- **org.springframework.modulith:spring-modulith-bom**: 2.1.0 → 2.1.1 (patch)

## [1.1.1] - 2026-09-10

### Fixed

- Publish and consume order events on `jme-order-created-modulith`, with matching message contracts,
  to isolate the example from other applications using `JmeOrderCreatedEvent`.

## [1.1.0] - 2026-09-07

### Changed

- Completed generation-safe retry and discard integration with the Error Handling Service, including
  budget-aware restart recovery and running-system coverage.
- Updated the Modulith error handling starter to `1.3.1` with explicit retry/discard consumer contracts and startup
  checks, and verified that escalations use the transactional outbox without a failure-event producer contract.
- Consolidated the complete application schema into `V1__initial_schema.sql`.
- Let the running-system JDBC assertions follow the configured Hikari schema for isolated test runs.
- Updated the jEAP Spring Boot parent to `40.10.1`, retaining the Tomcat security fixes and using its
  managed Modulith error handling starter `1.3.1`, Messaging `18.10.1` and outbox `17.27.1` without redundant overrides.
- Published thin application artifacts alongside `exec`-classified executable JARs so platform-specific
  RHOS and Nivel wrappers can reuse the applications and their migrations.
- Routed failed Modulith publications through a dedicated Kafka topic.
- Updated the local OAuth mock and bundled UI logout configuration.
- Re-enabled Maven Central publishing and Sonar checks.

## [1.0.0] - 2026-08-14

### Added

- Initial OSS version
