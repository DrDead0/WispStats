# WispStats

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

## Why WispStats?

Modern web analytics tools are often heavy, invasive, and expensive to scale. **SkiffStats** strips analytics down to what actually matters:

- **Privacy by Default:** No cookies, no cross-site tracking, no personal data stored—GDPR/CCPA friendly out of the box.
- **High-Throughput Ingestion:** Built on Go and Gin with Redis-backed buffering and IP rate limiting to absorb traffic spikes without dropping events.
- **Fast Aggregations:** Direct, indexed PostgreSQL queries (`pgx/v5`) for instant pageview, referrer, and daily traffic breakdowns.
- **Single Binary & Cloud-Native:** Compiles to a tiny static binary; ships with Docker Compose for single-node setups and Kubernetes manifests with Horizontal Pod Autoscaling (`HPA`) for production clusters.

---

## Architecture

```text
Client / Tracking Script
         │
         ▼
  [ Go Ingestion API ] ──► [ Redis ] (Rate Limiting, Event Buffering, Cache)
         │
         ▼
   [ PostgreSQL ] (Sites, API Keys, Raw Events, Aggregated Stats)
```

---

## Quick Start

### Option 1: Docker Compose (Recommended)

```bash
git clone [https://github.com/](https://github.com/)<your-username>/skiffstats.git
cd skiffstats
cp .env.example .env
docker compose up -d
```

The API will be available at `http://localhost:8080`.

### Option 2: Run from Source

**Prerequisites:** Go 1.25+, PostgreSQL 16+, Redis 7+

```bash
git clone [https://github.com/](https://github.com/)<your-username>/skiffstats.git
cd skiffstats
go mod tidy
go run cmd/server/main.go
```

---

## Configuration

Configure SkiffStats using environment variables (or a `.env` file):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8080` | HTTP server port |
| `DATABASE_URL` | — | PostgreSQL connection string |
| `REDIS_ADDR` | `localhost:6379` | Redis server address |
| `RATE_LIMIT_RPM` | `120` | Max ingestion requests per IP per minute |

---

## API Reference

### Health Check

```bash
curl http://localhost:8080/health
```

### Ingest an Event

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

### Query Site Stats

```bash
curl "http://localhost:8080/api/stats?site_id=example.com&range=7d" \
  -H "X-API-Key: your_site_api_key"
```

---

## Deployment

### Kubernetes

Production manifests (`Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress`, and `HPA`) are located in the `/k8s` directory:

```bash
kubectl apply -f k8s/
```

---

## Contributing

Contributions are welcome! Fork the repo, create a feature branch (`git checkout -b feat/your-feature`), commit your changes, and open a Pull Request.

## License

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
