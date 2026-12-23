# Status

## 2026-12-23, later: 0.8.2 allows Zotero 11

Aleksi approved raising the limit: `strict_max_version` is now `11.*`, released as 0.8.2. The plugin's code is the same as in the build tested in Zotero 11.0 below. This settles next step 1; the other next steps are still open.

## 2026-12-23: health check (Claude, unattended)

**Verdict: needs attention.** The code is fine, but Zotero 11.0 (released 2026-12-21) refuses this version because the manifest allows only up to `10.0.*`. No code changed. Version checked: 0.8.1 (commit bc993d3).

| Check                                     | Before                                      | After           |
| ----------------------------------------- | ------------------------------------------- | --------------- |
| `npm ci`                                  | OK                                          | not repeated    |
| `npm run lint:check`                      | pass                                        | pass            |
| `npm test`                                | 145 of 145 pass                             | 145 of 145 pass |
| `npm run build` (includes the type check) | pass                                        | pass            |
| `npm audit`                               | 18 (2 critical, 3 high, 12 moderate, 1 low) | not repeated    |

### Zotero compatibility

The built `.xpi` was installed with Zotero's own installer in separate copies of Zotero, with empty test profiles.

| Zotero                                            | Result                                                                                                                                     |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 10.0.10 (installed on this Mac)                   | Installs and starts. The menus, the settings pane and the "All fetched articles" window open. No fetch was run. No errors from the plugin. |
| 11.0, build as it is                              | **Refused as incompatible** (installer error -11)                                                                                          |
| 11.0, test copy with the maximum raised to `11.*` | Same result as on 10.0.10, no errors                                                                                                       |

### Next steps

1. **Before updating to Zotero 11,** set `strict_max_version` to `11.*` in `addon/manifest.json` and publish it. Zotero's developer page says that when no code changes are needed, changing only the published `update.json` is enough, without a new version. Not done here because it involves publishing.
2. **Later:** `addon/bootstrap.js` loads the plugin with `Services.scriptloader.loadSubScript()`. Zotero 11 allows this only through a temporary setting that will be removed. The replacement is `loadSubScriptWithOptions(url, { target, allowUnsafeURL: true })`.
3. **At the next release:** update `fast-xml-parser` to 5.12.1 (see the audit below).

### Warning: do not run `npm start` or `npm run test:zotero` with Zotero open

On macOS, `zotero-plugin-scaffold` 0.8.8 stops Zotero with `kill -9` on every process whose command line contains "zotero", which includes the real one. Neither was run here. `ZOTERO_PLUGIN_KILL_COMMAND` in `.env` replaces that command.

### Reported only, nothing upgraded

- **Audit:** the two critical (`vite`, `cross-spawn`) and three high (`adm-zip`, `es-toolkit`, `serialize-javascript`) findings are all in development tools. One moderate finding does ship: `fast-xml-parser` 5.11.2 can be slowed down by malformed XML. 5.12.1 fixes it and is within the allowed range.
- **Outdated, within the allowed range:** @types/node, mocha, prettier, vitest, fast-xml-parser.
- **Outdated, major versions:** eslint 10, typescript 7, mocha 12, zotero-plugin-toolkit 7 (now 5.2.0), zotero-plugin-scaffold 1.0 (beta).

**Not checked:** changing real items in a real library; Zotero 9; the published release on GitHub.
