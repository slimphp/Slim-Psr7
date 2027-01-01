# Changelog

## [Unreleased]

### Fixed

- Keep the port of the URI in the `Host` header when it is not the default one

### Added
### Changed
### Deleted

## 1.9.0 - 2026-12-19

### Fixed

- Stop `withAddedHeader()` from changing the headers of the original request or response ([GHSA-qjg3-3jm7-c72h](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-qjg3-3jm7-c72h))
- Reject cookie domains and paths that contain `;` or control characters ([GHSA-4527-qqg9-hmh2](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-4527-qqg9-hmh2))

### Changed

- Match header names case-insensitively only, as PSR-7 requires. `_` no longer matches `-`, and a leading `http-` is no longer removed, so `getHeader('HTTP_ACCEPT')` no longer finds the `Accept` header and `withHeader('Content_Type', ...)` sets a header named `Content_Type` ([GHSA-wpq2-j7jw-g9rq](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-wpq2-j7jw-g9rq))

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.8.2...1.9.0

## 1.8.2 - 2026-12-07

### Fixed

- Reject URI hosts that would change the authority ([GHSA-fv8j-f4r5-c2gv](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-fv8j-f4r5-c2gv))

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.8.1...1.8.2

## 1.8.1 - 2026-11-15

### Fixed

