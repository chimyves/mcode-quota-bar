## What changes

Adds the `chimyves/mcode-quota-bar` Desktop Extension Plugin: a compact status band above the message box and a side panel that show OpenCode Go and Zhipu GLM Coding Plan quota usage in MiniMax Code Desktop. Documentation is included in English (`README.md`) and Simplified Chinese (`README.zh-CN.md`).

## User value

MiniMax Code Desktop users can see how much of their subscription quotas they have used without leaving the conversation:

- The band shows used percentages for OpenCode Go (5-hour / weekly / monthly) and Zhipu Coding Plan (5-hour / weekly / monthly MCP). A window at 80% or more shows a `High` tag, and 100% or more shows `Exhausted`. Only plans added and enabled in MiniMax Code's `custom_provider` are shown; when none is added the band stays hidden.
- A **Details** button opens a side panel with progress bars, reset countdowns, a manual **Refresh** button, and setup/error hints. The **About** card lists only the console links for plans that are added and enabled.
- Transient failures are retried once in the bundled server (network errors, timeouts, HTTP 408/425/429/5xx, invalid JSON, or responses missing expected fields; 401/403 are not retried); successful results are cached for 20 seconds and simultaneous refreshes are coalesced. A single failed refresh stays hidden. After two consecutive provider failures, the last good data remains visible with a **Stale** tag and the error reason; **Query failed** appears only when no earlier data exists.
- Usage refreshes on session start, every 1 minute, after each turn (throttled to one request per 15 seconds), and on demand.
- The band, pane and messages follow MiniMax Code's language setting (Chinese / English), detected by the bundled server from `minimax-agent-config.json` / `MAVIS_ELECTRON_LOCALE` with a system-locale fallback.

Example prompt:

```text
Show OpenCode Go and Zhipu Coding Plan quota usage
```

Expected result: the band shows the current usage for both providers, and the side panel lists every quota window with its used percentage, progress bar and reset time.

## Plugin submission checklist

- [x] Plugin lives at `plugins/chimyves/mcode-quota-bar`.
- [x] The manifest name matches the Plugin directory.
- [x] `README.md` includes a real example prompt and expected result.
- [x] `LICENSE` declares an open-source license and matches the portable manifest where applicable. (Apache-2.0; this Desktop Extension manifest has no `license` field.)
- [x] Required executables, accounts, paid services, and supported platforms are disclosed.
- [x] Network destinations and data handled by the plugin are disclosed.
- [x] No credentials, private endpoints, hidden telemetry, installers, symlinks, or native binaries are included.
- [x] Every scaffold placeholder has been replaced.
- [ ] `npm run check` passes. (`npm run validate` passes; `npm run test` has an environment-only failure on Windows - see Evidence.)

### Desktop Extensions

- [x] `.minimax-plugin/plugin.json` lists contained `*.json` paths in `hooks` and the package omits root `plugin.json`.
- [x] Exactly one declared hook file has a `modules` array with a single relative module path. The scaffold defaults to `hooks/hooks.json`.
- [x] The package was verified in MiniMax Code Desktop with the `extension` action `test`.
- [x] Extension capabilities and outbound requests are disclosed, including destinations and data sent.

## Evidence

- `npm run validate`: `OK plugin chimyves/mcode-quota-bar`; summary `Validated 34 hosted Plugins and all examples.`
- Desktop `extension test` on `plugins/chimyves/mcode-quota-bar`: 11/11 tests pass (band rows, details button opens the pane, warning tags, pane progress windows and manual refresh, setup hints, retry tolerance that hides the first failure, stale-data preservation with the Stale tag and recovery after success, initial-failure threshold, timer refresh, dynamic provider visibility, conditional console links, and language auto-follow from the server-reported `lang`).
- `npm run test`: on this Windows host the unrelated symlink fixtures in `test/extension-validation.test.mjs` fail with `EPERM` (symlink creation not permitted), so `npm run check` is not clean locally; `npm run validate` is clean and CI repeats the checks on Ubuntu.
- No outbound requests via `ctx.http.fetch`. The bundled local stdio MCP server (`node ./usage-server.mjs`) reads locally stored provider credentials and sends requests only to `https://opencode.ai/zen/go/v1/usage`, `https://open.bigmodel.cn/api/monitor/usage/quota/limit`, or `https://api.z.ai/api/monitor/usage/quota/limit`.
