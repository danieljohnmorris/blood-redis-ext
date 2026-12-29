# Changelog

## v0.1.2 — 2026-12-29

### Added
- **Property-based verification (`pkg/verify`):** Added 270 property trials verifying Redis Cluster `hash_slot` bounds (`< 16384`), `{tag}` hash-tag equivalence, and `StreamId.format`/`parse` round-trip invertibility (6/6 tests).

## v0.1.1 — 2026-12-29

### Security
- Hardened IPv6 redirects, `ReadToken` isolation, and cache/prefix bounds (`489b54c`).

## v0.1.0 — 2026-12-29
- Initial pure-Blood Redis Cluster, Streams, and RESP3 client-side tracking release.
