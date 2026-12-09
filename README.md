> **Moved.** This guard is now `ephemera` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# ephemera

**Sensitive responses marked `no-store` — secret data proven kept out of caches both ways in CI.**

A response with personal or authenticated data sent without cache directives can
be stored by the browser's disk cache and by **shared** caches (a corporate
proxy, a CDN). The next person on that cache — or anyone who reads the disk later
— gets the secret (CWE-525). `ephemera` runs the response through a minimal shared
cache and shows the secret being retained without directives, then kept out with
`Cache-Control: no-store` — on every push — while public assets stay cacheable.

```
cache.handle("/account", GET 200, headers_unsafe(sensitive=True), SECRET)
    ─► cache keeps SECRET                 → EXPOSED (the risk)
cache.handle("/account", GET 200, headers_safe(sensitive=True), SECRET)
    ─► cache stores nothing                → NO-STORE
headers_safe(sensitive=True)               ─► Cache-Control: no-store, Pragma: no-cache
cache.handle("/logo.png", GET 200, headers_safe(sensitive=False), …)
    ─► cached (public asset)               → OK
```

## How it works

[`ephemera.py`](ephemera.py):

- **`headers_safe(sensitive)`** — adds `Cache-Control: no-store` and
  `Pragma: no-cache` when the response is sensitive, and `public, max-age=3600`
  when it isn't, so caching is denied only where it matters.
- **`SharedCache`** — a small RFC-flavoured cache: it stores a `GET`/`200`
  response unless `Cache-Control` says `no-store`/`private`. The test uses it as
  an oracle to prove what a real cache would retain.
- **`headers_unsafe`** — never sets cache directives, included only to
  demonstrate the retention.

## Run it

Requires Docker.

```bash
bash tests/run_cache.sh
```

Expected tail:

```
 ephemera cache-control: 6 passed, 0 failed
```

## Layout

```
ephemera.py            headers_safe (no-store for sensitive) + SharedCache (the oracle) + headers_unsafe (demo)
tests/test_ephemera.py the two-way proof (sensitive body retained without directives, then kept out; public still cached)
tests/run_cache.sh     runs it in a pinned Python image
.github/workflows/     CI: the cache-control proof + shellcheck
```

## Limits (what this does and does not prove)

- **`no-store` is the right directive for secrets — not just `no-cache`.**
  `no-cache` permits storage with revalidation; `no-store` forbids storing at all.
  Use `no-store` for authenticated/personal responses.
- **Classify responses correctly.** The control is only as good as the
  "sensitive" decision; default authenticated endpoints to no-store and
  explicitly opt public, cacheable assets in.
- **Caching isn't the only leak path.** Also keep secrets out of URLs (they land
  in history, referers, logs — see the companion `ticket` signed-URL repo) and
  out of logs (companion `shroud` repo).
- **`headers_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
