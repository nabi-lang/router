# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.1.0 (2026-12-30)

First release.

- `Router`: `get`, `post`, `put`, `patch`, `delete`, `route`; patterns
  with `{name}` and `{name..}`, the most exact first; `nest`, `with`,
  `files`, `on_error`, `max_body`. HEAD, OPTIONS and 405 by themselves.
- `Context`: typed `param`, `query` and `form` fields, `json`, `text`,
  `bytes`, `cookie`, a request id.
- `Failure` and `fail` for errors with a status; `json`, `html`,
  `redirect`, `no_content` for answers.
- Middleware `sessions` (signed cookies), `cors`, `timeout`, and with the
  `trace` feature `tracing`.
- `serve` with graceful shutdown; `Tester` for tests without a socket.
- Needs Nabi 0.2.17 or later.
