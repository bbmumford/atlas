# Changelog

## [0.2.0](https://github.com/bbmumford/atlas/compare/v0.1.0...v0.2.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* remove the deprecated FlyBindResolver alias, DefaultBindResolver and Region
* LoomPlatform is removed; pass Detect() (or a DetectWith result) where it was passed.
* SourcePlatformEnv, SourceInterface and SourceK8sDownward change value, and PlatformInfo is loom's interface type.

### Features

* atlas's PlatformInfo and AddressSource are loom's ports types, and every detector names sources in loom's spellings ([b617cd9](https://github.com/bbmumford/atlas/commit/b617cd9c16b4381da50f27eb0ccfa7fcc350fad7))
* LoomPlatform is removed, since Detect's platform is loom's ports.PlatformInfo itself ([ef4983b](https://github.com/bbmumford/atlas/commit/ef4983bfae57d995e86c31748d752a23690c673d))


### Bug Fixes

* go.mod requires loom v0.1.0 and aether v0.1.0 with no local replaces, and Go 1.27.4 ([bfa41dd](https://github.com/bbmumford/atlas/commit/bfa41dd32355fc8f7ab5c98978538031a83ebc12))


### Code Refactoring

* remove the deprecated FlyBindResolver alias, DefaultBindResolver and Region ([98555dc](https://github.com/bbmumford/atlas/commit/98555dc4a795e7d0671ec2ff4d088ae5a161ab55))
