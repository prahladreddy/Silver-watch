# Silver Watch

Minimal mobile-first personal dashboard for global silver (XAG/USD) and Nippon India Silver ETF (SILVERBEES), with an India Standard Time clock.

## Deployment

GitHub Pages is deployed through the GitHub Actions workflow at `.github/workflows/pages.yml`. Pushes to `main` trigger deployment. Expected site URL: https://prahladreddy.github.io/Silver-watch/

## Current data status

**Market prices are not connected.** The dashboard intentionally displays placeholders until a verified provider feed is configured. It does not generate sample prices or label delayed prices as live.

## Data-feed requirements

GitHub Pages is static hosting. It cannot safely store provider credentials or act as a private API proxy. A production connection needs a server-side endpoint and a data provider whose terms explicitly permit the intended personal display.

- Do not commit API keys or credentials to this repository.
- Do not scrape NSE pages or bypass exchange protections.
- Do not republish Yahoo Finance data; Yahoo's terms prohibit redistribution.
- Clearly identify provider timestamps and whether each quote is live or delayed.

The frontend expects an HTTPS endpoint configured in `API_URL` in `index.html`, returning:

```json
{
  "globalSpot": {
    "price": 0,
    "change": 0,
    "changePercent": 0,
    "timestamp": "ISO-8601",
    "status": "LIVE"
  },
  "silverbees": {
    "price": 0,
    "change": 0,
    "changePercent": 0,
    "timestamp": "ISO-8601",
    "status": "DELAYED"
  }
}
```

A missing or invalid feed leaves the price as unavailable. The page refreshes a configured endpoint every 30 seconds and formats source timestamps in IST.

## Install

Open the site in Chrome on Android and use **Install app** / **Add to Home screen**. The app shell is cached for offline loading; market prices still require a working data connection.

Personal monitoring only. Not investment advice.
