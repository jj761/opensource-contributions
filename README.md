# Open Source Contributions

Pull requests I have made to open source projects.

## Stats

- **Merged:** 6 pull requests across 3 projects
- **Open:** 1 pull request across 1 project

## Merged

| Project | Language | Pull request | Issue | Merged |
|---|---|---|---|---|
| [zzet/gortex](https://github.com/zzet/gortex) | Go | [#2531](https://github.com/zzet/gortex/pull/2531) fix(mcp): close three ways an undeclared argument still took effect | [#2289](https://github.com/zzet/gortex/issues/2289) | 2026-12-18 |
| [open-telemetry/opentelemetry-python-contrib](https://github.com/open-telemetry/opentelemetry-python-contrib) | Python | [#5484](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/5484) Include HTTP method in pyramid route span names | [#5464](https://github.com/open-telemetry/opentelemetry-python-contrib/issues/5464) | 2026-12-17 |
| [zzet/gortex](https://github.com/zzet/gortex) | Go | [#2481](https://github.com/zzet/gortex/pull/2481) fix(mcp): declare the scope keys and compact on the tools that honour them | [#2289](https://github.com/zzet/gortex/issues/2289) | 2026-12-17 |
| [zzet/gortex](https://github.com/zzet/gortex) | Go | [#2475](https://github.com/zzet/gortex/pull/2475) docs(savings): document the ledger flush window and `GORTEX_SAVINGS_FLUSH_INTERVAL` | [#2474](https://github.com/zzet/gortex/issues/2474) | 2026-12-17 |
| [kubetail-org/kubetail](https://github.com/kubetail-org/kubetail) | Go | [#2293](https://github.com/kubetail-org/kubetail/pull/2293) Rename the leftover zones names in the desktop sidecar | [#2216](https://github.com/kubetail-org/kubetail/issues/2216) | 2026-12-11 |
| [zzet/gortex](https://github.com/zzet/gortex) | Go | [#2089](https://github.com/zzet/gortex/pull/2089) fix(mcp): refuse a top-level `op` on every facade | [#2076](https://github.com/zzet/gortex/issues/2076) | 2026-12-10 |

## Open

| Project | Language | Pull request | Issue | Status |
|---|---|---|---|---|
| [open-telemetry/opentelemetry-python-contrib](https://github.com/open-telemetry/opentelemetry-python-contrib) | Python | [#5482](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/5482) Document request and response payload logging with `response_hook` | [#2556](https://github.com/open-telemetry/opentelemetry-python-contrib/issues/2556) | Waiting for review |

## Details

### kubetail-org/kubetail #2293

Finished the rename of the old "zones" naming in the desktop sidecar so the code matches the current terminology. 17 files changed, no behavior change.

### zzet/gortex #2089

The MCP facade tools silently accepted a top-level `op` argument and ignored it. They now reject it with a clear error, and tests cover every facade.

### open-telemetry/opentelemetry-python-contrib #5484

Updates pyramid's span names to `{method} {http.route}`, with unknown methods mapped to `HTTP`, and adds a test for non-standard methods. Merged on 2026-12-17.

### open-telemetry/opentelemetry-python-contrib #5482

Documents in the httpx instrumentation how to read `request.stream` in `response_hook`, warns that `response.stream` is single-use, and gives a tested logging transport example.

### zzet/gortex #2475

Documents that the token savings ledger is written on a flush window, so a fresh call may not show up straight away, and how `GORTEX_SAVINGS_FLUSH_INTERVAL` shortens it. Came out of investigating a report that savings were not recorded.

### zzet/gortex #2481 and #2531

Two agreed PRs so that a closed MCP tool only honours argument keys its schema declares. #2481 declares the scope keys and `compact` on the tools that already honour them. #2531 closes three paths that let an undeclared key take effect anyway (typo matching that turned `ref` into `repo`, `file` in the dispatch middleware, and a loosely checked `allow_secrets`), each pinned by a test.

---

Full list of my merged PRs:
[github.com/pulls?q=is:pr+author:jj761+is:merged](https://github.com/pulls?q=is%3Apr+author%3Ajj761+is%3Amerged)
