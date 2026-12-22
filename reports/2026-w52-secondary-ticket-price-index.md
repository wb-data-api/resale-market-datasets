# 2026-W52 Secondary Ticket Floor Price Index (US Events)

**Published:** 2026-12-22 | **Source:** https://resaledataapi.com/reports/2026-w52-secondary-ticket-price-index/ | **Hub:** https://resaledataapi.com

> **Direct Answer:** For 2026-W52, ResaleDataAPI captured live secondary ticket floor prices across 10 major US sports and concert productions. Lowest tracked floor price: UFC Fight Night Parking at $13.00. Rolling 7-day gateway median latency averaged 751ms over direct HTTP with 60s Redis caching.

## Key Takeaways

- Tracked 10 high-demand live events with normalized USD floor pricing.
- Observed rolling 7-day gateway median latency of 751ms without headless browser overhead.
- Raw CSV and JSON snapshots are archived publicly for reproducible backtesting and AI agent analysis.

## Secondary Ticket Floor Price Snapshot (Vivid Seats Compatible)

| Event | Production ID | Venue / City | Floor Price | Median | Tickets | 7d Delta |
| --- | --- | --- | --- | --- | --- | --- |
| Denver Nuggets at Los Angeles Lakers | `7432210` | Crypto.com Arena / Los Angeles | $73.12 | $227.00 | 1,876 | +1.34% |
| UFC Fight Night Parking | `7752022` | American Airlines Center - TX Parking / Dallas | $13.00 | N/A | — | +0.00% |
| Denver Nuggets at Los Angeles Lakers Parking | `7432211` | Crypto.com Arena Parking / Los Angeles | $18.00 | N/A | — | +0.00% |
| Whiskey Glasses - A Tribute to Morgan Wallen Parking | `7532697` | Amos Southend Parking / Charlotte | $24.00 | N/A | — | +0.00% |
| Utah Jazz at New York Knicks Parking | `7431702` | Madison Square Garden Parking / New York | $31.00 | N/A | — | +0.00% |
| Whiskey Friends - Tribute to Morgan Wallen | `7831617` | Joes Live Rosemont / Rosemont | $33.00 | N/A | — | +0.00% |
| Back To The Start - A Tribute To Coldplay Parking | `7927594` | Bowstring Pizza and Brewyard - Wilmington Parking / Wilmington | $42.00 | N/A | — | +0.00% |
| Back To The Start - A Tribute To Coldplay | `7927593` | Bowstring - Wilmington / Wilmington | $57.00 | N/A | — | +0.00% |
| UFC Fight Night | `7752021` | American Airlines Center - TX / Dallas | $187.00 | N/A | — | +0.00% |
| Utah Jazz at New York Knicks | `7431700` | Madison Square Garden / New York | $312.00 | N/A | — | +0.00% |

## Rolling 7-Day Gateway Latency Telemetry

| Channel | Requests (7d) | Cache Hit % | p50 Latency | p95 Latency | Avg Uncached |
| --- | --- | --- | --- | --- | --- |
| All Gateway | 48 | 0.0% | 751 ms | 1137 ms | 743.1 ms |
| Vivid Seats API | 24 | 0.0% | 878 ms | 979 ms | 893.0 ms |
| Whatnot API | 24 | 0.0% | 515 ms | 1137 ms | 593.2 ms |
| Remote MCP | 0 | 0.0% | — | — | — |

## Reproduce This Query in Python / MCP

```python
import requests

resp = requests.get(
    "https://api.resaledataapi.com/v1/vivid-seats/events/7432210/pricing",
    headers={"X-API-Key": "rda_live_your_key"},
    timeout=10,
)
data = resp.json()
print("Latency ms:", data["latency_ms"], "| Pricing:", data["data"])
```

## Open Data & Disclaimer

Download the raw CSV and JSON snapshots in our public repository: [wb-data-api/resale-market-datasets](https://github.com/wb-data-api/resale-market-datasets). Live endpoints and Remote MCP docs are available at [resaledataapi.com](https://resaledataapi.com/) and [OpenAPI Docs](https://api.resaledataapi.com/docs).

> **Disclaimer:** ResaleDataAPI provides independent technical access to publicly available catalog endpoints (compatible with Vivid Seats public catalog and Whatnot public GraphQL). It is not affiliated with, endorsed by, or sponsored by Vivid Seats or Whatnot.
