# Changelog

All notable changes to libhive are documented here.

## [v1.1.1]

- Added Windows (MinGW-w64) support: portable `struct iovec`/`ssize_t` handling,
  `GetTickCount64()` monotonic clock, Makefile target/prefix detection, and
  Wine-compatible test execution (`TEST_RUNNER`).
- Documented the deferred DATA provider contract: a data source which has no
  bytes right now returns `HIVE_ERR_WOULDBLOCK` and keeps its callback
  registered, while returning `0` without `HIVE_DATA_FLAG_EOF` unregisters the
  source (the trailers submission path). Conflating the two makes a
  temporarily empty provider lose its source.
- Documented the session thread affinity: `hive_session_send()`,
  `hive_session_recv()` and the submit functions must be serialized by the
  caller.

## [v1.1.0]

- Hardened HPACK memory safety, GOAWAY reassembly, SETTINGS flood accounting,
  receive-side backpressure, HTTP messaging validation, and HPACK encoder
  transactions.
- Published stream-state values, declared 64-bit POSIX Linux/OpenBSD support,
  removed the unused `strlcpy`/`strlcat` compatibility layer, and expanded
  reproducible Linux/OpenBSD validation coverage.

## [v1.0.1]

- Fixed send-queue iovec-offset handling after automatic flushes.
- Made mandatory receive-side control-frame enqueue failures fail closed.
- Added regressions for those queue-failure paths.

## [v1.0.0]

- Initial public release of the standalone HTTP/2 framing and HPACK engine.
