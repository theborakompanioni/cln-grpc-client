# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- grpc: regenerate using cln v26.12.1
- update java from v17 to v21
- update spring-boot from v3.4.0 to v3.5.16
- update gradle from v8 to v9.9.4
- update grpc from v1.69.0 to v1.83.1
- update protobuf from v4.29.2 to v4.36.0
- update lombok from v1.18.30 to v1.18.48
- update findsecbugs from v1.12.0 to v1.14.0
- update checkstyle from v10.3.4 to v14.5.0
- test: update bitcoin-spring-boot-starter from v0.14.0 to v0.16.0
- test: update testcontainers from v1.20.4 to v1.21.4 (support for docker engine >= 29)
- test: run integration tests against cln v26.12.1 (official `elementsproject/lightningd` image)
- build: deploy releases and snapshots to maven central with jreleaser, see `deploy.md`
- build: integration tests run against the cln version from `clnVersion`, switch with `just update-cln <version>` or `just update-cln-latest`

### Fixed
- build: generated sources were registered with bogus source directories
- build: checkstyle and spotbugs checks were never executed
- build: module source in manifest and pom was empty
- build: published javadoc jar was empty

## [25.2.0] - 2025-03-09
Release based on CLN [v25.02](https://github.com/ElementsProject/lightning/releases/tag/v25.02).

### Changed
- grpc: regenerate using cln v25.02
- update grpc from v1.56.0 to v1.69.0 
- update jackson-jr-all from v2.16.1 to v2.18.2 
- update protobuf from v3.22.3 to v4.29.2

## [24.11.1] - 2025-01-04
Release based on CLN [v24.11.1](https://github.com/ElementsProject/lightning/releases/tag/v24.11.1).

### Changed
- grpc: regenerate using cln v24.11.1
- upgrade: update spring-boot from v3.3.3 to v3.4.0
- upgrade: update bitcoin-spring-boot-starter from v0.13.0 to v0.14.0

## [24.8.1] - 2024-10-10
Release based on CLN [v24.08.1](https://github.com/ElementsProject/lightning/releases/tag/v24.08.1).

### Changed
- grpc: regenerate using cln v24.08.1

## [24.8.0] - 2024-09-03
Release based on CLN [v24.08](https://github.com/ElementsProject/lightning/releases/tag/v24.08).

### Changed
- grpc: regenerate using cln v24.08
- upgrade: update spring-boot from v3.2.1 to v3.3.3

## [24.5.0] - 2024-06-12
Release based on CLN [v24.05](https://github.com/ElementsProject/lightning/releases/tag/v24.05).

### Changed
- grpc: regenerate using cln v24.05

## [24.2.2] - 2024-04-30
Release based on CLN [v24.02.2](https://github.com/ElementsProject/lightning/releases/tag/v24.02.2).

### Changed
- grpc: regenerate using cln v24.02.2
- upgrade: update lombok from v1.18.26 to v1.18.30

## [23.8.1] - 2023-10-09
Release based on CLN [v23.08.1](https://github.com/ElementsProject/lightning/releases/tag/v23.08.1).

### Changed
- grpc: regenerate using cln v23.08.1

## [23.5.2] - 2023-07-01
Release based on CLN [v23.05.2](https://github.com/ElementsProject/lightning/releases/tag/v23.05.2).

### Added
- added dependency to `io.grpc:grpc-api` to use classes like `StatusRuntimeException`, etc.

### Changed
- upgrade: update grpc from v1.54.1 to v1.56.0
- upgrade: update protobuf from v3.21.12 to v3.22.3

## [23.5.1] - 2023-06-24
Initial release based on CLN [v23.05.1](https://github.com/ElementsProject/lightning/releases/tag/v23.05.1).


[Unreleased]: https://github.com/theborakompanioni/cln-grpc-client/compare/25.2.0...HEAD
[25.2.0]: https://github.com/theborakompanioni/cln-grpc-client/compare/24.11.1...25.2.0
[24.11.1]: https://github.com/theborakompanioni/cln-grpc-client/compare/24.8.1...24.11.1
[24.8.1]: https://github.com/theborakompanioni/cln-grpc-client/compare/24.8.0...24.8.1
[24.8.0]: https://github.com/theborakompanioni/cln-grpc-client/compare/24.5.0...24.8.0
[24.5.0]: https://github.com/theborakompanioni/cln-grpc-client/compare/24.2.2...24.5.0
[24.2.2]: https://github.com/theborakompanioni/cln-grpc-client/compare/23.8.1...24.2.2
[23.8.1]: https://github.com/theborakompanioni/cln-grpc-client/compare/23.5.2...23.8.1
[23.5.2]: https://github.com/theborakompanioni/cln-grpc-client/compare/23.5.1...23.5.2
[23.5.1]: https://github.com/theborakompanioni/cln-grpc-client/releases/tag/23.5.1
