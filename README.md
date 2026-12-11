# bos-bridge-python-starter
Official Python starter kit for the BOS Bridge REST API — stream 8-layer institutional Break of Structure (BOS) swing trading signals across Forex Majors, Gold (XAUUSD), and Bitcoin.
# BOS Bridge — Python Developer Starter Kit

Official Python client starter for the **[BOS Bridge REST API](https://bos-bridge.co.ke)** — stream institutional 8-layer Break of Structure (BOS) swing signals, live stop-loss updates, and verified trade outcomes across **Forex Majors**, **Gold (XAUUSD)**, and **Bitcoin (BTCUSD)**.

## Quick Links
* **Command Center & 3-Day Free Trial:** [https://bos-bridge.co.ke](https://bos-bridge.co.ke)
* **REST API v1 Documentation:** [https://bos-bridge.co.ke](https://bos-bridge.co.ke)
* **Live Verified Track Record:** [FX Blue Statement](https://fxblue.com)

## Quickstart

1. Create a free trial account at **[bos-bridge.co.ke](https://bos-bridge.co.ke)** and copy your `X-API-Key` (`bos_...`) from your dashboard.
2. Install `requests`:
   ```bash
   pip install requests
   ```
3. Set your API key and run `bot.py`:
   ```bash
   export BOS_API_KEY="bos_paste_your_live_key_here"
   python bot.py
   ```

## Available Endpoints
* `GET /api/v1/signals/active` — Real-time active swing positions with live trailing stop-loss and take-profit levels.
* `GET /api/v1/signals/history?limit=20` — Recent 8-layer confluence evaluations and closed trade results.

---
*Disclaimer: BOS Bridge provides automated software infrastructure and technical signal data feeds only. Trading involves risk.*
