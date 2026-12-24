# Resale Market Datasets & Latency Benchmarks

Open weekly datasets for **secondary ticketing** (compatible with Vivid Seats public catalog), **live commerce** (compatible with Whatnot public GraphQL), and rolling 7-day HTTP/GraphQL latency telemetry — automatically published by **[ResaleDataAPI](https://resaledataapi.com/)**.

## Quick Links
- **Live Hub & Reports:** https://resaledataapi.com/reports/
- **RSS Feed:** https://resaledataapi.com/rss.xml
- **Free Sandbox API Key (250 req/mo, zero credit card):** https://resaledataapi.com/register/
- **Remote MCP Server (`mcp.json`):** `https://mcp.resaledataapi.com/mcp/`
- **MCP Server & Python SDK Repo:** https://github.com/wb-data-api/resaledataapi-mcp
- **Interactive OpenAPI Docs:** https://api.resaledataapi.com/docs

## Repository Structure
- `datasets/vivid-seats/` — Weekly secondary ticket floor prices & event metadata (CSV + JSON)
- `datasets/whatnot/` — Weekly public product listings & collectibles snapshots (CSV + JSON)
- `benchmarks/` — Rolling 7-day gateway `p50`/`p95` latency & cache-hit JSON summaries
- `reports/` — Full Markdown editions mirrored from https://resaledataapi.com/reports/

## Latest Published Reports

| Week | GitHub Mirror | Canonical Hub |
| --- | --- | --- |
| `2026-w52` | [2026-W52 Secondary Ticket Floor Price Index (US Events)](reports/2026-w52-secondary-ticket-price-index.md) | [Web Report](https://resaledataapi.com/reports/2026-w52-secondary-ticket-price-index/) |
| `2026-w52` | [Zero-502 API Gateways: Redis Singleflight & Stale-If-Error Patterns](reports/2026-w52-redis-singleflight-stale-if-error-api-gateway.md) | [Web Report](https://resaledataapi.com/reports/2026-w52-redis-singleflight-stale-if-error-api-gateway/) |

## License & Disclaimer
Datasets are provided under CC BY 4.0 with attribution to [ResaleDataAPI](https://resaledataapi.com/). ResaleDataAPI is an independent technical provider accessing publicly available catalog endpoints; it is not affiliated with, endorsed by, or sponsored by Vivid Seats or Whatnot.
