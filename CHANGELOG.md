# Changelog

## [2026.2.2](https://github.com/davidsneighbour/hugov/compare/v2026.2.1...v2026.2.2) (2026-12-18)

### Build

* **config:** update dependabot configuration ([b599354](https://github.com/davidsneighbour/hugov/commit/b599354675744a0fee7e3a25a89faed304ef3fba))
* **deps:** update dependencies ([c41ced2](https://github.com/davidsneighbour/hugov/commit/c41ced2845835c792fe38251cb3e0bb0f08cdcec))

## [2026.2.1](https://github.com/davidsneighbour/hugov/compare/v2026.2.0...v2026.2.1) (2026-11-21)

### Build

* **deps:** bump actions/checkout from 6.0.3 to 7.0.1 ([#67](https://github.com/davidsneighbour/hugov/issues/67)) ([5e1af3b](https://github.com/davidsneighbour/hugov/commit/5e1af3bccdcea0648a53829fad44297412e3c795))
* **deps:** update actions/setup-node action to v7 ([#73](https://github.com/davidsneighbour/hugov/issues/73)) ([8fe2278](https://github.com/davidsneighbour/hugov/commit/8fe22787a1c9fe07db7008d4915c145ef0a404f8))

## [2026.2.0](https://github.com/davidsneighbour/hugov/compare/v2026.1.0...v2026.2.0) (2026-11-21)

### Features

* **hugov:** use the standard build from Hugo v0.170.0 ([cac073c](https://github.com/davidsneighbour/hugov/commit/cac073cae267b79c18668226e0276a2fbe0bd806))

### Build

* **deps:** bump js-yaml from 4.1.0 to 4.2.0 in the npm_and_yarn group across 1 directory ([#60](https://github.com/davidsneighbour/hugov/issues/60)) ([a6aa2a1](https://github.com/davidsneighbour/hugov/commit/a6aa2a15e33f098f1030ced4ec35e3fe88637f15))
* **deps:** replace deprecated @davidsneighbour/tools ([eec2ae2](https://github.com/davidsneighbour/hugov/commit/eec2ae2cb38c1ebf7eb871bc352cc59792b17087))

## [2026.1.0](https://github.com/davidsneighbour/hugov/compare/v2026.0.0...v2026.1.0) (2026-06-05)

### Features

* **hugov:** flavor selection, checksums, multi-arch, new commands + bats tests ([e3a0d0d](https://github.com/davidsneighbour/hugov/commit/e3a0d0d44b0eea7897f6d95fe75e7e8c9ec900b9))

### Build

* cleanup markdown linting ([867d7af](https://github.com/davidsneighbour/hugov/commit/867d7afe7eb77800fc15776db0021ae45d5ab66e))

### CI

* **fix:** update lint workflow ([d083447](https://github.com/davidsneighbour/hugov/commit/d083447a91c5de19644e7429c4f72a3d75247d68))

## [2026.0.0](https://github.com/davidsneighbour/hugov/compare/v2025.0.0...v2026.0.0) (2026-06-05)

### Bug Fixes

* enable strict mode with an error trap ([e064c2c](https://github.com/davidsneighbour/hugov/commit/e064c2c754ee9cf02e53ef5bfe90be74adf7ee8e))
* make download floor deliberate and configurable ([cd3ac3b](https://github.com/davidsneighbour/hugov/commit/cd3ac3bdde8fca880458ef1a01977847e59cdf91))
* read package.json from script dir for --version ([275c54d](https://github.com/davidsneighbour/hugov/commit/275c54d01f27c6e512a0240e665484a2ceb98201))

### Build

* add scratch files to gitignore ([a1569f4](https://github.com/davidsneighbour/hugov/commit/a1569f4973f1e42f973989ee08221d45235a2a62))
* rework release system ([14b2a73](https://github.com/davidsneighbour/hugov/commit/14b2a730df1054e2adfb7b11f708013fe0d21113))
* update package.json ([a787859](https://github.com/davidsneighbour/hugov/commit/a78785991ab8be0828a9ab76d442a5bd0cb65cc8))
* **vscode:** add workspace configuration ([14f199f](https://github.com/davidsneighbour/hugov/commit/14f199f4545235daaad6bd719cce1f32dc3cce15))

### CI

* lint the script with shellcheck ([8c85f0e](https://github.com/davidsneighbour/hugov/commit/8c85f0e3ca13915e5f8475a1b7ad38170f5e1aa5))

### Documentation

* **fix:** update license year ([e40e28c](https://github.com/davidsneighbour/hugov/commit/e40e28c2424c36948b83c01ed43f41273f455f62))

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [2025.0.0](https://github.com/davidsneighbour/hugov/compare/v2024.2.4...v2025.0.0) (2025-07-13)

## [2024.2.4](https://github.com/davidsneighbour/hugov/compare/v2024.2.3...v2024.2.4) (2025-07-13)

## [2024.2.3](https://github.com/davidsneighbour/hugov/compare/v2024.2.2...v2024.2.3) (2025-07-13)


### Bug Fixes

* limit downloads to 0.140+ ([f5d174c](https://github.com/davidsneighbour/hugov/commit/f5d174c54bcc4f0e388a6a4a02c17f5816b4e5c1))

## [2024.2.2](https://github.com/davidsneighbour/hugov/compare/v2024.2.1...v2024.2.2) (2024-12-16)


### Bug Fixes

* add check if downloaded file exist and fail more graceful ([9f42a79](https://github.com/davidsneighbour/hugov/commit/9f42a797f2d093085bbfb8a08d7ef6c9d4c5b03a))

## [2024.2.1](https://github.com/davidsneighbour/hugov/compare/v2024.2.0...v2024.2.1) (2024-11-07)


### Bug Fixes

* proper path evaluation to downloaded executables ([d6e2fd2](https://github.com/davidsneighbour/hugov/commit/d6e2fd238dc303b7a04c7db3cc655a4d9502d67d))

## [2024.2.0](https://github.com/davidsneighbour/hugov/compare/v2024.1.3...v2024.2.0) (2024-11-07)


### Features

* add --update option to load latest version and link it ([bc259d9](https://github.com/davidsneighbour/hugov/commit/bc259d95ae437337e19e6e983fb16e7b7b3ba409))


### Bug Fixes

* proper download paths for v0.102.3 to v0.102.0 ([a730031](https://github.com/davidsneighbour/hugov/commit/a730031a2511ee331f811812c253a8f9737bfc35))
* proper version range check for downloads ([0ca4ea6](https://github.com/davidsneighbour/hugov/commit/0ca4ea67fc01ea57845c731f55bca4cae3cb997b))

## [2024.1.3](https://github.com/davidsneighbour/hugov/compare/v2024.1.2...v2024.1.3) (2024-10-27)

## [2024.1.2](https://github.com/davidsneighbour/hugov/compare/v2024.1.1...v2024.1.2) (2024-10-27)

## [2024.1.1](https://github.com/davidsneighbour/hugov/compare/v2024.1.0...v2024.1.1) (2024-10-27)

## 2024.1.0 (2024-10-27)


### Features

* add initial --list, --link, --download functionalities ([fffce37](https://github.com/davidsneighbour/hugo-versioning/commit/fffce372f9c477e7be44ac7865399b7bb531de98))


### Bug Fixes

* proper path to extended version ([406cba5](https://github.com/davidsneighbour/hugo-versioning/commit/406cba590942e799a8402740a3dd5e0f2649330f))
