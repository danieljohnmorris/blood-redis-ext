# Contributing to `blood-nats`

Thank you for your interest in contributing to `blood-nats`!

## Requirements

- Blood toolchain `0.0.26` (`blood --version`)

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## Guidelines

- Keep `blood-nats` pure Blood with `caps: []` (zero host capabilities, zero C/CRT FFI).
- Never leak `auth_token`, `pass`, `jwt`, or `sig` in `Show` implementations or error strings.
- Add fragmented-chunk parser tests and negative validation tests for every protocol change.
