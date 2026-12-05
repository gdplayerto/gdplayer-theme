# Changelog

All notable changes to the **GDPlayer Theme v1** repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.0.2] - 2026-12-05

### Added
- Added a reusable price card used on the buy pages.
- Added asset cache configuration for the backend and frontend.
- Added a Swoole Proxy changelog card to the changelog page and updated the navigation links.
- Added release notes for GDPlayer 5.0.0, Swoole Proxy 0.0.9 and RoadRunner Proxy 0.0.5 to the changelog page.
- Added sitemap response headers through the core response emitter, so they also work under long-running runtimes.

### Changed
- Updated the changelog page with the latest release notes, including the shared service control panel and the Docker improvements.
- Improved the changelog page: it now mirrors the core and plugin release notes, including the plugin and theme sync improvements and the settings migration table for 5.0.0.
- Improved the additional-features purchase page with a section for the premium plugins.
- Improved frontend assets: stylesheet version bump, a download page template and patch release notes.
- Improved homepage sections with search-snippet hints disabled and updated proxy documentation.
- Synced the changelog page with the latest core release notes, including quietly skipping video hosts that are no longer installed and more accurate playback statistics.
- Kept the changelog page in step with the latest core release notes, including the custom panel address.

### Fixed
- Fixed the pricing cards and pay buttons not matching the theme layout.
- Fixed dropdown fields not using the site colour for their focus border.

## [0.0.1] - 2026-08-27

### Added
- Updated changelog page template with comprehensive release notes for GDPlayer, Swoole Proxy, and RoadRunner Proxy plugins.
- Added Custom Headers configuration to the backend navigation bar.
- Updated Swoole and RoadRunner plugin changelog sections in the frontend theme.
- Added release notes and changelog template updates for latest system releases.

### Fixed
- Fixed raw advertisement handling in frontend views (`3cff287`).
- General theme stability and template bug fixes (`c3c2b7c`).

### Changed
- Updated frontend `changelog.twig` and `sitemap.php` templates (`41b6551`).
- Updated release notes and changelog documentation for v4.8.2 and v4.8.4 (`8dca858`, `5afc50f`, `5477766`, `0528f26`, `86bfb8e`, `5a58ccc`).

### Initial
- Initial release of GDPlayer Theme v0.0.1 (`0bd61d1`, `a20d37b`).
