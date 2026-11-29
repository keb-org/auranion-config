# Auranion Config — current architecture

Updated: 2026-11-29. Package/binary: `auranion`, version 0.3.33.

## Catalogs

- Claude Code and Claude Desktop: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5, strongest to lightest.
- Codex CLI and Codex Desktop: GPT 6.2 Astra, GPT 6.2 Sol, GPT 6.1 Terra, GPT 6 Luna, strongest to lightest.
- Model IDs pass unchanged to the gateway. Claude Code/Desktop receive the origin-only base `https://agent.auranion.com`; Codex/OpenCode/Hermes retain `https://agent.auranion.com/v1`. Gateway owns upstream routing, pools, fallback, and effort translation. See [COMBOS.md](COMBOS.md).
- OpenCode and Hermes send four bare server-routed tier IDs, strongest to lightest: `gigachad`, `chad`, `sigma`, `alpha`. OpenCode's local provider/model selector remains `auranion/<tier>`; Hermes keeps provider `auranion` separately. Slash-prefixed wire IDs bypass gateway combo resolution. Reapply migrates retired namespaced tier defaults/selectors without changing unrelated providers. Upstream backends remain configured gateway-side. Hermes sets `discover_models: false` so its Auranion picker uses only these four tiers, not the gateway's full catalog. All four tiers advertise a fixed 256,000-token context in OpenCode (`limit.context`) and Hermes (`context_length`), per user request. Output limit is fixed at 64,000 tokens in OpenCode (`limit.output`), per user request; Hermes intentionally sets no output cap (server defaults apply). These client-side settings do not increase backend capacity.

## Claude

Claude Desktop retains direct third-party gateway config in `Claude-3p/configLibrary/<appliedId>.json`. Static `x-api-key` auth, discovery disabled, four ordered `inferenceModels`, `supports1m: false`. Owned profile metadata survives reapply. No localhost proxy or app modification.

Claude Code writes user settings: ordered `modelPicker` (requires 2.1.242+; Fable 5.2 requires 2.1.321+), four-model allowlist, initial Fable selection, and native role env IDs. Permissions and unrelated settings remain. Higher-priority managed settings can override user config.

## Codex native desktop and CLI

Both use shared `CODEX_HOME` and native `model_provider`, `model`, `model_catalog_json` in `config.toml`. Selecting either integration selects Auranion for the shared home. Provider uses Responses HTTP and command authentication via installed `auranion provider-token`; no API key is written to Codex config. `auth.json`/ChatGPT OAuth are not replaced. Legacy auth is restored only when ownership and previous key match.

Four catalog entries have native effort metadata, medium default, and increasing priorities. The 6.2 catalog requires Codex CLI/Desktop around 0.171.0+; native Ultra sends max upstream, and Luna does not expose Ultra. Older backends may need upgrading.

`desktop-model-providers.json` belonged to a patched-app integration, not stock desktop. It is no longer generated. Recorded managed fields are restored/removed, preserving user additions. Deprecated `preferred_auth_method` and active root `profile` selector are removed while enabled; profile definitions remain. Restart desktop and use a new thread after switching providers.

This integration targets OpenAI Codex Desktop, not the separate consumer ChatGPT application. No Windows Store app modification is authorized or performed.

## Refresh and safety

`config --apply` patches managed values for every enabled integration, even if files changed or toggles did not. Other integrations still run after an adapter failure; command returns aggregated errors. Codex desktop/CLI reconcile once because they share files. Disabled integrations are not enabled implicitly, although their shared Codex home is inherently shared.

Original baselines remain immutable. Codex applies transactionally, preserves unrelated config/JSON fields, and records canonical JSON ownership separately from full expected transaction output. Edited JSON arrays are conservatively retained during deselection. Malformed config or filesystem failures are reported rather than overwritten silently.

`update` retains installed executable path, replaces binary, then launches that binary with `config --apply`. Same-version and failed update attempts also reapply current config. Failures return nonzero. First upgrade from an older updater can still execute old reapply code; run `auranion config --apply` explicitly once afterward.

## Daily auto-update

Successful interactive setup registers a user-level daily task; `config --apply` does not. Windows uses PowerShell ScheduledTasks (00:00/midnight plus logon, limited interactive user), macOS a LaunchAgent (00:00/midnight plus RunAtLoad), Linux a persistent systemd user timer (00:00/midnight plus up to 15 minutes jitter) or crontab fallback (no missed-run catch-up). No daemon/root installation. Release matrix and installers cover ARM64/AMD64 on all three systems; native tests run before each release build.

`schedule disable` persists `auto-update-disabled` in the Auranion data directory before scheduler cleanup; later setup respects opt-out. Explicit `schedule enable` clears it after registration. Tasks capture only config-path variables, including resolved Unix home/XDG roots, never credentials. Rerun registration after moving the binary or changing path overrides. Manual commands still use their current environment.

Updater uses nonblocking update/config locks, strict semver, HTTPS-only requests, bounded metadata/download reads, exact asset size and GitHub SHA-256 verification, staged `--version` execution, and `self-replace`. Staging and backup live beside the user-writable installed binary. On returned replacement failure with a missing installed path, restore backup; preserve backup if recovery fails. This is not signature verification, a crash-proof transaction, or rollback after a successful replacement/config failure. Background runs suppress progress and child output; errors return nonzero. A failed reapply is retried on the next run, even when the binary is current.

## Verification scope

- Rust unit/regression tests cover catalog order, reapply, stale entry removal, auth preservation, rollback/recovery, and updater error propagation.
- `tests/codex-native.mjs` checks generated desktop-only config against a compatible backend: strict config parsing, provider selection, ordered `model/list`, command auth, and every advertised model/effort request in one thread to a local fixture.
- Previous native inspection: OpenAI.Codex 26.915.3509.0; backend 0.155.0-alpha.9. New 6.2 catalog compatibility is unverified on that installation.
- Native fixture uses isolated temp config and fake credentials, not user config or live gateway.
- Claude/Codex app UI interactions and live inference remain unverified; their installed configs were not changed during tier repair.
- On 2026-09-21, all four bare OpenCode/Hermes tier IDs returned HTTP 200 with completion choices from the live gateway. Installed Hermes resolved all four through its native provider resolver in an isolated config home. Its native picker inventory also returned exactly these four in order for CLI, picker, refresh, and cached paths with discovery disabled; network/cache hooks were mocked and no credentials were used for that check. Local OpenCode/Hermes configs were backed up and repaired; native UI interactions remain unverified. Existing sessions may require tier reselection after restart.

## Documentation sources

- https://code.claude.com/docs/en/settings-reference#modelpicker
- https://code.claude.com/docs/en/model-config
- https://github.com/openai/codex/blob/main/codex-rs/protocol/src/openai_models.rs
- https://github.com/openai/codex/blob/main/codex-rs/model-provider-info/src/lib.rs

Installed native app/backend inspection takes precedence over historical patched-app assumptions.
