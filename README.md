# Nic Nic & Jaa Jaa 搵位神器 (HK Family Parking v4.6 — GitHub Pages PWA)

## What's New in v4.6
- **Nic Nic & Jaa Jaa Driving Icon & Family Theme**: Custom twilight-indigo & warm amber-gold theme with real PNG PWA icons.
- **Working Inline Filter Bar Underneath Search**: Live Region (`全港/港島/九龍/新界`) + 18-District dropdown + `只睇有位 / 商場 / EV 充電` + 1-tap Reset (zero link-only clutter).
- **Verified Non-TD Live Feeds (Optional GitHub Actions)**:
  - Live-polled **Swire Taikoo Place & Cityplaza (9 carparks)** + **Festival Walk 又一城** via `private_malls_live.json` (served same-origin from GitHub Pages with zero CORS issues; auto-evicted if >2h stale).
  - Optional 30-minute automated refresh via `.github/workflows/poll-private-malls.yml` + `scripts/poll_private_malls.py` (enable under GitHub Repo → **Actions**).
  - West Kowloon Cultural District (5 carparks) and HKSTP Science Park (P1–P3) are already live directly from `data.gov.hk`.
- **GitHub Web UI Deploy Note**: Drag the root files (including `banner.jpg` and the 4 `.png` icons) into your repo root. To enable optional Swire + Festival Walk polling, add `.github/workflows/poll-private-malls.yml` via **Add file → Create new file**, ensure **Settings → Actions → General → Read and write permissions** is enabled, and click **Run workflow** once.
