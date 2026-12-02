# Changelog

Versions follow semantic versioning. Before 1.0 a minor version may break an interface and always carries a migration note.

## Unreleased

### Changed

- Route call-shape conformance: POST carries the body; GET without a body remains, because real HTTP stacks do not deliver a body on GET.

## 0.2.0

Host contract, conformance suite, bundle scan and guard.

### Added

- Shape-driven slot suites: `defineSuite` reads the slot shape from the contracts package, `runPluginCases` runs its cases against a fresh load of the plugin, and `runSlotSuite` runs the host and plugin cases in one call.
- Nineteen in-memory reference plugins, one per slot that had no handler shape, and a check (`slot-suites:check`) that fails when a slot has no shape, no plugin case, no reference plugin or a failing reference plugin.

- Subpath exports `host-contract`, `conformance`, `scan` and `slot-suites`; `testkit` is now listed in the public surface.
- `HOST_LIMITS` and `createGuard`: a timeout, block detection and a breaker for every call into plugin code.
- The host contract: the methods every host implements, the route call shape and the error envelope for route errors.
- `runHostConformance` with a testkit adapter, and `scan` for plugin entries.
- A CI workflow that runs the checks on Node 26 and Node 24.15.

### Changed

- No slot suite reports shape pending any more.

- `loadPlugin` scans the entry before any slot claim or import and refuses a failing plugin with `precondition_failed`; `activate` runs under the guard.
- The testkit host guards every plugin call; a plugin that fails five calls in a row is deactivated and its calls answer `unavailable`.
- `baseManifest` asks for the current sdk range.

### Migration notes

Plugins written for sdk 0.1 must raise their `sdk` range to ^0.2.0. A plugin entry that imports a file, network, process or other module outside the allowed list, or uses process.env, eval, new Function or a direct fetch, or calls an sdk method whose capability the manifest does not declare, is now refused at load; bundle every dependency into the single file and declare every capability. A plugin for any of the 19 slots is now judged by the cases of its shape; run the slot suite (`runSlotSuite`) before publishing.

## 0.1.0

First public release of the plugin SDK: loopback transport, fake host, loader, and slot suites.

### Migration notes

None.
