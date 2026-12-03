# Changelog

Versions follow semantic versioning. Before 1.0 a minor version may break an interface and always carries a migration note.

## Unreleased

## 0.4.0

`onlyCases` on the host conformance runner.

### Added

- `runHostConformance(adapter, { onlyCases })`: a string matches case ids that contain it; an array matches exact ids or `group/id`. An unknown entry throws a TypeError. Combined with `only`, it narrows further; skipped groups still report skipped rows. The adapter `create` call now receives `group` and `id` beside `limits`.

### Migration notes

Hosts and adapters that call `runHostConformance` may pass `onlyCases` to run a subset of cases. Adapters that ignored extra `create` options keep working; those that key on `group` or `id` can use the new fields. Plugins must raise their sdk range to `^0.4.0` (0.x caret ranges do not span minors).

## 0.3.0

The adjust operation, the numbers area, suite input defaults and the database-driver scan profile.

### Added

- `sdk.data.adjust` (capability `data:own`): a guarded atomic change of one row, also usable inside `sdk.data.batch`.
- `sdk.numbers.allocate` and `sdk.numbers.void` (capability `numbers:use`), and `createHost({ numberSeries })` on the fake host.
- `scan(source, { profile: 'database-driver' })` and `loadPlugin({ scanProfile })`: an opt-in profile that additionally allows the built-ins in `DRIVER_NODE_BUILTINS` and `process.env`. Exports `SCAN_PROFILES` and `DRIVER_NODE_BUILTINS`. Everything else stays refused.
- `runPluginCases` and `runSlotSuite` accept `inputDefaults`, merged under each case input after the shape check, and `scanProfile`, passed to the loader scan on every load.

### Changed

- The `database` reference plugin answers the whole 0.3.0 shape and asks for sdk `^0.3.0`; every fixture asks for `^0.3.0`.
- The contracts package is linked as `file:../contracts` until the owner publishes it.
- Route call-shape conformance: POST carries the body; GET without a body remains, because real HTTP stacks do not deliver a body on GET.

### Migration notes

Plugins must raise their sdk range to `^0.3.0`. A database provider must export the ten handlers of the 0.3.0 database shape. Hosts that enumerate `METHODS` gain `data.adjust`, `numbers.allocate` and `numbers.void`. The default scan is unchanged; a host applies the `database-driver` profile only to a bundle it has pinned by hash.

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
