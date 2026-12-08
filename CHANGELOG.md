# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.6] - 2026-12-08

### Fixed

- Fixed a bug in Windows where asset downloads were broken - @lajbel
- Fixed a bug that made example assets not being stored correctly - @lajbel
- Fixed a bug in Windows where `npm run zip` was broken - @lajbel, @imaginarny

## [3.1.5] - 2026-04-23

### Fixed

- Fixed build errors due to an outdated vite.config file - @imaginarny

### Changed

- Sourcemaps are not generated in production mode by default - @imaginarny

## [3.1.4] - 2026-04-23

### Changed

- Updated package versions - @lajbel

## [3.1.3]

### Fixed

- Fixed little thing - @lajbel

## [3.1.2]

### Fixed

- Fixed example assets not working - @OrangeNote

## [3.0.1]

### Fixed

- fix: folders www now point to dist
- fix: vite now disables HMR

## [3.0.0]

### Added

- feat: new vite template

## [2.7.0]

### Added

- feat: fetch sprites from the example by @lajbel
- feat: add short option "-s" for spaces by @Shoozza in
  https://github.com/marklovers/create-kaplay/pull/7

### [Fixed]

- fix: readme issues by @Shoozza
- fix: vertical scrollbar issue by @Shoozza in
  https://github.com/marklovers/create-kaplay/pull/4
- fix: invisible comment line in help due to color choice by @Shoozza in
  https://github.com/marklovers/create-kaplay/pull/5
- fix: invalid commandline example by @Shoozza in
  https://github.com/marklovers/create-kaplay/pull/8
- fix: typo in help example description by @Shoozza in
  https://github.com/marklovers/create-kaplay/pull/6
- fix: examples not being fetched at all by @lajbel
