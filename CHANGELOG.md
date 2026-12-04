# Changelog

All notable changes to this project are documented here.

## [4.0.1] - 2026-12-04

### Security
- Require HTTPS for Steam Web API profile requests so the API key is not sent over plaintext HTTP.

### Changed
- Update the locked Triangle Engine and Symfony patch releases.
- Point package documentation links to the current Triangle documentation site.

### Added
- Add package security and support policies plus repository-specific agent instructions.
- Cover Steam HTTPS transport with an injected-client regression test.

## [4.0.0] - 2026-12-04

### Changed
- Migrate the package to Triangle Engine 9, Localzet HTTP 3, and Localzet Server 7.
- Require PHP 8.2 or newer and replace the old cURL option contract with HTTP client options.

### Added
- Add provider-response, redirect, and HTTP client integration coverage.
