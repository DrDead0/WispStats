<div align="center">
  <h1>WispStats</h1>
  <p><strong>Lightweight, privacy-first web analytics engine written in Go.</strong></p>
  <p>Zero cookies. Sub-millisecond ingestion. Self-hostable anywhere.</p>

  <p>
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
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
  </p>
</div>

---

## Overview

**WispStats** is a fast, self-hostable alternative to bloated analytics platforms. Built for developers who want real-time pageviews, referrer tracking, and traffic trends without cookies, heavy client scripts, or vendor lock-in.

## Features

- **Privacy-First by Design:** No cookies, no cross-site tracking, and no PII stored—GDPR and CCPA friendly out of the box.
- **High-Throughput Ingestion:** Non-blocking Go (Gin) HTTP ingestion backed by Redis buffering and IP-based rate limiting to absorb traffic spikes.
- **Fast SQL Aggregations:** Direct, indexed PostgreSQL queries via `pgx/v5` (`pgxpool`) with zero ORM overhead.
- **Cloud-Native & Single Binary:** Compiles to a minimal static binary; ships with Docker Compose for single-node setups and Kubernetes manifests with Horizontal Pod Autoscaling (`HPA`).
- **Operational Readiness:** Built-in `/healthz` and `/readyz` probes, structured logging, and graceful `SIGTERM` shutdown.

## Architecture

```text
Client / Tracking Script
         │
         ▼
  [ Go Ingestion API ] ──► [ Redis ] (IP Rate Limiting, Event Buffering, Stats Cache)
         │
         ▼
   [ PostgreSQL ] (Sites, API Keys, Raw Events, Aggregated Stats)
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

### Build from Source

**Prerequisites:** Go 1.25+, PostgreSQL 16+, Redis 7+

```bash
git clone [https://github.com/](https://github.com/)<your-username>/wispstats.git
cd wispstats
go mod tidy
go run cmd/server/main.go
```

## Configuration

WispStats is configured via environment variables (or a `.env` file):

| Variable | Default | Required | Description |
| :--- | :--- | :---: | :--- |
| `PORT` | `8080` | No | HTTP server listen port |
| `DATABASE_URL` | — | Yes | PostgreSQL connection string |
| `REDIS_ADDR` | `localhost:6379` | No | Redis server address (`host:port`) |
| `RATE_LIMIT_RPM` | `120` | No | Max ingestion requests per IP per minute |
| `LOG_LEVEL` | `info` | No | Log verbosity (`debug`, `info`, `warn`, `error`) |

## API Reference

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/health` | None | Service liveness check |
| `POST` | `/api/sites` | Admin | Register a new domain and generate an API key |
| `POST` | `/api/event` | `X-API-Key` | Ingest a pageview or custom event |
| `GET` | `/api/stats` | `X-API-Key` | Retrieve aggregated site analytics |

<details>
<summary><strong>Example Requests (curl)</strong></summary>

#### Ingest an Event
```bash
curl -X POST http://localhost:8080/api/event \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_site_api_key" \
  -d '{
    "site_id": "example.com",
    "path": "/pricing",
    "referrer": "[https://google.com](https://google.com)"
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
│   ├── handlers/       # HTTP route handlers & validation
│   ├── middleware/     # API key auth & IP rate limiting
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