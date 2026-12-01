## [1.1.9](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.8...1.1.9) (2026-12-01)


### Bug Fixes

* **android:** bump ionfilesystem-android to 2.0.0 ([#31](https://github.com/ionic-team/cordova-outsystems-file/issues/31)) ([f5a1da0](https://github.com/ionic-team/cordova-outsystems-file/commit/f5a1da04630293f93f43993ff96c664a5395a210))

## [1.1.8](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.7...1.1.8) (2026-11-03)


### Bug Fixes

* **ios:** bump IONFilesystemLib to 2.0.1 and propagate getFileURL errors ([#30](https://github.com/ionic-team/cordova-outsystems-file/issues/30)) ([e9dbe8b](https://github.com/ionic-team/cordova-outsystems-file/commit/e9dbe8b995424de43e3313b34c1c004711102b50))

## [1.1.7](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.6...1.1.7) (2026-10-15)

## [1.1.6](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.5...1.1.6) (2026-10-01)


### Bug Fixes

* **android:** contain Directory-scoped paths to their target directory ([#28](https://github.com/ionic-team/cordova-outsystems-file/issues/28)) ([7fced52](https://github.com/ionic-team/cordova-outsystems-file/commit/7fced52418c4c3b76b97e25d5021e47de7879c2a))

## [1.1.5](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.4...1.1.5) (2026-10-01)


### Bug Fixes

* **android:** remove q dependency from before_plugin_install hook ([#27](https://github.com/ionic-team/cordova-outsystems-file/issues/27)) ([8dacb4f](https://github.com/ionic-team/cordova-outsystems-file/commit/8dacb4f89f08a8e1b69a29c24db66e938054ff16))

## [1.1.4](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.3...1.1.4) (2026-09-18)


### Bug Fixes

* Cordova iOS 8 / MABS 13 compatibility and SPM support ([#26](https://github.com/ionic-team/cordova-outsystems-file/issues/26)) ([7bfbaf2](https://github.com/ionic-team/cordova-outsystems-file/commit/7bfbaf279c16558e07b51f92b79a97f5123eeaa9))

## [1.1.3](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.2...1.1.3) (2026-09-08)


### Bug Fixes

* **ios:** raw file paths without a scheme couldn't be accessed ([f8fc7cc](https://github.com/ionic-team/cordova-outsystems-file/commit/f8fc7ccabe6f6914933e2d62b7ee01a53e81d77a))

## [1.1.2](https://github.com/ionic-team/cordova-outsystems-file/compare/1.1.1...1.1.2) (2026-07-14)


### Bug Fixes

* **android:** Remove kapt and custom maven repo ([#24](https://github.com/ionic-team/cordova-outsystems-file/issues/24)) ([87c6d64](https://github.com/ionic-team/cordova-outsystems-file/commit/87c6d643cecf51e9b1e720f79e18fb8a4a5bbc8b))

## [1.1.1]

### Fixes

- **iOS**: Bump `IONFilesystemLib` to `1.1.2` to fix inconsistent error codes when file is missing.

## [1.1.0]

### 21-01-2026

### Feature

- Allow reading parts of a file with `offset` and `length`.

## [1.0.3]

### 13-01-2026

### Chores

- **android**: Remove unused dependencies to `oscore` and `oscordova`.

## [1.0.2]

### 01-09-2025

### Fixes

- **iOS** Do not add trailing slash to files
- Usage of Synapse in OutSystems wrapper.

## [1.0.1]

### 27-05-2025

- Fix: Duplicated `Constants` struct build error on iOS.

## [1.0.0]

### 26-05-2025

- Feat: Implement plugin methods: `readFile`, `readFileInChunks`, `writeFile`, `appendFile`, `deleteFile`, `mkdir`, `rmdir`, `readdir`, `getUri`, `stat`, `rename`, `copy`.
