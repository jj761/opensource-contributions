# Open Source Contributions

Merged pull requests I have made to open source projects.

| Project | Language | Pull request | Issue | Merged |
|---|---|---|---|---|
| [kubetail-org/kubetail](https://github.com/kubetail-org/kubetail) | Go | [#2293](https://github.com/kubetail-org/kubetail/pull/2293) Rename the leftover zones names in the desktop sidecar | [#2216](https://github.com/kubetail-org/kubetail/issues/2216) | 2026-12-11 |
| [zzet/gortex](https://github.com/zzet/gortex) | Go | [#2089](https://github.com/zzet/gortex/pull/2089) fix(mcp): refuse a top-level `op` on every facade | [#2076](https://github.com/zzet/gortex/issues/2076) | 2026-12-10 |

## Details

### kubetail-org/kubetail #2293

Finished the rename of the old "zones" naming in the desktop sidecar so the code
matches the current terminology. 17 files changed, no behavior change.

### zzet/gortex #2089

The MCP facade tools silently accepted a top-level `op` argument and ignored it.
They now reject it with a clear error, and tests cover every facade.

---

Full list of my merged PRs:
[github.com/pulls?q=is:pr+author:jj761+is:merged](https://github.com/pulls?q=is%3Apr+author%3Ajj761+is%3Amerged)
