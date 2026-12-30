# blood-redis-ext

Pure-Blood, zero-capability (`caps: []`), zero-FFI **Redis Cluster, Redis Streams, and RESP3 `CLIENT TRACKING` L1 cache invalidation** companion library for [Blood](https://blood-lang.org) `v0.0.26` (`pkg/redis`).

[![CI](https://github.com/danieljohnmorris/blood-redis-ext/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/blood-redis-ext/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-blood--redis--ext-dc1f3a)](https://danieljohnmorris.github.io/blood-redis-ext/)
[![Version](https://img.shields.io/badge/version-v0.1.2-222)](https://github.com/danieljohnmorris/blood-redis-ext/releases/tag/v0.1.2)
[![Capabilities](https://img.shields.io/badge/caps-none%20(%5B%5D)-brightgreen)](./package.blood)
[![blood.so](https://img.shields.io/badge/blood.so-listed-dc1f3a)](https://blood.so/project/danieljohnmorris--blood-redis-ext/?utm_source=github&utm_medium=badge)

- **Documentation (v0.1.2):** [danieljohnmorris.github.io/blood-redis-ext/](https://danieljohnmorris.github.io/blood-redis-ext/)

## Features

- **Redis Cluster Routing (`cluster.blood`):**
  - Exact CRC16-CCITT (XMODEM) in O(1) auxiliary space, verified against the official Redis test vector (`"123456789"` → `0x31C3`).
  - Exact `{hashtag}` slot calculation (`hash_slot`, `hash_slot_bytes`) over 16,384 slots.
  - Strict `MOVED` / `ASK` redirect parser (IPv4, bracketed IPv6, RFC 1123 hostnames, and empty-host `:port` `InheritPeer` redirects), bounded 16,384-slot `SlotTable`, and integrated `handle_redirect()` enforcing `RedirectTracker` hop ceilings (`MOVED` updates table; `ASK` preserves table and sets `needs_asking: true` — send `ASKING` + command on the same target connection without intervening commands).
- **Redis Streams (`streams.blood`):**
  - Bounded `StreamId` (`3..=41` bytes `<ms>-<seq>` parser, formatter, and ordering).
  - Two-pass, single-allocation RESP encoders for `XADD` (`MAXLEN = / ~`), `XGROUP CREATE` (`MKSTREAM`), `XREADGROUP` (`COUNT`, `BLOCK`, `NOACK`), `XACK`, `XPENDING`, and `XAUTOCLAIM` with binary-safe field values, UTF-8 identifiers, Redis signed 64-bit integer checks, and an exact 16 MiB frame ceiling.
- **RESP3 `CLIENT TRACKING` L1 Cache (`tracking.blood`):**
  - Two-pass encoders for `CLIENT TRACKING ON` (`BCAST`, non-overlapping `PREFIX`, `OPTIN`, `OPTOUT`, `REDIRECT`, opt-in `NOLOOP` defaulting to `false`) and `CLIENT TRACKING OFF`.
  - Bounded `TrackingCache` backed by an O(1) indexed doubly-linked FIFO pool (`order_nodes <= max_entries`), enforcing `MAX_KEY_BYTES`, `max_entries`, and `max_total_bytes`, with race-free `begin_read()` / `commit_read()` tokens, targeted invalidation, and `invalidate_all()` flush-all push support.

## Installation

```bash
blood pkg add github:danieljohnmorris/blood-redis-ext
```

## Quickstart

```blood
import redis_ext

// 1. Cluster slot routing + bounded MOVED/ASK handling
let slot = redis_ext.hash_slot("{user:42}:profile")
let table = redis_ext.SlotTable.new()
table.assign_range(0u16, 16383u16, "127.0.0.1:6379")?
let tracker = redis_ext.RedirectTracker.new()?
let redir = redis_ext.parse_redirect("-MOVED $slot 127.0.0.1:6381")?
let decision = table.handle_redirect(mut tracker, slot, redir, "127.0.0.1")?

// 2. Redis Streams
let cmd = redis_ext.encode_xadd(
    "orders",
    .Auto,
    [redis_ext.StreamField { name: "id", value: std.bytes.of_str("42") }],
    .Approx(1000),
)?

// 3. RESP3 CLIENT TRACKING L1 cache (race-free in-flight reads)
let cache = redis_ext.TrackingCache.new(4096, 16_777_216)?
let tok = cache.begin_read("user:42")?
// ... fetch from Redis ...
cache.commit_read(tok, payload, now_ms, 60_000)
cache.apply_invalidation(.Some(["user:42"])) // or cache.invalidate_all()
```

## Verification

```bash
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## License

MIT License — Copyright (c) 2026 Daniel John Morris. See [LICENSE](LICENSE).
