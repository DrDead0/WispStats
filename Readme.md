<div align="center">
  <h1>WispStats</h1>
  <p><strong>Headless, real-time web analytics &amp; AI-bot telemetry engine written in Go.</strong></p>
  <p>Track human vs. AI-crawler traffic and fire instant spike alerts—zero cookies, zero dashboard bloat.</p>

  <p>
    <a href="#why-wispstats">Why WispStats</a> •
    <a href="#features">Features</a> •
    <a href="#architecture">Architecture</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#api-reference">API</a> •
    <a href="#deployment">Deployment</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Go-1.25+-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
    <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
    <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
    <img src="https://img.shields.io/badge/Kubernetes-HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square&logo=opensourceinitiative&logoColor=white" alt="License" />
  </p>
</div>

---

## Why WispStats?

Traditional self-hosted analytics tools are passive—they ship heavy web dashboards you forget to check and silently discard bot traffic. **WispStats** is built for developers and backend engineers who want **active, headless telemetry**:

- **Active, Not Passive:** Detects traffic surges in real time using Redis sliding windows and pushes instant alerts to Discord, Slack, or custom webhooks.
- **Human vs. AI-Bot Visibility:** Instead of blindly dropping bots, WispStats classifies every hit at ingestion (`human`, `ai_crawler`, `search_bot`, `other`) so you know exactly which pages `GPTBot`, `ClaudeBot`, or `PerplexityBot` are scraping.
- **Headless & Ultra-Lightweight:** No heavy frontend bundle to maintain. Compiles to a single Go binary with a minimal memory footprint—query `/api/stats` directly or scrape `/metrics` with Prometheus/Grafana.

## Features

- **Privacy-First by Design:** Zero cookies, zero cross-site tracking, and no PII stored.
- **AI-Crawler Classification:** Fast, low-allocation `User-Agent` classification at ingestion time.
- **Real-Time Spike Webhooks:** Configurable threshold alerts via Redis sliding windows with cooldown protection.
- **Spike-Proof Ingestion:** Go (Gin) HTTP API backed by Redis buffering and IP rate limiting to absorb sudden traffic surges without overwhelming PostgreSQL.
- **Direct SQL Aggregations:** Indexed PostgreSQL queries via `pgx/v5` (`pgxpool`) with zero ORM overhead.
- **Cloud-Native Ready:** Multi-stage Docker builds, Docker Compose for single-node setups, and Kubernetes manifests with Horizontal Pod Autoscaling (`HPA`).

## Architecture

```text
Client / Website Event
         │
         ▼
  [ Go Ingestion API ] ──► [ Redis ] (IP Rate Limit, Sliding-Window Spike Detector, Event Buffer)
         │                     │
         │                     └──► [ Async Webhook Worker ] ──► Discord / Slack / Custom URL
         ▼
   [ PostgreSQL ] (Sites, API Keys, Classified Events, Aggregated Stats)
```

## Quick Start

### Docker Compose (Recommended)

```bash
git clone [https://github.com/](https://github.com/)<your-username>/wispstats.git
cd wispstats
cp .env.example .env
docker compose up -d
```

The API will be available at `http://localhost:8080`.

### Run from Source

**Prerequisites:** Go 1.25+, PostgreSQL 16+, Redis 7+

```bash
git clone [https://github.com/](https://github.com/)<your-username>/wispstats.git
cd wispstats
go mod tidy
go run cmd/server/main.go
```

## Configuration

Configure WispStats using environment variables (or a `.env` file):

| Variable | Default | Required | Description |
| :--- | :--- | :---: | :--- |
| `PORT` | `8080` | No | HTTP server listen port |
| `DATABASE_URL` | — | Yes | PostgreSQL connection string |
| `REDIS_ADDR` | `localhost:6379` | No | Redis server address (`host:port`) |
| `RATE_LIMIT_RPM` | `120` | No | Max ingestion requests per IP per minute |
| `SPIKE_WINDOW_SEC` | `300` | No | Sliding window duration (seconds) for spike detection |
| `LOG_LEVEL` | `info` | No | Log verbosity (`debug`, `info`, `warn`, `error`) |

## API Reference

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/health` | None | Service liveness check |
| `GET` | `/metrics` | None | Prometheus-compatible metrics endpoint |
| `POST` | `/api/sites` | Admin | Register a domain, webhook URL, and issue an API key |
| `POST` | `/api/event` | `X-API-Key` | Ingest and classify a pageview or custom event |
| `GET` | `/api/stats` | `X-API-Key` | Query aggregated human vs. AI-bot traffic and top pages |

<details>
<summary><strong>Example Requests (curl)</strong></summary>

#### Register a Site with Spike Webhook
```bash
curl -X POST http://localhost:8080/api/sites \
  -H "Content-Type: application/json" \
  -d '{
    "domain": "example.com",
    "webhook_url": "[https://discord.com/api/webhooks/](https://discord.com/api/webhooks/)...",
    "spike_threshold": 50
  }'
```

#### Ingest an Event
```bash
curl -X POST http://localhost:8080/api/event \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_site_api_key" \
  -H "User-Agent: GPTBot/1.0" \
  -d '{
    "site_id": "example.com",
    "path": "/docs/api",
    "referrer": "[https://news.ycombinator.com](https://news.ycombinator.com)"
  }'
```

#### Query Site Stats
```bash
curl "http://localhost:8080/api/stats?site_id=example.com&range=7d" \
  -H "X-API-Key: your_site_api_key"
```

</details>

## Project Structure

```text
wispstats/
├── cmd/
│   └── server/         # Application entrypoint
├── internal/
│   ├── classifier/     # Human vs. AI-bot User-Agent classification
│   ├── handlers/       # HTTP route handlers & validation
│   ├── middleware/     # API key auth & IP rate limiting
│   ├── notifier/       # Async spike detection & webhook dispatcher
│   ├── storage/        # PostgreSQL (pgx/v5) & Redis clients
│   └── models/         # Core domain structs
├── migrations/         # Raw SQL schema migrations
├── k8s/                # Kubernetes manifests (Deployment, Service, Ingress, HPA)
├── Dockerfile          # Multi-stage production build
└── docker-compose.yml  # Local full-stack environment
```

## Deployment

### Kubernetes

Apply the production manifests located in `/k8s`:

```bash
kubectl apply -f k8s/
```

Includes `Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress`, and `HorizontalPodAutoscaler` (`HPA`) configurations.

## Development & Testing

```bash
# Run unit tests
go test -v ./...

# Run load tests (requires k6)
k6 run scripts/loadtest.js
```

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feat/your-feature`)
3. Commit your changes (`git commit -m "feat: add your feature"`)
4. Push to the branch (`git push origin feat/your-feature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.
