# WEEX public strategy performance · New money club

Read-only static site for the single WEEX account managed by the WEEX trader bot.

- **Public display name:** New money club
- **Ordinal:** ① / #1
- **Exchange:** WEEX
- **Start / principal:** reset on 2026-11-29 (Asia/Shanghai). Principal is the live equity on that day (100062.88 U). Trades closed before 2026-11-29 are not counted.
- **Refresh:** daily (Asia/Shanghai) — overwrite `data.json` only, keeping the reset start date
- **Desensitization:** display name **New money club** is allowed on this page; still **no UID / API keys / env names / MCP ids**
- **Do not publish:** old principal 100011.72, pre-reset closed strategies, or the old strategy-net loss figure
- **Target GitHub repo:** `cryptowolf0824/New-money-Club-CryptoTrade` → GitHub Pages from `main` root
- **Live URL:** https://cryptowolf0824.github.io/New-money-Club-CryptoTrade/

Sibling Bitget page stays at `wolf-tranding` / `/workspace/public-strategy-site/` — do not merge the two, and do not change the Bitget page from this folder.

## Files

| File | Role |
| --- | --- |
| `index.html` | UI (KPI + 合约/现货持仓卡片 + New money club 账户表 + 历史策略) |
| `data.json` | Scrubbed KPI / account / positions / strategies |
| `refresh-public-data.sh` | Validate (or copy-from-SRC) `data.json` |
| `baseline.json` | Principal/onboard baseline (ops only; not required on Pages) |
| `README.md` | This file |

## What’s on the page

| Block | Content |
| --- | --- |
| Subtitle | States that principal restarts on 2026-11-29 and earlier fills are excluded |
| KPI | Equity, principal, net PnL, return %, strategy count, strategy net U |
| 合约持仓 / 现货持仓 | Same-size cards under KPI; futures empty →「暂无持仓」; spot empty → blank; **strategy holdings only**, opened on/after 2026-11-29 |
| Account | ① + display name **New money club**, start date, equity, principal, PnL, return %, W/L |
| History | Closed strategies from 2026-11-29 onward: open/close time (Asia/Shanghai), symbol, side, prices, PnL |
| Notes | Public methodology + disclaimer |

Null `principal` / `net_pnl` / `return_pct` / `onboard` render as **待定** / **—** (no invented numbers in the UI).

## Local preview

```bash
cd /workspace/public-strategy-site-weex
python3 -m http.server 8766
# open http://127.0.0.1:8766/
```

`file://` will not load `data.json` (browser CORS); use any static HTTP server.

## Refresh data

```bash
SRC_JSON=/path/to/weex-public-snapshot.json \
  /workspace/public-strategy-site-weex/refresh-public-data.sh
```

Use a snapshot that already follows the 2026-11-29 reset. The script **does not** call WEEX APIs and **does not** invent equity/principal. It rejects a file that still carries the old principal `100011.72` or pre-reset strategy-net figures.

Do not use `/workspace/weex-public-snapshot-2026-11-29.json` (historical 25 strategies) or the 2026-11-14 published snapshot to update the live page.

## Deploy — GitHub Pages

Push **only** site root contents: `index.html`, `data.json`, `README.md` (optional: `refresh-public-data.sh`). Do not commit `*.prev-*` backups, `baseline.json` is ops-only unless already on the repo.

Settings → Pages → Deploy from branch **main** / **root**.

URL: `https://cryptowolf0824.github.io/New-money-Club-CryptoTrade/`

### Nightly pattern

1. Receive a reset-compliant scrubbed snapshot (start date 2026-11-29, principal = that day's live equity, only closed strategies and positions from that day on).
2. Scrub public notes so they do not mention the old principal or pre-reset closes, then run `refresh-public-data.sh`.
3. Commit/push `index.html` (if copy changed) and `data.json` to `New-money-Club-CryptoTrade` main (Pages redeploy).
4. Visitors fetch with `cache: 'no-store'`.

Never commit `.env`, API keys, MCP tokens, UIDs, or internal account maps.

## Out of scope

- Bitget site (`wolf-tranding`) — do not change it here
- Live order placement
- Inventing principal or equity figures in this folder
