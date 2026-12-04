# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v3.13.2] - 2026-12-04
### Added
- GDAL BandType constants update [#142](https://github.com/geotrellis/gdal-warp-bindings/pull/142)

### Changed
- GDALWarp syntax cleanup [#141](https://github.com/geotrellis/gdal-warp-bindings/issues/141)

## [v3.13.1] - 2026-10-25
### Added
- Support for macOS on Apple Silicon (ARM64) [#140](https://github.com/geotrellis/gdal-warp-bindings/issues/140)

### Changed
- MacOS binaries are cross-built with osxcross against the macOS 11.3 SDK and require macOS 11.0+ on both AMD64 and ARM64; link against libc++ and search `/usr/local/lib` and `/opt/homebrew/lib` for GDAL [#140](https://github.com/geotrellis/gdal-warp-bindings/issues/140)
- Docker build environment `daunnc/gdal-warp-bindings-environment:3.13.1-1-amd64` on top of the new `daunnc/gdal-warp-bindings-crossbuild:amd64-3` toolchain image [#140](https://github.com/geotrellis/gdal-warp-bindings/issues/140)

## [v3.13.0] - 2026-06-19
### Changed
- GDAL 3.13.x build [#139](https://github.com/geotrellis/gdal-warp-bindings/pull/139)

## [v3.12.0] - 2026-06-19
### Changed
- GDAL 3.12.x build [#138](https://github.com/geotrellis/gdal-warp-bindings/pull/138)

## [v3.11.0] - 2026-06-19
### Changed
- GDAL 3.11.x build [#137](https://github.com/geotrellis/gdal-warp-bindings/pull/137)
  - Add Docker build environments for GDAL 3.11.5, 3.12.4 and 3.13.1 (PROJ 9.8.1); Windows libs for the 3.13.x line fall back to gisinternals GDAL 3.12.1 (no upstream Windows build is published for that line yet) 

## [v3.10.0] - 2025-04-17
### Changed
- GDAL 3.10.x build [#133](https://github.com/geotrellis/gdal-warp-bindings/pull/133)

## [v3.9.1] - 2024-10-06
### Changed
- GDAL 3.9.x Windows build [#132](https://github.com/geotrellis/gdal-warp-bindings/pull/132)

## [v3.9.0] - 2024-05-18
### Changed
- GDAL 3.9.x build [#131](https://github.com/geotrellis/gdal-warp-bindings/pull/131)

## [v3.8.1] - 2024-05-15
### Changed
- Add GDT_Int8 constant [#130](https://github.com/geotrellis/gdal-warp-bindings/pull/130)

### Changed
## [v3.8.0] - 2024-01-06

- GDAL 3.8.x build [#125](https://github.com/geotrellis/gdal-warp-bindings/pull/125)

## [v3.7.0] - 2023-11-11

### Changed
- GDAL 3.7.2 build [#120](https://github.com/geotrellis/gdal-warp-bindings/pull/120)

## [v3.6.4] - 2023-11-23

## [v1.2.0] - 2022-08-02

### Changed
- Add support for `aarch64-linux-gnu` ARM64 on Linux [#107](https://github.com/geotrellis/gdal-warp-bindings/pull/107).
- Add release instructions for developers to HOWTORELEASE.md

## [v1.1.1] - 2020-11-13

### Fixed
- Use Conda GDAL in MacOS to fix dylib load errors [#99](https://github.com/geotrellis/gdal-warp-bindings/pull/99). See the MacOS installation section of the README for more details.

## [v1.1.0] - 2020-08-10
### Changed
- GDAL 3.x Support [#96](https://github.com/geotrellis/gdal-warp-bindings/pull/96)

## [v1.0.1] - 2020-04-22
### Fixed
- Fix Empty Metadata retrieval [#93](https://github.com/geotrellis/gdal-warp-bindings/pull/93)

## [v1.0.0] - 2020-03-12
### Added
- Option to disable log message colorization [#78](https://github.com/geotrellis/gdal-warp-bindings/issues/78)
- Add a special error code for the max attempts exceeded case [#83](https://github.com/geotrellis/gdal-warp-bindings/issues/83)

### Fixed
- Assertion failed on parallel reads [#72](https://github.com/geotrellis/gdal-warp-bindings/issues/72)

## [33.567d940] - 2019-11-19
### Added
- The first library release

[Unreleased]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.13.2...HEAD
[v3.13.2]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.13.1...v3.13.2
[v3.13.1]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.13.0...v3.13.1
[v3.13.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.12.0...v3.13.0
[v3.12.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.11.0...v3.12.0
[v3.11.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.10.0...v3.11.0
[v3.10.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.9.1...v3.10.0
[v3.9.1]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.9.0...v3.9.1
[v3.9.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.8.1...v3.9.0
[v3.8.1]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.8.0...v3.8.1
[v3.8.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.7.0...v3.8.0
[v3.7.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v1.2.0...v3.7.0
[v3.6.4]: https://github.com/geotrellis/gdal-warp-bindings/compare/v3.6.4...v3.7.0
[v1.2.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v1.1.1...v1.2.0
[v1.1.1]: https://github.com/geotrellis/gdal-warp-bindings/compare/v1.1.0...v1.1.1
[v1.1.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/v1.0.1...v1.1.0
[v1.0.1]: https://github.com/geotrellis/gdal-warp-bindings/compare/v1.0.0...v1.0.1
[v1.0.0]: https://github.com/geotrellis/gdal-warp-bindings/compare/567d940706b08860f99492713ce706c3be02c33e...v1.0.0
[33.567d940]: https://github.com/geotrellis/gdal-warp-bindings/compare/0cc769caa6a9d179fae4dfa0aca8e291b64bbdb0...567d940706b08860f99492713ce706c3be02c33e
