# Nic Nic & Jaa Jaa 搵位神器 (HK Family Parking v4.8 — GitHub Pages PWA)

## What's New in v4.8
- **30–60 Friendly Legibility & Zero iOS Auto-Zoom**: 12px minimum text floor, 16px search/dropdowns, WCAG AA daylight greens, clearer Cantonese labels (`限高`, `後備車場`, `暫存資料`, `篩選`), and calmer warm-ivory Light Mode header.
- **Colloquial HK Area Search**: Searching `銅鑼灣`, `尖沙咀`, `旺角`, `中環`, `太古`, or `將軍澳` now matches nearby carparks even when `data.gov.hk` uses 18-district addresses, plus a 1-tap Google Maps fallback for unlisted private malls.
- **Map, Saved & WhatsApp Upgrade**: Added street address, Favourite, Share, and `後備車場` to Map preview cards, separated `★ 睇評價 ↗` from card expand triggers, made stale badges slate gray to match map pins, remembered last-picked district, and added freshness time to WhatsApp share messages.
- **Most-Spaces Default Sort**: Opens sorted by `最多空位` (Most Open) out of the box, with 1-tap switch to `最近距離` or GPS sorting.
- **Lightweight Google Rating Link**: 1-tap `★ Google 評價` link on each carpark opens its live Google Maps rating and reviews with zero API keys or tracking.
- **Security Hardening**: Leaflet CDN SRI integrity hashes, SHA-pinned GitHub Actions workflow, and zero vehicle-model identifiers in public copy.
- **Nic Nic & Jaa Jaa Driving Icon & Family Theme**: Custom twilight-indigo & warm amber-gold theme with real PNG PWA icons.
- **Working Inline Filter Bar Underneath Search**: Live Region (`全港/港島/九龍/新界`) + 18-District dropdown + `只睇有位 / 商場 / EV 充電` + 1-tap Reset (zero link-only clutter).
- **Verified Non-TD Live Feeds (Optional GitHub Actions)**:
  - Live-polled **Swire Taikoo Place & Cityplaza (9 carparks)** + **Festival Walk 又一城** via `private_malls_live.json` (served same-origin from GitHub Pages with zero CORS issues; auto-evicted if >2h stale).
  - Optional 30-minute automated refresh via `.github/workflows/poll-private-malls.yml` + `scripts/poll_private_malls.py` (enable under GitHub Repo → **Actions**).
  - West Kowloon Cultural District (5 carparks) and HKSTP Science Park (P1–P3) are already live directly from `data.gov.hk`.
- **GitHub Web UI Deploy Note**: Drag the root files (including `banner.jpg` and the 4 `.png` icons) into your repo root. To enable optional Swire + Festival Walk polling, add `.github/workflows/poll-private-malls.yml` via **Add file → Create new file**, ensure **Settings → Actions → General → Read and write permissions** is enabled, and click **Run workflow** once.
