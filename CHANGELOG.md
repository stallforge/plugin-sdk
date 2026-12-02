# Changelog

Versions follow semantic versioning. Before 1.0 a minor version may break an interface and always carries a migration note.

## Unreleased

## 0.2.0

Host contract, conformance suite, bundle scan and guard.

### Added

- Subpath exports `host-contract`, `conformance`, `scan` and `slot-suites`; `testkit` is now listed in the public surface.
- `HOST_LIMITS` and `createGuard`: a timeout, block detection and a breaker for every call into plugin code.
- The host contract: the methods every host implements, the route call shape and the error envelope for route errors.
- `runHostConformance` with a testkit adapter, and `scan` for plugin entries.
- A CI workflow that runs the checks on Node 26 and Node 24.15.

### Changed

- `loadPlugin` scans the entry before any slot claim or import and refuses a failing plugin with `precondition_failed`; `activate` runs under the guard.
- The testkit host guards every plugin call; a plugin that fails five calls in a row is deactivated and its calls answer `unavailable`.
- `baseManifest` asks for the current sdk range.

### Migration notes

Plugins written for sdk 0.1 must raise their `sdk` range to ^0.2.0. A plugin entry that imports a file, network, process or other module outside the allowed list, or uses process.env, eval, new Function or a direct fetch, or calls an sdk method whose capability the manifest does not declare, is now refused at load; bundle every dependency into the single file and declare every capability.

## 0.1.0

First public release of the plugin SDK: loopback transport, fake host, loader, and slot suites.

### Migration notes

None.
