# Changelog

## 0.2.0

### Compatibility

- Accept Create 6.0.8+ on Forge 1.20.1 and Create 6.0.11+ on NeoForge 1.21.1 without artificial upper-version pins.
- Keep supported Create and optional Factory Controller / FluidLogistics baselines unchanged.
- See [0.2.0 release notes](changelog/0.2.0.md). Newer Create versions are not automatically guaranteed compatible.

## 0.1.1

### Fixed

- Fixed the NeoForge 1.21.1 precise-input modal applying Minecraft's blurred in-world background. The world now stays sharp while Precise Controls keeps its own dim/modal backdrop.

### Compatibility

- Documented Create: Factory Controller 1.2.1 support on both Forge 1.20.1 and NeoForge 1.21.1.

See [`changelog/0.1.1.md`](changelog/0.1.1.md) for the release-specific notes.

## 0.1.0

### Added

- Added exact keyboard entry for Create Factory Gauge recipe ingredient and output counts.
- Added exact Factory Gauge stock-target entry from Create's value-settings board, including values beyond the original 0-100 picker range.
- Added optional Create: Factory Controller exact entry for regular recipe ingredients and outputs, including mB fluid amounts.
- Added Create: FluidLogistics compatibility for exact resource recipe amounts, deriving units and request caps from FluidLogistics itself.
- Added compatibility with FluidLogistics 1.2.6's FactoryPanelScreen mixin and 1.2.9+'s dedicated ResourceFactoryGaugeScreen.
- Added exact FluidLogistics 1.2.6 restock-threshold, additional-stock, and promise-limit entry through its existing save/packet hook.
- Added exact Factory Controller craft-batch, request-multiplier, request-interval, and open-request-limit entry.
- Added Forge 1.20.1 / Create 6.0.8 and NeoForge 1.21.1 / Create 6.0.11 targets from a shared multi-version codebase.
- Added loader-specific bridges that submit values through Create's existing networking instead of introducing a custom protocol.
- Added English localization.

### Compatibility

- Precise entry on Create recipe slots and optional-addon controls uses Ctrl+right-click where ordinary RMB is already owned by Create or an addon, preserving unmodified native click behavior.
- Create: Factory Controller support is optional and isolated behind a client `@Pseudo` mixin. Its fluid limits are read from Factory Controller's source-of-truth runtime constants rather than duplicated.
- Create: FluidLogistics support is optional; its public package-resource API is discovered at runtime and its newer resource screen is isolated behind a client `@Pseudo` mixin.
- The mod is client-only; multiplayer servers do not need Create: Precise Controls installed.
