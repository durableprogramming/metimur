## [Unreleased]

- Require Ruby >= 3.2 (was >= 2.6, which the dependencies no longer supported)
- Fix `NameError` raised by `SetYardComment.new`, which broke the `set_*_comment` commands
- Preserve the trailing newline when writing comments to a file
- Move simplecov from a runtime to a development dependency

## [0.1.0] - 2025-03-06

- Initial release
