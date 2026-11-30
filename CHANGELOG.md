# Changelog

## [Unreleased]

## [1.0.1] - 2026-11-30

### Fixed
- An event list's time zone read without a nullsafe call on an answer that is there.

## [1.0.0] - 2026-11-13

The first stable version. It requires `omnisense/contracts` `^1.0`, `omnisense/omnical` `^1.0` with no stability flag, so `composer require omnical/google` installs it in a project with Composer's default minimum-stability; the 1.x series follows semantic versioning. A tag `vX.Y.Z` is released by `.github/workflows/release.yml` once the package's CI passes on it.

- On omnisense/contracts' round 2 (5bac28b or later, still `^1.0@dev`): a 403 rateLimitExceeded
  or userRateLimitExceeded goes through the provider's Backoff (`Backoff::hold()`, GoogleProvider::HOLD,
  60 s: Google sends no Retry-After), so the next calls wait too, as after a 429. GoogleProvider
  takes the Backoff as a last, optional constructor argument; the factory gives it.
- First release: calendars (calendarList), events read (events.list each occurrence or the series,
  events.get) and written (insert, update on its etag, delete), free/busy (freebusy.query), over
  OAuth 2.0 with the token refreshed before it expires and once on a 401; Google's quotas and terms
  as `policy.json` (10,000 a minute per project, 600 a minute per user, 1,000,000 a day), a 403 rate
  limit read as a usage limit.
