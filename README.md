# TaterTrade (Classic v8.0 — X4 9.x compat fork)

Automated trader script for X4 Foundations. Community-maintained X4 9.x compatibility fork of **TaterTrade** by **Ludsoe** (v1-4) and **DeadAirRT** (v5-7), under GPL-3.0.

## What it does

Two automated trade orders for player-owned ships:

- **TaterTrade** (Ludsoe original) — 54 parameters, granular control panel. Faction bans, ware basket presets, station-mode flag.
- **DeadTater** (DA's variant) — 21 parameters, opinionated defaults. Queue-aware, fleet-aware (works with `assignedcontrolled` fleet ships).

Plus shared infrastructure:
- Per-faction rate-limited queue (prevents trader spam on one faction)
- Lifetime profit tracking per ship (visible via debug: `global.$DALifetimeGrofit.{$Ship}`)
- Fleet-mirror diff on `order.assist.xml` — subordinate ships inherit commander's trade order

## What this fork fixes

- **Profit tracking for TaterTrade order** — was silently broken due to `TaterTrade` vs `TaterTrader` order id mismatch in the profit filter. TaterTrade users had zero recorded profit. Fixed additively (both id forms now accepted, no save break).
- **Memory leak in TimedCheck cleanup** — typo caused stale `$DATaterStartTimes` entries to accumulate for ex-player ships. Fixed by correcting the removal target.
- **X4 9.x compatibility verified** — `order.assist.xml` XPath selectors match vanilla 9.0 unchanged. XML files parse cleanly.

## Compatibility

- **X4 Foundations 9.0** or later
- **Save-game compatible** — `save="0"` means add/remove mid-game
- **No DLC dependencies**
- **No mod dependencies** — runs standalone alongside vanilla, VRO, X4-Reemergence, DeadAir Eco, or any other economy mod

## Installation

1. Extract `TaterTrader/` folder to your `X4 Foundations/extensions/` directory
2. Launch X4; mod appears in Extensions menu as "TaterTrade (Classic v8.0 — X4 9.x compat fork)"
3. Assign a trader ship the **TaterTrade** or **DeadTater** order via right-click menu

## Configuration

Each order has its own parameter panel in the right-click "Set default behaviour" menu:
- **TaterTrade** — full control: home sector, distance penalty, faction bans, ware basket, station-mode
- **DeadTater** — opinionated: prefer-own-faction / prefer-own-sell / prefer-own-buy / freetrade modes

## Credits

- **Ludsoe** — original TaterTrade order (v1-v4)
- **DeadAirRT** — DeadTater variant, queue infrastructure, profit tracking (v5-v7)
- **mlog4** — X4 9.x compat fork + fixes

## License

GPL-3.0 (inherited from upstream).

## Source

GitHub: [github.com/mlog4/tatertrader](https://github.com/mlog4/tatertrader)
