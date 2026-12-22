# WispStats

A lightweight, privacy-first web analytics engine built for speed and simplicity. Designed as a self-hostable, zero-bloat alternative to bloated tracking suites—capturing pageviews, referrers, and traffic trends without cookies or heavy client scripts.

## Why WispStats?

- **Privacy-First:** No cookies, no cross-site tracking, and no personal data collection.
- **Minimal Footprint:** Compiled to a single Go binary with low memory overhead and sub-millisecond ingestion latency.
- **Built for Scale:** Designed to handle high-throughput event ingestion with Redis buffering, rate limiting, and horizontal auto-scaling.
- **Self-Hostable:** Runs anywhere via Docker Compose or Kubernetes with zero vendor lock-in.

## Architecture

- **Ingestion & API:** Go (Gin)
- **Storage:** PostgreSQL
- **Buffering & Rate Limiting:** Redis
- **Deployment:** Docker, Kubernetes

## API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service health check |
| `POST` | `/api/event` | Ingest a pageview or custom event |
| `GET` | `/api/stats` | Query aggregated site analytics |

### Example Event Payload

```json
POST /api/event
Content-Type: application/json

{
  "site_id": "example.com",
  "path": "/pricing",
  "referrer": "[https://google.com](https://google.com)"
}
```

## Quick Start

### Prerequisites
- Go 1.25+
- Docker & Docker Compose (optional, for full stack)

### Run Locally

```bash
git clone [https://github.com/](https://github.com/)<your-username>/wispstats.git
cd wispstats
go mod tidy
go run cmd/server/main.go
```

## License

MIT