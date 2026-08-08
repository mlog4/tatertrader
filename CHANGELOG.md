# TaterTrader — mlog4 X4 9.x compat fork — Changelog

Community-maintained X4 9.x compatibility fork of **TaterTrade** (Automated Trader Script) originally by **Ludsoe** (v1-4) and **DeadAirRT** (v5-7), under the GPL-3.0 licence DeadAirRT granted at retirement (2025-09-23).

## v8.0.2 (Classic v8.0.2-mlog002) — 2026-07-25

**Added the four DLC factions that were missing from the trader ban list:** Boron (Kingdom End), Yaki (Split Vendetta), Riptide Rakers (Tides of Avarice), Vigor Syndicate (Tides of Avarice). Previously only base + older-DLC factions could be individually banned from a trader's trade lists; the trader always traded with these four regardless. Each new toggle is guarded by a DLC-existence check, so running without the relevant DLC is safe. Faction labels use the vanilla name strings, so they localize automatically. Existing traders are unaffected (new toggles default to off).

## v8.0.1 (Classic v8.0.1-mlog001) — 2026-07-18

**Initial mlog4 fork release** for X4 9.x. Baseline is DeadAirRT's final v7.05 (2024-10-30). Five fixes carried over from RE audit + empirical testing on X4 9.0.

**Tested on**: X4 Foundations 9.0 release. Zero MD errors on load. Multi-hour soak (~3.8h game time) with player-owned TaterTrade + DeadTater traders — zero namespace errors, zero aiscript failures. XPath diff in `order.assist.xml` verified against vanilla 9.0 (selectors still match at lines 172-173, unchanged since 7.05).

### Fixed

**Profit tracking for TaterTrade order (T1.1 — CRITICAL)** — `md/setup_tater_mod_changes.xml` lines 90, 103.

`aiscripts/tatertrade.xml` declares `<order id="TaterTrade">` (no `r`), but the profit tracker was filtering `defaultorder.id == 'TaterTrader'` (with `r`) — a silent id mismatch that meant **TaterTrade users had zero lifetime profit recorded**. DeadTater users worked correctly.

Fix: added `'TaterTrade'` (no `r`) to both filter arrays alongside the existing `'TaterTrader'`. Additive fix — no save break. Both order id forms now tracked.

**Memory leak in TimedCheck cleanup (T1.2 — LOW)** — `md/setup_tater_mod_changes.xml` line 67.

`TimedCheck` cue iterates `global.$DATaterStartTimes.keys.list` but removed from `global.$DALifetimeGrofit.{$Key}` (wrong table). Result: stale `$DATaterStartTimes` entries accumulated forever for ex-player ships (sold, gifted). Slow unbounded leak.

Fix: corrected the `remove_value` target to `global.$DATaterStartTimes.{$Key}` (the table being iterated).

**Format string parameter mismatch in write_to_logbook (T1.4)** — `aiscripts/tatertrade.xml` line 1748.

Template `{3282837,211}` = "Request assistance. Failed to find a trade %s times. Valid sectors for buying: %s. Valid sectors for selling: %s. Number of wares searched: %s." — expects 4 `%s` params. Original code passed only `[$SearchFailed]` (1 param). Result: `Not enough parameters provided for format string` error at every 6th+ consecutive search failure, and the "Request assistance" logbook message never appeared.

Fix: expanded param list to `[$SearchFailed, @$buyspaces.count, @$sellspaces.count, @$usedwarebasket.count]` — matches deadtater.xml:2097 which was correct.

**Missing/wrong order icon texture (T1.5)** — `libraries/icons.xml`.

Original mod referenced `assets\fx\gui\textures\order\order_traderoutine.tga` — an old X4 (pre-4.x) path. Modern vanilla path is `assets\textures\ui\order\order_traderoutine.tga`. Result: "Texture load error" every session, "Could not find order icon order_tatertrade" spam on map.

Fix: updated paths in icons.xml to match current vanilla convention. Both TaterTrade and DeadTater orders now show the standard vanilla trade-routine icon on ships.

