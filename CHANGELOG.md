# Changelog

## [0.9.1](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.9.0...developer-cli-v0.9.1) (2026-12-17)


### Bug Fixes

* **deps:** upgrade transitive brace-expansion to 1.1.22 ([#37](https://github.com/amplitude/developer-cli/issues/37)) ([f91920d](https://github.com/amplitude/developer-cli/commit/f91920d6e4db50d292f1fb3e41fe655b1578ed2b))
* **deps:** upgrade transitive Vite to 8.1.7 ([#35](https://github.com/amplitude/developer-cli/issues/35)) ([d1b178d](https://github.com/amplitude/developer-cli/commit/d1b178dac234ac3153a06eff55a200db4fc78368))

## [0.9.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.8.0...developer-cli-v0.9.0) (2026-12-15)


### Features

* Use `YYYY-MM-DD` with `--created-after` and `--created-before` in `amp guides list` and `amp surveys list`, and with `--started-after` and `--started-before` in `amp mcp-analytics episodes list`. Date-only bounds use the start or end of the day in UTC. ([860a60e](https://github.com/amplitude/developer-cli/commit/860a60e755406d439b3bf5b2f94295b8f8e6d7ca))
* Pass variant and step IDs as integers or strings in `amp guides create`, `amp guides update`, `amp surveys create`, and `amp surveys update`. ([860a60e](https://github.com/amplitude/developer-cli/commit/860a60e755406d439b3bf5b2f94295b8f8e6d7ca))
* Add example phrases or situations to evaluator tags with the `examples` field in `amp agent-analytics evaluators create` and `amp agent-analytics evaluators update`. ([860a60e](https://github.com/amplitude/developer-cli/commit/860a60e755406d439b3bf5b2f94295b8f8e6d7ca))
* Use `--id` in place of `--guide-id` or `--survey-id` with the respective `amp guides` and `amp surveys` `get`, `update`, and `archive` commands, or in place of `--theme-id` with `amp themes get` and `amp themes update`. ([860a60e](https://github.com/amplitude/developer-cli/commit/860a60e755406d439b3bf5b2f94295b8f8e6d7ca))

## [0.8.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.7.0...developer-cli-v0.8.0) (2026-11-20)


### Features

* **ai-context:** add amp ai-context get and set for organization and project AI context ([2907d13](https://github.com/amplitude/developer-cli/commit/2907d13bdef4d03eb6df06d40c906ddf0321be84))
* **guides,surveys:** add --include-translations to reads and accept translations on update ([2907d13](https://github.com/amplitude/developer-cli/commit/2907d13bdef4d03eb6df06d40c906ddf0321be84))
* **mcp-analytics:** add amp mcp-analytics calls list to list the tool calls in an MCP episode ([2907d13](https://github.com/amplitude/developer-cli/commit/2907d13bdef4d03eb6df06d40c906ddf0321be84))
* **tracking-plan:** add amp tracking-plan export and import for tracking-plan CSV files ([2907d13](https://github.com/amplitude/developer-cli/commit/2907d13bdef4d03eb6df06d40c906ddf0321be84))
* **tracking-plan:** filter tracking-plan export by event name with --event and --events-file ([2907d13](https://github.com/amplitude/developer-cli/commit/2907d13bdef4d03eb6df06d40c906ddf0321be84))


### Bug Fixes

* **cli:** refuse --dry-run on commands that cannot honor it instead of running the real request ([2907d13](https://github.com/amplitude/developer-cli/commit/2907d13bdef4d03eb6df06d40c906ddf0321be84))

## [0.7.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.6.0...developer-cli-v0.7.0) (2026-11-04)


### Features

* **auth:** support browser authorization during signup ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))
* **events:** add scheduled event action commands ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))
* **guides,surveys:** support block-builder step content ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))
* **projects:** add project API key lookup with raw output ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))
* **themes:** add theme list, get, create, and update commands ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))


### Bug Fixes

* **auth:** preserve login errors and improve signup recovery guidance ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))
* **errors:** preserve API error codes, retryability, and existing server-error exit codes ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))
* **output:** render control characters safely in terminal output ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))
* **pagination:** accept --next-cursor as an alias of --cursor ([9b0ee96](https://github.com/amplitude/developer-cli/commit/9b0ee9607a8243e8df307566ad038c4d9c27df8c))

## [0.6.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.5.0...developer-cli-v0.6.0) (2026-10-28)


### Features

* **agent-analytics:** add dataset, evaluator, and eval-run write commands (`datasets create|update|add-sessions|remove-sessions`, `evaluators create|update`, `eval-runs list|get|trigger`) ([00ea771](https://github.com/amplitude/developer-cli/commit/00ea771c55b3bf60f28b6b1e86729479e0fe0373))
* **guides:** add `amp guides list`, `get`, `create`, `update`, and `archive` ([00ea771](https://github.com/amplitude/developer-cli/commit/00ea771c55b3bf60f28b6b1e86729479e0fe0373))
* **surveys:** add `amp surveys list`, `get`, `create`, `update`, and `archive` ([00ea771](https://github.com/amplitude/developer-cli/commit/00ea771c55b3bf60f28b6b1e86729479e0fe0373))


### Bug Fixes

* **auth:** let the server decide whether `amp auth signup` needs Terms of Service acceptance, and report missing signup fields together ([00ea771](https://github.com/amplitude/developer-cli/commit/00ea771c55b3bf60f28b6b1e86729479e0fe0373))
* **guides,surveys:** parse `--trigger-config`, `--lifecycle`, and `--snooze-duration` on `update` as JSON objects instead of sending them as strings ([b03debe](https://github.com/amplitude/developer-cli/commit/b03debeb6e6d743e94268ca33a9adb12b0720284))

## [0.5.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.4.0...developer-cli-v0.5.0) (2026-10-16)


### Features

* **mcp-analytics:** add `amp mcp-analytics servers list`, `taxonomy get`, `topics get`, `episodes list`, and `episodes get` for the MCP taxonomy drill ([d2df2a6](https://github.com/amplitude/developer-cli/commit/d2df2a6f5f91f006514d9ec388ad8d055c51fb03))
* **metrics:** add `amp metrics list` and `amp metrics get` ([d2df2a6](https://github.com/amplitude/developer-cli/commit/d2df2a6f5f91f006514d9ec388ad8d055c51fb03))
* **auth:** add `amp auth signup` for non-interactive account signup ([d2df2a6](https://github.com/amplitude/developer-cli/commit/d2df2a6f5f91f006514d9ec388ad8d055c51fb03))

## [0.4.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.3.1...developer-cli-v0.4.0) (2026-10-02)


### Features

* **heatmaps:** add `amp heatmaps click-map` and `amp heatmaps scroll-map` for click and scroll-depth data on a page URL ([16307f2](https://github.com/amplitude/developer-cli/commit/16307f2bee010c38ce2c239d6b90b024829f46c2))
* **zoning:** add `amp zoning zone-metrics` for per-zone engagement metrics on a page URL ([16307f2](https://github.com/amplitude/developer-cli/commit/16307f2bee010c38ce2c239d6b90b024829f46c2))
* **skills:** `amp skills get --save` writes a skill document to a local directory ([16307f2](https://github.com/amplitude/developer-cli/commit/16307f2bee010c38ce2c239d6b90b024829f46c2))


### Bug Fixes

* **help:** `--help --json` now expands multi-level command prefixes, and `amp help auth --json` lists `logout` again ([16307f2](https://github.com/amplitude/developer-cli/commit/16307f2bee010c38ce2c239d6b90b024829f46c2))

## [0.3.1](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.3.0...developer-cli-v0.3.1) (2026-09-22)


### Bug Fixes

* update dependencies ([33358b3](https://github.com/amplitude/developer-cli/commit/33358b3c561da41088ede5e9c85840b962fc1dd6))
* update dependencies ([8cb37bb](https://github.com/amplitude/developer-cli/commit/8cb37bb8c901bd3042364e933fd45cb098b91840))

## [0.3.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.2.0...developer-cli-v0.3.0) (2026-09-15)


### Features

* update Developer CLI capabilities ([16172fe](https://github.com/amplitude/developer-cli/commit/16172fe4dcfd75efafc02f2728a7a30d13ef29f6))
* update Developer CLI capabilities ([dbc3251](https://github.com/amplitude/developer-cli/commit/dbc325160c30efd8c3b720f4e4e485589c4758b5))


### Bug Fixes

* align lockfile install settings ([a156bc0](https://github.com/amplitude/developer-cli/commit/a156bc05c4cb45b295bd3c7999fb2c2ec39f9d62))

## [0.2.0](https://github.com/amplitude/developer-cli/compare/developer-cli-v0.1.0...developer-cli-v0.2.0) (2026-08-04)


### Features

* import amp CLI distribution ([#1](https://github.com/amplitude/developer-cli/issues/1)) ([976f4f7](https://github.com/amplitude/developer-cli/commit/976f4f7f258865ac78f27a8bda3c36956d27fc97))
* sync developer-cli from upstream ([#4](https://github.com/amplitude/developer-cli/issues/4)) ([ce7ed11](https://github.com/amplitude/developer-cli/commit/ce7ed11346b5ebd452d29f1a64a88c575628425e))


### Bug Fixes

* align release-please with infra OIDC publish setup ([#5](https://github.com/amplitude/developer-cli/issues/5)) ([a0ef8af](https://github.com/amplitude/developer-cli/commit/a0ef8af39a498a336070a4fabaf5468dbd6d0238))
* read GitHub App secrets from npm-release environment ([#6](https://github.com/amplitude/developer-cli/issues/6)) ([f44cb41](https://github.com/amplitude/developer-cli/commit/f44cb41ebb1c37370135ac5f341d178df6fc9fff))
