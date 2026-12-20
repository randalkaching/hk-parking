# Nic Nic & Jaa Jaa 搵位神器 (HK Family Parking v4 — GitHub Pages PWA)

## What's New in v4
- **Nic Nic & Jaa Jaa Driving Icon & Family Theme**: Custom twilight-indigo & warm amber-gold theme with real PNG PWA icons.
- **Working Inline Filter Bar Underneath Search**: Replaced non-filtering hub buttons with live Region (`全港/港島/九龍/新界`) + 18-District dropdown + `只睇有位 / 商場 / EV / 私營商場 (13)` + 1-tap Reset.
- **Expanded Private Mall Integration (13 Malls + Free GitHub Actions Live Poller)**:
  - Live-polled **Swire Taikoo Place & Cityplaza** carparks via `private_malls_live.json` (served same-origin from GitHub Pages with zero CORS issues).
  - Optional 15-minute automated refresh via `.github/workflows/poll-private-malls.yml` + `scripts/poll_private_malls.py` (enable under GitHub Repo → **Actions**).
