# Changelog

## 1.1.2

- Default to Kotlin Toolchain 0.15.0 for projects without a wrapper. Automatic selection honors existing project pins.

## 1.1.1

- Default to Kotlin Toolchain 0.14.1 when the project has no wrapper and the action uses automatic version selection. Projects with wrappers continue to use their pinned version.

## 1.1.0

- Cache Kotlin/Native data by default, respecting `KONAN_DATA_DIR` and the existing
  restore-only policy. Disable it with `cache-konan: false` or `cache: false`.

## 1.0.1

License changed to Apache-2.0. Earlier MIT releases remain unchanged.

## 1.0.0

Initial release: verified version selection, Windows/macOS/Linux installation,
branch-aware cache reuse, restore-only PR defaults, and cache round-trip CI.
