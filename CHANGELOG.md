# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Kirby 6 support.** The plugin runs unchanged on Kirby 5 and Kirby 6; the
  test suite runs against both in CI (PHP 8.2 to 8.5).
- **Warm Up Cache** button in the Panel: requests every published page in
  every language anonymously so the pages cache (file or Redis) is filled
  right after a clear. Runs in batches with a progress bar.
- `cacher()->warmup()`, `cacher()->warmupUrls()` and `site()->warmupCache()`
  for deploy scripts; `GET /api/plugin/cacher/warmup-urls` and
  `POST /api/plugin/cacher/warmup` (admin-only, only URLs from the list are
  ever requested).
- `akibeo.cacher.warmup` options: `urls` (extra URLs for route-only pages),
  `exclude` (page ids or globs), `excludeTemplates` (template names or globs,
  `data-*` by default so data-only pages are never requested), `timeout`,
  `delay` and `batch`.

### Security

- The API routes and the Panel view are now admin-only. Before, any logged-in
  Panel user could clear caches and see the cache path on the server.
- CI runs with a read-only token and actions pinned to commit SHAs.

## [1.0.0] - 2026-10-07

First release as a Composer package. Replaces the `kirby-akibeo-cacher` folder
that was copied into each site.

### Added

- Panel view "Cache Manager" with file cache and Redis pages cache stats and a
  Clear Cache button.
- `akibeo.cacher.namespaces` option: named cache namespaces get their own stats
  and Clear button, and `site()->clearCacheNamespace($name)`.
- `cacher()` helper and the `Akibeo\Cacher\Cacher` class, so deploy scripts can
  call `cacher()->clear()` without the Panel.

### Changed

- Redis is detected from `cache.pages`; the `akibeo.cacher.useRedis` option is
  gone and is ignored when still present.
- Redis is cleared by key prefix only, never with `FLUSHDB`: through Kirby's own
  prefix-scoped `flush()` on Kirby 5.5 and later, and with `SCAN` + `DEL` on
  older versions. Clearing is refused when the cache has no prefix.
- Stats `SCAN` only this site's keys instead of `KEYS *` on the whole database.
- Clearing the file cache keeps `index.html`, `.gitignore`, `.gitkeep` and
  `.htaccess` placeholders.
