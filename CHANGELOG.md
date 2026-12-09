## [Unreleased]

## [0.2.0] - 2026-12-09

- Require Ruby >= 3.2 (was >= 2.6, which the dependencies no longer supported)
- Fix `NameError` raised by `SetYardComment.new`, which broke the `set_*_comment` commands
- Preserve the trailing newline when writing comments to a file
- Move simplecov from a runtime to a development dependency
- Ship the `metimur` executable, depend on dry-cli at runtime, and stop loading `bundler/setup` from it; the 0.1.0 gem had no working CLI

## [0.1.0] - 2025-03-06

- Initial release