### Verified 9.x compatibility

- **`order.assist.xml` diff** — nested XPath selectors on `<do_if>@value` still match vanilla 9.0 at lines 172-173. No changes needed.
- **XML validity** — all 5 XML files parse cleanly.
- **Localizations** — 12 language t-files inherited from upstream (Ludsoe/DA translations), 64-90% coverage per language.
- **Zero aiscript errors** in 3.8h multi-mod soak (with DA-Scripts + DA-Eco + mlog_frs).

### Known limitation — please test and report

**`Max gate distance to buy/sell > 5` causes intermittent search failures on X4 9.x.**

Empirical finding from testing (2026-07-18): When TaterTrade's `maxbuy` or `maxsell` parameter is set above 5 (gate jumps), the underlying `find_cluster_in_range` engine call frequently returns 0 clusters even when clusters exist within range. Ship then reports "Failed to find a trade" and waits. At `maxbuy = 5` and below, `find_cluster_in_range` works reliably and consistently.

Default `maxbuy`/`maxsell` scales with captain's `management` and `piloting` skill (`[skill.management, skill.piloting].max`). A captain with skill > 5 (1.5+ stars) will auto-get `maxbuy > 5` and may experience this issue.

**Workaround**: manually set `Max gate distance to buy` and `Max gate distance to sell` to `5` in the TaterTrade order params UI.

**Question for the community**: is this a bug, or is `maxbuy > 5` **intended** for something other than pure trading (e.g. supply lines between own stations, or something specific to fleet coordination)? I (mlog4) haven't played DA and don't know the intended design. If you're familiar with TaterTrader mechanics from earlier X4 versions, please report on the mod's Nexus page whether:
- (a) `maxbuy > 5` used to work and this is a 9.x regression → clamp default and document
- (b) `maxbuy > 5` is for a specific supply/fleet use case (not trading) → keep default, document proper use
- (c) other

DeadTater order (which uses `find_sector_in_range` instead of `find_cluster_in_range`) does NOT have this limitation and works at any `maxbuy` value.

### Not changed

- **Gameplay logic** — no changes to trader algorithms (TaterTrade or DeadTater). Same behavior as upstream v7.05.
- **Queue mechanic** — `md/tater_central_queue.xml` unchanged. Per-faction round-robin with 2s / 5s tick unchanged.
- **UI strings** — inherited existing translations from upstream. New Latin/CJK translations for new UI strings deferred (would require full localization pass).

### Storefront localization added

Content.xml now declares 13 languages (RU, FR, ES, IT, CZ, EN-UK, PL, DE, PT-BR, JA, KO, ZH-CN, ZH-TW) with localized mod description shown in X4 Extensions menu.

### Not changed

- **Gameplay logic** — no changes to trader algorithms (TaterTrade or DeadTater). Same behavior as upstream v7.05.
- **Queue mechanic** — `md/tater_central_queue.xml` unchanged. Per-faction round-robin with 2s / 5s tick unchanged.
- **UI strings** — inherited existing translations from upstream. New Latin/CJK translations for new UI strings deferred (would require full localization pass).

### Known limitations (deferred)

- **T2.1** — `deadtater.xml` has no `<patch sinceversion>` blocks. If future versions add params, existing saves may see `null` params. Defensive; not urgent.
- **T2.2** — `$ExpectedDelay` formula in `deadtater.xml` uses `×3s` but queue ticks are 2s/5s. Suboptimal but not broken.
- **T3.1** — 4 prefer-mode labels in DeadTater share ~1300 lines of near-identical logic. Refactor deferred (major rework, needs empirical testing).
- **T3.2** — Whether to deprecate legacy TaterTrade order in favor of DeadTater — community decision.

### Credits

- **Ludsoe** — original TaterTrade order (v1-4)
- **DeadAirRT** — DeadTater variant + queue infrastructure + profit tracking (v5-7); GPL-3.0 retirement licence
- **mlog4** — X4 9.x compat fork + fixes

### License

GPL-3.0 (inherited from upstream).