- Parse nested uploaded files in linear time (#344, [GHSA-v5c2-ff5f-p98x](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-v5c2-ff5f-p98x))
- Fix PHP 8.6 deprecation warning (#343)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.8.0...1.8.1

## 1.8.0 - 2025-11-05

### Fixed

- Correct cookie expiration date format (#336)
- Add missing PHPUnit PHP annotations (#337)

### Added

- Add support for PHP 8.5 (#340)

### Changed

- Update composer dependencies and CI workflow (#334)
- Update squizlabs/php_codesniffer requirement from ^3.10 to ^3.13 (#330)
- Update symfony/polyfill-php80 requirement from ^1.29 to ^1.32 (#331)
- Update phpspec/prophecy requirement from ^1.19 to ^1.22 (#332)
- Update php-http/psr7-integration-tests requirement from ^1.4 to ^1.5 (#341)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.7.1...1.8.0

## 1.7.1 - 2025-05-13

### Fixed

- Fix PHPUnit deprecations (#311)

### Changed

- Improve composer.json (#310)
- Backports for 1.7.x (#328)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.7.0...1.7.1

## 1.7.0 - 2024-06-08

### Fixed

- Fix PHPStan errors (#281, #304)
- Fix implicitly nullable parameters (#305)
- Cast the `$port` parameter of `Uri::filterPort()` to string if it is not null (#295)

### Added

- Add support for PSR-7 version 2.0 (#289)
- Add support for PHP 8.3 (#309)

### Changed

- Drop support for PHP 7.4 (#276)
- Use PHP native types in `Header` (#277)
- Minor improvements (#274)
- Update for new compatibility tests (#283)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.6.0...1.7.0

## 1.6.2 - 2025-05-13

Update for the 1.6.x series that picks up changes from 1.5.x.

### Changed

- Backports for 1.6.x (#327)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.6.1...1.6.2

## 1.6.1 - 2023-04-17

### Fixed

- Reject newlines at end of header names ([GHSA-q2qj-628g-vhfw](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-q2qj-628g-vhfw), CVE-2023-30536)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.6.0...1.6.1

## 1.6.0 - 2022-11-05

- [209: PHPStan v1.0](https://github.com/slimphp/Slim-Psr7/pull/209) thanks to @t0mmy742
- [210: Update phpstan/phpstan requirement from ^1.0 to ^1.2](https://github.com/slimphp/Slim-Psr7/pull/210) thanks to @dependabot[bot]
- [211: Drop Support for PHP 7.3](https://github.com/slimphp/Slim-Psr7/pull/211) thanks to @nbayramberdiyev
- [212: Update phpspec/prophecy requirement from ^1.14 to ^1.15](https://github.com/slimphp/Slim-Psr7/pull/212) thanks to @dependabot[bot]
- [213: Update phpstan/phpstan requirement from ^1.2 to ^1.3](https://github.com/slimphp/Slim-Psr7/pull/213) thanks to @dependabot[bot]
- [214: Correct min. PHP version in README](https://github.com/slimphp/Slim-Psr7/pull/214) thanks to @nbayramberdiyev
- [216: Update phpstan/phpstan requirement from ^1.3 to ^1.4](https://github.com/slimphp/Slim-Psr7/pull/216) thanks to @dependabot[bot]
- [217: Update symfony/polyfill-php80 requirement from ^1.23 to ^1.24](https://github.com/slimphp/Slim-Psr7/pull/217) thanks to @dependabot[bot]
- [251: Avoid falsy comparison](https://github.com/slimphp/Slim-Psr7/pull/251) thanks to @nbayramberdiyev
- [252: Replace `setMethods` with `addMethods`](https://github.com/slimphp/Slim-Psr7/pull/252) thanks to @nbayramberdiyev
- [253: Minor improvements](https://github.com/slimphp/Slim-Psr7/pull/253) thanks to @nbayramberdiyev
- [254: Replace `assertFileNotExists()` method](https://github.com/slimphp/Slim-Psr7/pull/254) thanks to @nbayramberdiyev
- [255: Fix incorrect readable check](https://github.com/slimphp/Slim-Psr7/pull/255) thanks to @nbayramberdiyev
- [256: Encode special characters](https://github.com/slimphp/Slim-Psr7/pull/256) thanks to @nbayramberdiyev
- [258: Update symfony/polyfill-php80 requirement from ^1.24 to ^1.25](https://github.com/slimphp/Slim-Psr7/pull/258) thanks to @dependabot[bot]
- [259: Update phpstan/phpstan requirement from ^1.4 to ^1.5](https://github.com/slimphp/Slim-Psr7/pull/259) thanks to @dependabot[bot]
- [260: Update adriansuter/php-autoload-override requirement from ^1.2 to ^1.3](https://github.com/slimphp/Slim-Psr7/pull/260) thanks to @dependabot[bot]
- [261: Explicitly specify with phpdoc return types from interface](https://github.com/slimphp/Slim-Psr7/pull/261) thanks to @andrew-demb
- [263: Update phpstan/phpstan requirement from ^1.5 to ^1.6](https://github.com/slimphp/Slim-Psr7/pull/263) thanks to @dependabot[bot]
- [264: Cast header name to string](https://github.com/slimphp/Slim-Psr7/pull/264) thanks to @nbayramberdiyev
- [265: Update phpstan/phpstan requirement from ^1.6 to ^1.7](https://github.com/slimphp/Slim-Psr7/pull/265) thanks to @dependabot[bot]
- [266: Update symfony/polyfill-php80 requirement from ^1.25 to ^1.26](https://github.com/slimphp/Slim-Psr7/pull/266) thanks to @dependabot[bot]
- [267: Update phpstan/phpstan requirement from ^1.7 to ^1.8](https://github.com/slimphp/Slim-Psr7/pull/267) thanks to @dependabot[bot]
- [268: Update squizlabs/php_codesniffer requirement from ^3.6 to ^3.7](https://github.com/slimphp/Slim-Psr7/pull/268) thanks to @dependabot[bot]

## 1.5.2 - 2025-05-13

Update for the 1.5.x series that picks up changes from 1.4.x and also some backports from later versions.

### Fixed

- Reject newlines at end of header names ([GHSA-q2qj-628g-vhfw](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-q2qj-628g-vhfw), CVE-2023-30536) (#286)

### Changed

- Backports for 1.4.x (#325)
- Backports for 1.5.x (#326)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.5.1...1.5.2

## 1.5.1 - 2023-05-10

### Fixed

- Reject newlines at end of header names ([GHSA-q2qj-628g-vhfw](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-q2qj-628g-vhfw), CVE-2023-30536)

## 1.5.0 - 2021-09-23

Note: Version 1.5.0 drops support for PHP 7.2.

- [196: Fix late static bindings](https://github.com/slimphp/Slim-Psr7/pull/196) thanks to @Stilch
- [197: Update symfony/polyfill-php80 requirement from ^1.22 to ^1.23](https://github.com/slimphp/Slim-Psr7/pull/197) thanks to @dependabot[bot]
- [201: Added None to the allowed SameSite parameters in toHeader method.](https://github.com/slimphp/Slim-Psr7/pull/201) thanks to @halilsafakkilic
- [203: Fix test Uri with multiple slashes](https://github.com/slimphp/Slim-Psr7/pull/203) thanks to @t0mmy742

## 1.4.2 - 2025-03-18

A special release for people using Slim-Psr7 in projects that support PHP versions older than PHP 8.0, that also need to work on PHP 8.4.

### Fixed

- `Uri::getPath()` correctly normalises leading slashes
- `Uri` no longer double encodes user info

### Added

- Add support for PHP 8.4 (#325)

**Full Changelog**: https://github.com/slimphp/Slim-Psr7/compare/1.4.1...1.4.2

## 1.4.1 - 2023-05-10

### Fixed

- Reject newlines at end of header names ([GHSA-q2qj-628g-vhfw](https://github.com/slimphp/Slim-Psr7/security/advisories/GHSA-q2qj-628g-vhfw), CVE-2023-30536)

## 1.4.0 - 2021-05-08

- [175: Update symfony/polyfill-php80 requirement from ^1.18 to ^1.20](https://github.com/slimphp/Slim-Psr7/pull/175) thanks to @dependabot-preview[bot]
- [176: Update fig/http-message-util requirement from ^1.1.4 to ^1.1.5](https://github.com/slimphp/Slim-Psr7/pull/176) thanks to @dependabot-preview[bot]
- [177: Update http-interop/http-factory-tests requirement from ^0.7.0 to ^0.8.0](https://github.com/slimphp/Slim-Psr7/pull/177) thanks to @dependabot-preview[bot]
- [185: Fixed PHPUnit warning for deprecated method](https://github.com/slimphp/Slim-Psr7/pull/185) thanks to @t0mmy742
- [190: Added support for other schemes](https://github.com/slimphp/Slim-Psr7/pull/190) thanks to @Stilch
- [191: Fix StreamFactoryTest error](https://github.com/slimphp/Slim-Psr7/pull/191) thanks to @Stilch
- [192: Upgrade to GitHub-native Dependabot](https://github.com/slimphp/Slim-Psr7/pull/192) thanks to @dependabot-preview[bot]
- [194: Update squizlabs/php_codesniffer requirement from ^3.5 to ^3.6](https://github.com/slimphp/Slim-Psr7/pull/194) thanks to @dependabot[bot]
- [195: Ensure authorization header parsing is case insensitive](https://github.com/slimphp/Slim-Psr7/pull/195) thanks to @l0gicgate

## 1.3.0 - 2020-11-30

- [167: Added `@return $this` in `Message::withXXX` methods PHPDoc](https://github.com/slimphp/Slim-Psr7/pull/167) thanks to @noahboegli
- [169: Support PHP 8](https://github.com/slimphp/Slim-Psr7/pull/169) thanks to @edudobay
- [173: Update http-interop/http-factory-tests requirement from ^0.6.0 to ^0.7.0](https://github.com/slimphp/Slim-Psr7/pull/173) thanks to @dependabot-preview[bot]
- [174: Fix Code Style](https://github.com/slimphp/Slim-Psr7/pull/174) thanks to @l0gicgate

## 1.2.0 - 2020-08-20

- [155: Prohibited chars in reason phrase](https://github.com/slimphp/Slim-Psr7/pull/155) thanks to @mapogolions
- [156: Update fig/http-message-util requirement from ^1.1.2 to ^1.1.4](https://github.com/slimphp/Slim-Psr7/pull/156) thanks to @dependabot-preview[bot]
- [158: Update adriansuter/php-autoload-override requirement from ^1.0 to ^1.1](https://github.com/slimphp/Slim-Psr7/pull/158) thanks to @dependabot-preview[bot]
- [161: Update adriansuter/php-autoload-override requirement from ^1.1 to ^1.2](https://github.com/slimphp/Slim-Psr7/pull/161) thanks to @dependabot-preview[bot]
- [164: provide PSR-17 implementation (composer)](https://github.com/slimphp/Slim-Psr7/pull/164) thanks to @webmaster777
- [166: Add method returning client provided file path](https://github.com/slimphp/Slim-Psr7/pull/166) thanks to @hhovakimyan

## 1.1.0 - 2020-05-04

- [143: Use canonical phpdoc `@var` ordering](https://github.com/slimphp/Slim-Psr7/pull/143) thanks to @andrew-demb
- [148: Fix the default port if not defined (for https)](https://github.com/slimphp/Slim-Psr7/pull/148) thanks to @adriansuter
- [150: Patch cookies `get()` method in case a value is `null`](https://github.com/slimphp/Slim-Psr7/pull/150) thanks to @adriansuter
- [151: Fix Authorization Headers](https://github.com/slimphp/Slim-Psr7/pull/151) thanks to @adriansuter
- [154: Fix Fstat() assertion](https://github.com/slimphp/Slim-Psr7/pull/154) thanks to @l0gicgate

## 1.0.0 - 2020-01-05

- [135: Add test case to test rewind of cached streams](https://github.com/slimphp/Slim-Psr7/pull/135) thanks to @adriansuter
- [136: `UploadedFile::moveTo()` test cases for php overrides `copy` and `rename`](https://github.com/slimphp/Slim-Psr7/pull/136) thanks to @adriansuter
- [138: Update PHPStan to support PHP 7.4, and improve PSR-7 spec alignment](https://github.com/slimphp/Slim-Psr7/pull/138) thanks to @theodorejb
- [140: PHP 7.2 as minimal dependency](https://github.com/slimphp/Slim-Psr7/pull/140) thanks to @t0mmy742
- [141: PSR-12 + fully-qualified function calls](https://github.com/slimphp/Slim-Psr7/pull/141) thanks to @t0mmy742
- [142: Update php-autoload-override version](https://github.com/slimphp/Slim-Psr7/pull/142) thanks to @adriansuter

## 0.6.0 - 2019-10-05

- [125: Add support for PHP 7.4](https://github.com/slimphp/Slim-Psr7/pull/125) thanks to @theodorejb
- [127: Converting a non seekable stream to a string](https://github.com/slimphp/Slim-Psr7/pull/127) thanks to @mapogolions
- [129: Detaching a stream drops the cache](https://github.com/slimphp/Slim-Psr7/pull/129) thanks to @mapogolions
- [131: Require tests to pass on PHP 7.4 now that phpspec/prophecy is compatible](https://github.com/slimphp/Slim-Psr7/pull/131) thanks to @theodorejb
- [132: Fix composer scripts](https://github.com/slimphp/Slim-Psr7/pull/132) thanks to @adriansuter

## 0.5.0 - 2019-08-18

- [112: Upgrade getallheaders polyfill](https://github.com/slimphp/Slim-Psr7/pull/112) thanks to @danopz
- [114: Remove useless logic condition](https://github.com/slimphp/Slim-Psr7/pull/114) thanks to @mapogolions
- [115: Reduce method responsibility](https://github.com/slimphp/Slim-Psr7/pull/115) thanks to @mapogolions
- [116: cause status code 418 was added in 1.1.1](https://github.com/slimphp/Slim-Psr7/pull/116) thanks to @dominikzogg
- [119: Add header with empty array value must throw exception](https://github.com/slimphp/Slim-Psr7/pull/119) thanks to @mapogolions
- [120: Removed unnecessary validation](https://github.com/slimphp/Slim-Psr7/pull/120) thanks to @mapogolions
- [122: LSP violation](https://github.com/slimphp/Slim-Psr7/pull/122) thanks to @mapogolions
- [124: Add support for caching the underlying stream](https://github.com/slimphp/Slim-Psr7/pull/124) thanks to @akrabat

## 0.4.0 - 2019-08-02

- [96: Test case for \Slim\Psr7\NonBufferedBody::write()](https://github.com/slimphp/Slim-Psr7/pull/96) thanks to @adriansuter
- [98: Add `CODEOFCONDUCT.md` to export-ignore](https://github.com/slimphp/Slim-Psr7/pull/98) thanks to @adriansuter
- [99: Remove empty reason phrase check](https://github.com/slimphp/Slim-Psr7/pull/99) thanks to @kelunik
- [100: UploadedFileFactory - Failing to create a readable UploadedFile from string](https://github.com/slimphp/Slim-Psr7/pull/100) thanks to @dakujem
- [102: Add type-hints for nullable arguments](https://github.com/slimphp/Slim-Psr7/pull/102) thanks to @adriansuter
- [104: Remove redundant checks](https://github.com/slimphp/Slim-Psr7/pull/104) thanks to @mapogolions
- [107: Small rework of 'isReadable, isWriteable' methods.](https://github.com/slimphp/Slim-Psr7/pull/107) thanks to @m5ome
- [109: Fix test ServerRequestTest::testGetUploadedFiles](https://github.com/slimphp/Slim-Psr7/pull/109) thanks to @danopz
- [110: Fix: body missing in createFromGlobals](https://github.com/slimphp/Slim-Psr7/pull/110) thanks to @dominikzogg
- [111: Move getallheaders polyfill from require-dev to require](https://github.com/slimphp/Slim-Psr7/pull/111) thanks to @l0gicgate

## 0.3.0 - 2019-05-06

- [95: Fix UriFactory Host Detection Logic](https://github.com/slimphp/Slim-Psr7/pull/95) thanks to @l0gicgate

## 0.2.0 - 2019-05-05

- [88: Update composer require command on README](https://github.com/slimphp/Slim-Psr7/pull/88) thanks to @l0gicgate
- [93: Fix empty query string parsing bug in UriFactory::createFromGlobals()](https://github.com/slimphp/Slim-Psr7/pull/93) thanks to @l0gicgate
- [94: Add missing docblocks in Cookies](https://github.com/slimphp/Slim-Psr7/pull/94) thanks to @l0gicgate

## 0.1.0 - 2019-05-04

- [7: Transfer Slim-Http Codebase](https://github.com/slimphp/Slim-Psr7/pull/7) thanks to @l0gicgate
- [16: Restored composer.json from slimphp/Slim-Http](https://github.com/slimphp/Slim-Psr7/pull/16) thanks to @danopz
- [17: Http Factory PSR-17](https://github.com/slimphp/Slim-Psr7/pull/17) thanks to @danopz
- [18: Update phpstan to 0.10](https://github.com/slimphp/Slim-Psr7/pull/18) thanks to @danopz
- [19: Test with PHP 7.3](https://github.com/slimphp/Slim-Psr7/pull/19) thanks to @tuupola
- [21: PHP 7.1](https://github.com/slimphp/Slim-Psr7/pull/21) thanks to @danopz
- [22: Implement StatusCodeInterface](https://github.com/slimphp/Slim-Psr7/pull/22) thanks to @danopz
- [23: Add createFromGlobals() to ServerRequestFactory](https://github.com/slimphp/Slim-Psr7/pull/23) thanks to @akrabat
- [24: [Proposal] Support no output buffering in Slim 4](https://github.com/slimphp/Slim-Psr7/issues/24) thanks to @akrabat
- [26: Fix Authorization header tests](https://github.com/slimphp/Slim-Psr7/pull/26) thanks to @akrabat
- [27: Remove sudo usage from Travis-CI config](https://github.com/slimphp/Slim-Psr7/pull/27) thanks to @akrabat
- [28: Add integration test for request](https://github.com/slimphp/Slim-Psr7/pull/28) thanks to @danopz
- [29: Remove non PSR functionality](https://github.com/slimphp/Slim-Psr7/pull/29) thanks to @danopz
- [30: Add MAINTAINERS documentation](https://github.com/slimphp/Slim-Psr7/pull/30) thanks to @akrabat
- [32: Remove query string from REQUEST_URI](https://github.com/slimphp/Slim-Psr7/pull/32) thanks to @akrabat
- [33: UriFactory - Fix Default Environment Parameter Parsing](https://github.com/slimphp/Slim-Psr7/pull/33) thanks to @l0gicgate
- [35: Add early return if getallheaders() returns false](https://github.com/slimphp/Slim-Psr7/pull/35) thanks to @adriansuter
- [37: Update docblock to allow arrays as $value](https://github.com/slimphp/Slim-Psr7/pull/37) thanks to @adriansuter
- [39: Port of NonBufferedBody from Slim 3.x](https://github.com/slimphp/Slim-Psr7/pull/39) thanks to @1ma
- [40: Code Quality](https://github.com/slimphp/Slim-Psr7/pull/40) thanks to @l0gicgate
- [41: Support SameSite flag in Cookies](https://github.com/slimphp/Slim-Psr7/pull/41) thanks to @l0gicgate
- [42: Add testMoveToStream in UploadedFilesTest](https://github.com/slimphp/Slim-Psr7/pull/42) thanks to @l0gicgate
- [43: Add Early Return For getallheaders() false](https://github.com/slimphp/Slim-Psr7/pull/43) thanks to @l0gicgate
- [44: Remove Body Class](https://github.com/slimphp/Slim-Psr7/pull/44) thanks to @l0gicgate
- [45: Remove Various Docblocs](https://github.com/slimphp/Slim-Psr7/pull/45) thanks to @l0gicgate
- [46: Fix Content-Type Header Parsing](https://github.com/slimphp/Slim-Psr7/pull/46) thanks to @l0gicgate
- [47: Fix Tests section in README](https://github.com/slimphp/Slim-Psr7/pull/47) thanks to @l0gicgate
- [48: Add params to docblock](https://github.com/slimphp/Slim-Psr7/pull/48) thanks to @adriansuter
- [49: Any reason for root-namespaced php built-in functions?](https://github.com/slimphp/Slim-Psr7/issues/49) thanks to @adriansuter
- [50: Add two test cases to check for thrown exception](https://github.com/slimphp/Slim-Psr7/pull/50) thanks to @adriansuter
- [51: Remove root-namespace for built-in functions](https://github.com/slimphp/Slim-Psr7/pull/51) thanks to @adriansuter
- [52: Fix File Headers](https://github.com/slimphp/Slim-Psr7/pull/52) thanks to @l0gicgate
- [53: Remove Deprecated Assertion Methods From Tests](https://github.com/slimphp/Slim-Psr7/pull/53) thanks to @l0gicgate
- [54: Update Config Files & Introduce Static Analysis Check](https://github.com/slimphp/Slim-Psr7/pull/54) thanks to @l0gicgate
- [55: Add coveralls badge to README](https://github.com/slimphp/Slim-Psr7/pull/55) thanks to @l0gicgate
- [56: Add Repo Token and Service Name to Coveralls Config](https://github.com/slimphp/Slim-Psr7/pull/56) thanks to @l0gicgate
- [57: Remove php-coveralls Dependency](https://github.com/slimphp/Slim-Psr7/pull/57) thanks to @l0gicgate
- [59: Add test case for Collection::getIterator()](https://github.com/slimphp/Slim-Psr7/pull/59) thanks to @adriansuter
- [60: Add test case for createResponse() with non-empty reason phrase](https://github.com/slimphp/Slim-Psr7/pull/60) thanks to @adriansuter
- [62: Remove the autoload-dev files from the composer and put into tests/bootstrap.php](https://github.com/slimphp/Slim-Psr7/pull/62) thanks to @adriansuter
- [63: Add test cases for \Slim\Psr7\Uri](https://github.com/slimphp/Slim-Psr7/pull/63) thanks to @adriansuter
- [64: Add test case to check \Slim\Psr7\Response::filterReasonPhrase()](https://github.com/slimphp/Slim-Psr7/pull/64) thanks to @adriansuter
- [66: Add Strict Types](https://github.com/slimphp/Slim-Psr7/pull/66) thanks to @l0gicgate
- [67: Test case for non-readable or invalid uri metadata](https://github.com/slimphp/Slim-Psr7/pull/67) thanks to @adriansuter
- [68: More tests for NonBufferedBody](https://github.com/slimphp/Slim-Psr7/pull/68) thanks to @1ma
- [69: Add test cases for invalid header names and values](https://github.com/slimphp/Slim-Psr7/pull/69) thanks to @adriansuter
- [70: Refactor Header Parsing](https://github.com/slimphp/Slim-Psr7/pull/70) thanks to @l0gicgate
- [71: Add Header Test](https://github.com/slimphp/Slim-Psr7/pull/71) thanks to @adriansuter
- [72: PHPUnit problems with getallheaders()](https://github.com/slimphp/Slim-Psr7/issues/72) thanks to @adriansuter
- [73: Missing file header in src/Header.php](https://github.com/slimphp/Slim-Psr7/issues/73) thanks to @adriansuter
- [74: Add file header docblock](https://github.com/slimphp/Slim-Psr7/pull/74) thanks to @adriansuter
- [76: Add getallheaders polyfill dependency to composer.json](https://github.com/slimphp/Slim-Psr7/pull/76) thanks to @adriansuter
- [77: Ensure Headers::setHeader preserves original case](https://github.com/slimphp/Slim-Psr7/pull/77) thanks to @l0gicgate
- [78: Ensure getHeader's default argument is validated and trimmed](https://github.com/slimphp/Slim-Psr7/pull/78) thanks to @l0gicgate
- [79: [WIP] Add test cases for \Slim\Psr7\UploadedFile in sapi mode](https://github.com/slimphp/Slim-Psr7/pull/79) thanks to @adriansuter
- [80: Add test case for protected \Slim\Psr7\Stream::attach method](https://github.com/slimphp/Slim-Psr7/pull/80) thanks to @adriansuter
- [81: UploadedFilesTest tests UploadedFile](https://github.com/slimphp/Slim-Psr7/issues/81) thanks to @adriansuter
- [82: Add test coverage for Headers::parseAuthorizationHeader](https://github.com/slimphp/Slim-Psr7/pull/82) thanks to @l0gicgate
- [83: Add test coverage for thrown exception in RequestFactory::createRequest](https://github.com/slimphp/Slim-Psr7/pull/83) thanks to @l0gicgate
- [84: Add tests for all StreamFactory methods](https://github.com/slimphp/Slim-Psr7/pull/84) thanks to @l0gicgate
- [85: Rename UploadedFilesTest to UploadedFileTest](https://github.com/slimphp/Slim-Psr7/pull/85) thanks to @l0gicgate
- [86: Add test coverage for Stream::getMetadata](https://github.com/slimphp/Slim-Psr7/pull/86) thanks to @l0gicgate
- [87: Add exceptions to unusable NonBufferedBody methods](https://github.com/slimphp/Slim-Psr7/pull/87) thanks to @l0gicgate
