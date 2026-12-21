# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2026-12-21

### Added

- Added NestJS 12 support in `peerDependencies` (`@nestjs/common`, `@nestjs/core`, `@nestjs/event-emitter`) and `devDependencies`, along with `@swc/jest` configuration for Jest tests.
- Added unit tests in `mediasoup.service.spec.ts` covering `WebRtcServer` `portOffset` clamping and empty-store `exceptPid` handling in `getRoundRobinWorker`.

### Changed

- Migrated Jest transformation from `ts-jest` to `@swc/jest` with `transformIgnorePatterns` configured for `pnpm` and ESM packages.
- Allowed `@parcel/watcher` build scripts in `pnpm-workspace.yaml` (`allowBuilds`).
- Updated Dependabot dependency groups and lockfile entries across the repository (`mediasoup` up to `3.34.1`, `typescript-eslint` up to `8.76.0`, `eslint`, `prettier`, `globals`, `@types/node`, `tsup`, `@swc/core`, and `jest`).

### Fixed

- Clamped `WebRtcServer` `portOffset` to `0` (`Math.max(0, this.store.workers.size - 1)`) when creating a worker on an empty store.
- Checked for an empty worker pool before filtering `exceptPid` in `MediasoupService.getRoundRobinWorker`, returning `No workers available` consistently.
- Removed an unnecessary `as any` type assertion in `mediasoup.service.spec.ts` to satisfy `@typescript-eslint/no-unnecessary-type-assertion`.

## [1.3.0]

### Added

- Added an optional `exceptionFactory` field to `MediasoupModuleOptions`, allowing consumers to transform every `MediasoupException` thrown by `MediasoupService` before it reaches their code (e.g. to map it into a NestJS `HttpException`).
- Added an `Error Handling` section to the README documenting the new exception-wrapping behavior.

### Changed

- All `MediasoupService.create*` methods (`createWorker`, `createRouter`, transport/consumer/producer/data-channel/RTP-observer creators) now normalize failures into a `MediasoupException` instead of letting native mediasoup errors propagate unwrapped. The original error remains accessible via `.cause`. Errors that are already a `MediasoupException` (e.g. from internal `getXById` lookups) are passed through unchanged and never double-wrapped.

## [1.2.1] - 2026-08-03

### Fixed

- Corrected `DirectTransport` message size configuration to use the appropriate Mediasoup options.

### Changed

- Migrated the project from **npm** to **pnpm**.
- Updated the CI workflow to use **pnpm** for dependency installation and caching.

### Added

- Added unit tests for `ObserverService`.
- Expanded `MediasoupService` unit test coverage.
- Added a Dependabot configuration for automated dependency update pull requests.

### Documentation

- Updated the Node.js version requirement to **Node.js 22 or later**.

## [1.2.0] - 2026-06-28

### Added

- Added `transportDirections` constant for type-safe transport direction validation and reuse.

### Changed

- Refined `createWorker()` typings to prevent overriding the module-managed `workerCount` option.
- Removed the unused `webRtcServer` property from `WorkerAppData`.

### Documentation

- Improved `README.md` formatting and navigation for the service API and event reference sections.

## [1.1.0] - 2026-06-21

### Changed

- **Worker initialization** is now opt-in. MediasoupModule only creates workers automatically when workerSettings.workerCount is explicitly configured. This allows applications to manage worker creation manually when desired.

### Documentation

- Updated `README.md` by removing redundant peer dependency installation instructions.
- Updated `SECURITY.md` to indicate that the latest 1.x.x release series receives security updates.

## [1.0.0] - 2026-06-13

### Added

- **Core Mediasoup integration module** for NestJS with synchronous (`register`) and asynchronous (`registerAsync`) configuration, including support for `useFactory`, `useClass`, and `useExisting` patterns.
- **Worker management**: create workers, retrieve by PID, round-robin worker selection with optional PID exclusion, and automatic `WebRtcServer` attachment per worker.
- **Router management**: create routers with automatic load-balanced worker assignment, retrieve by ID, and query routers by worker PID.
- **Transport management**: create `WebRtcTransport`, `PlainTransport`, `PipeTransport`, and `DirectTransport`, with type-safe retrieval via `getTransportById` / `getTransportsByRouterId` overloads.
- **Consumer & Producer management**: create and retrieve `Consumer` and `Producer` instances, with automatic codec capability checks via `router.canConsume`.
- **Data Consumer & Data Producer management**: create and retrieve SCTP-based `DataConsumer` and `DataProducer` instances.
- **RTP Observer management**: create `ActiveSpeakerObserver` and `AudioLevelObserver`, with type-safe retrieval by ID and by router.
- **`ObserverService`**: bridges all native Mediasoup worker/router/transport/producer/consumer/data-channel/RTP-observer events and observer events into a strongly typed NestJS `EventEmitter2` event system.
- **`OnMediasoup` decorator**: type-safe wrapper around `@OnEvent` for subscribing to Mediasoup-specific events.
- **Resource usage telemetry**: automatic increment/decrement tracking of router and worker resource counts (transports, producers, consumers, data producers/consumers, RTP observers).
- **`MediasoupException`**: custom error class with cause-chaining and proper prototype restoration for `instanceof` checks.
- **Centralized resource store** (`ReadonlyMediasoupResourceStore` / `MutableMediasoupResourceStore`) backed by typed `Map` collections for all entity types.
- **Trace event support** for transports, producers, and consumers via module configuration (`transportTrace`, `producerTrace`, `consumerTrace`).
- Constants for worker log tags/levels, transport types, media kinds, DTLS roles, and fingerprint algorithms.
- Initial unit tests for `MediasoupService` (`getWorkerByPid`, `getRouterById`).
- Dual CJS/ESM build output via `tsup`, with full TypeScript declaration files.

### Notes

- Peer dependencies: `@nestjs/common`, `@nestjs/core`, `@nestjs/event-emitter`, `mediasoup` ^3.0.0, and `reflect-metadata`.
