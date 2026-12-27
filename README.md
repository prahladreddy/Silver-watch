# Silver Watch

Minimal mobile-first dashboard for global silver spot (XAG/USD) and NSE Nippon India Silver ETF (SILVERBEES), with a live India Standard Time clock.

## Current status

The frontend is committed and ready for GitHub Pages. Market data is **not connected yet**. The UI intentionally shows `--` until a secure backend returns verified provider data. Never place API keys in this repository or browser JavaScript.

## Enable GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch `main`, folder `/ (root)`, then Save.
4. Wait for deployment. Expected URL: https://prahladreddy.github.io/Silver-watch/

## Connect data feeds

GitHub Pages is static hosting. It cannot safely hold provider secrets or run a private WebSocket/API proxy. Deploy a server-side proxy (for example, Cloudflare Workers), keep provider credentials in backend secrets, and set the `API_URL` constant in `index.html` to the proxy's HTTPS endpoint.

The endpoint should return JSON in this shape:

```json
{
  "globalSpot": {"price": 0, "changePercent": 0, "timestamp": "2026-12-27T12:00:00Z", "status": "LIVE"},
  "silverbees": {"price": 0, "changePercent": 0, "timestamp": "2026-12-27T12:00:00Z", "status": "LIVE"}
}
```

The UI formats source timestamps in IST and preserves the provider's `LIVE` or `DELAYED` status. Confirm data access, exchange permissions, latency, and personal-display/redistribution terms with each provider. Do not relabel delayed prices as live.