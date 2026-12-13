# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.11.2] - 2026-12-13

- Added an [AGENTS.md](./src/AGENTS.md) file with guidelines for coding agents/LLMs that aid in mod development.

## [0.11.1] - 2026-09-28

### Changed

- The AI disclosure section now has more categories, and we also ask to fill it in even if the tag is not required.

## [0.11.0] - 2026-09-26

### Added

- Added disclaimer section for AI generated mods in the template Readme, and `thunderstore.toml` tag list.

## [0.10.0] - 2026-08-09

### Changed

- Added support for optional dependencies through `[package.rom_soft_deps]` in `thunderstore.toml`, learn more about them [here](https://sgg-modding.github.io/Hades2ModWiki/docs/creating-mods/first-mod-guide/mod-template#packagerom_soft_deps).

## [0.9.1] - 2026-04-05

## [0.9.0] - 2026-04-04

## [0.8.0] - 2026-01-27

### Added

- New lua files `ready_late.lua` and `reload_late.lua` that are loaded after H2M plugins are loaded.

### Changed

- Updated the release pipeline to automatically convert relative image paths in the README to absolute paths.

## [0.7.1] - 2025-10-23

### Changed

- The template now also handles an edge case where `DeathAreaRoomTransition` is not called when returning from a Chaos Trial in it's example code snippet.

### Fixed

- The template now properly uses `LuaENVY-ENVY` instead of the deprecated `SGG_Modding-ENVY` dependency.

## [0.7.0] - 2025-10-18

### Changed

- The template now contains code snippets from the mod creation guide on the [wiki](https://sgg-modding.github.io/Hades2ModWiki/docs/category/creating-your-first-mod).
- Bumped the default dependency versions to be compatible with Hades II 1.0.

## [0.6.2] - 2024-06-07

### Changed

- Template uses ModUtil `4.0.0` and `once_loaded.game` instead of `on_ready_final`.
- Use annotated tags instead of lightweight tags in release workflow.

## [0.6.1] - 2024-05-23

### Changed

- Template imports the game globals as a fallback.

### Fixed

- Fixed typo when defining `_PLUGIN` in the template.
- Fixed a minor issue with the release workflow.

## [0.6.0] - 2024-05-20

### Added

- Added dedicated `ready` and `reload` files so `main.lua` can be ignored for simple mods.
- Added a stub `defs.lua` as a reminder to document the plugin if relevant.

### Changed

- Default template is more up-to-date.

## [0.5.1] - 2024-05-15

### Fixed

- Use `plugins` as target for `src` files to prevent flattening the Thunderstore package on decompression.

## [0.5.0] - 2024-05-15

### Changed

- Default template is now a valid example plugin

## [0.4.0] - 2024-05-15

### Changed

- Swap tagging / publishing steps in release workflow so that no tagging happens until we're sure it's published.

### Fixed

- Fix release workflow failing to publish due to not properly picking up the built package name.

## [0.3.0] - 2024-05-15

### Added

- Add warning in release workflow if tag format is invalid, rather than fail silently.

### Fixed

- Require tag to be set when trying to run the release workflow.

## [0.2.0] - 2024-05-14

### Changed

- Streamline release workflow to make it fast-fail before tagging / releasing in case of build failure.

## [0.1.0] - 2024-04-24

### Added

- First version of the template!

[unreleased]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.11.2...HEAD
[0.11.2]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.11.1...0.11.2
[0.11.1]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.11.0...0.11.1
[0.11.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.10.0...0.11.0
[0.10.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.9.1...0.10.0
[0.9.1]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.9.0...0.9.1
[0.9.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.8.0...0.9.0
[0.8.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.7.1...0.8.0
[0.7.1]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.7.0...0.7.1
[0.7.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.6.2...0.7.0
[0.6.2]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.6.1...0.6.2
[0.6.1]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.6.0...0.6.1
[0.6.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.5.1...0.6.0
[0.5.1]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.5.0...0.5.1
[0.5.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.4.0...0.5.0
[0.4.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/SGG-Modding/Hades2ModTemplate/compare/0fda8dfd5e2fac61eb377dd21f1f8b5874f15037...0.1.0
