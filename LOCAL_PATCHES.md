# Local Patches

Patches carried on this fork that are not (yet) upstreamed. Reapply after
`git pull` if the upstream changes touch any of the files below.

The Ladybird project does not accept pull requests from non-maintainers
(see `CONTRIBUTING.md`), so local patches here are living on the fork
(`github.com/vonstegen/ladybird`, `master`) and are reapplied on top of
upstream `master` as needed.

---

## `aia-macos-unblock` — drop the `#ifndef AK_OS_MACOS` guard

**Why:** PR #10661 (merged 2026-08-30) added AIA fetching on Linux using
`SSL_CTX_set_cert_verify_callback`. The original commit
(`2f6e5999f0`) gated the AIA path with `#ifndef AK_OS_MACOS` because the
assumption at the time was that macOS libcurl uses Apple's SecureTransport
and so cannot expose an `SSL_CTX` for our callback. On this fork's
`arm64-osx-dynamic` vcpkg install that assumption is wrong: libcurl links
against OpenSSL 3 (`libssl.3.dylib`, `libcrypto.3.dylib`; runtime strings
contain `OpenSSL verify result:`), so the runtime check
`curl_uses_openssl && aia_collector` inside `configure_ssl_context`
already returns true there. The compile-time guard was hiding a working
code path.

**What the patch does:**

| File | Change |
|------|--------|
| `Services/RequestServer/Request.cpp` | Drop both `#ifndef AK_OS_MACOS` guards (one in `configure_ssl_context` around the `apply_aia_verification` call, one in `Request::handle_fetch_state` around the `AIACollector` allocation and `CURLOPT_SSL_CTX_DATA` registration). |
| `Tests/LibWeb/test-web/Application.cpp` | Add `--run-aia-tests` opt-in flag for `test-web`, after the existing `--run-ui-process-session-history-tests` line. |
| `Tests/LibWeb/test-web/Application.h` | Add `bool run_aia_tests { false };` after `bool run_ui_process_session_history_tests`. |
| `Tests/LibWeb/test-web/main.cpp` | Inside `skip_aia_tests_on_apple`, allow the test to run when `app.run_aia_tests` is true. Default macOS behavior is unchanged (test still skipped unless the flag is passed). |

**Upstream commits being modified:**
- `2f6e5999f0` "RequestServer: Implement AIA fetching, for sites with broken cert chains"

**Commits on this fork carrying the patch:**
- `7db32b735b` "RequestServer: Run the AIA chain on macOS; the platform guard is redundant"
- `06543d69e7` "test-web: Add --run-aia-tests opt-in flag for Apple platforms"

**Risk:** None under the current vcpkg toolchain. The runtime guard
`curl_uses_openssl && aia_collector` is the real safeguard: on any future
Apple port where libcurl is SecureTransport-backed, that check is false
and `apply_aia_verification` is skipped, identical to today.

**Verification (run on `darwin arm64-dynamic`, M-series):**

```bash
# Build
cmake --build Build/release -j$(sysctl -n hw.ncpu)

# Unit tests for the AIA parsing primitives
./Build/release/bin/TestAIA          # 8/8 passed

# End-to-end AIA test (opt-in on macOS)
./Build/release/bin/test-web --test-mode --headless=text \
    --run-aia-tests \
    -f aia-cert-fetching

# Expected: Pass: 1, Fail: 0
# .actual.txt and .diff.txt empty against Text/expected/aia-cert-fetching.txt
```

**Status:** Carry-only. Not a PR. Not pushing to upstream.
Per `CONTRIBUTING.md`, PRs from non-maintainers are not accepted. The
patch lives on the fork and is reapplied after pull.

**To reapply after `git pull`:**

The patch is committed on `master`, so `git pull --rebase fork master`
followed by rebuilding is sufficient. If upstream changes touch
`Services/RequestServer/Request.cpp` or the three `test-web/*` files,
rebase may report conflicts. Resolve by hand:

```bash
# Pull latest upstream
git fetch origin master
git rebase origin/master

# If conflict in Request.cpp: keep both runtime guards (the
# `if (curl_uses_openssl && aia_collector)` check) and remove the
# `#ifndef AK_OS_MACOS` / `#endif` lines around them.

# If conflict in test-web/*: keep the `--run-aia-tests` registration
# in Application.{cpp,h} and the opt-in check in main.cpp.

# Rebuild and re-run the verification commands above.
```