# Vista

> **Unified infrastructure observability for Grove Platform**

**URL**: [vista.grove.place](https://vista.grove.place)

Vista is the centralized monitoring dashboard for Grove Platform infrastructure. It provides unified observability across 9+ workers, databases, and storage services with real-time metrics, health checks, alerting, and cost tracking.

*"Rings tells writers about their readers. Vista tells the grove keeper about the grove itself."*

---

## Features

- **Real-time Monitoring** - Metrics updated every 5 minutes
- **Health Checks** - Uptime tracking for all service endpoints
- **Email Alerts** - Resend-powered alerts for threshold breaches
- **Cost Tracking** - Daily/monthly Cloudflare cost estimation
- **Historical Data** - 90-day retention with tiered storage
- **Secure Access** - Heartwood authentication (admin-only)
- **Dashboard UI** - SvelteKit with Chart.js visualizations

---

## Architecture

Vista comprises three core components:

| Component | Purpose | Technology |
|-----------|---------|------------|
| **Collector** | Cron worker gathering metrics every 5 min | Cloudflare Workers |
| **API** | Authenticated endpoints for dashboard | Cloudflare Workers |
| **Dashboard** | 7-page monitoring UI | SvelteKit + Pages |

**Data Flow:** Collector → Cloudflare APIs → D1 (time-series) + KV (real-time) → API Worker → Dashboard

---

## Project Structure

```
GroveMonitor/
├── packages/
│   ├── collector/        # Cron worker - data collection (every 5 min)
│   ├── api/              # API worker for dashboard
│   └── dashboard/        # SvelteKit UI (Cloudflare Pages)
├── migrations/           # D1 database schemas
├── shared/               # Shared TypeScript types & constants
└── docs/                 # Project documentation
    └── specs/            # Project specifications
```

**Monorepo**: Uses pnpm workspaces for dependency management

---

## Quick Start

### Prerequisites

- **Node.js** 20+
- **pnpm** 8+
- **Cloudflare Account** with Workers, D1, KV, R2, and Pages enabled
- **Resend Account** for email alerts
- **Heartwood** OAuth client configured

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Set Up Cloudflare Resources

```bash
# Create D1 database
wrangler d1 create vista-db

# Create KV namespace
wrangler kv:namespace create VISTA_KV

# Create R2 bucket (for cold storage)
wrangler r2 bucket create vista-archive
```

### 3. Run Database Migrations

```bash
pnpm db:migrate
```

### 4. Configure Secrets

```bash
# Copy templates
cp secrets_template.json secrets.json
cp .dev.vars.example .dev.vars

# Set production secrets
cd packages/collector
wrangler secret put CF_API_TOKEN
wrangler secret put CF_ACCOUNT_ID
wrangler secret put RESEND_API_KEY
wrangler secret put ALERT_EMAIL_TO
```

### 5. Configure Heartwood Authentication

```bash
# Generate client secret
CLIENT_SECRET=$(openssl rand -base64 32)

# Store secrets for Pages
echo "vista" | wrangler pages secret put GROVEAUTH_CLIENT_ID
echo "$CLIENT_SECRET" | wrangler pages secret put GROVEAUTH_CLIENT_SECRET
echo "https://vista.grove.place/auth/callback" | wrangler pages secret put GROVEAUTH_REDIRECT_URI
```

### 6. Local Development

```bash
pnpm dev:collector      # Run collector locally
pnpm dev:api            # Run API locally
pnpm dev:dashboard      # Run dashboard locally
```

### 7. Deploy

```bash
pnpm deploy:all         # Deploy everything
```

---

## Monitored Services

### Workers (9)
- groveauth (auth.grove.place)
- scout (scout.grove.place)
- grove-domain-tool (domains.grove.place)
- autumnsgrove (autumnsgrove.dev)
- library-enhancer-api
- grove-backup-worker
- autumnsgrove-daily-summary (cron)
- autumnsgrove-sync-posts (cron)

### Data Stores
- **D1 Databases:** 9 instances
- **R2 Buckets:** 6 instances
- **KV Namespaces:** 7 instances

---

## Dashboard Pages

| Page | Route | Description |
|------|-------|-------------|
| Overview | `/` | System health snapshot, critical alerts, cost summary |
| Workers | `/workers` | Per-worker request rates, errors, latency charts |
| Databases | `/databases` | D1 storage usage, query performance, size trends |
| Storage | `/storage` | R2 bucket inventory, KV namespace metrics |
| Health | `/health` | Uptime calculations, endpoint status history |
| Alerts | `/alerts` | Threshold config, alert history, acknowledgment |
| Costs | `/costs` | Daily/monthly breakdowns, trend analysis |

---

## Alert Configuration

Default thresholds (configurable in dashboard):

| Metric | Warning | Critical |
|--------|---------|----------|
| Error Rate | 5% | 10% |
| Latency (p95) | 500ms | 2000ms |
| Health Check | - | Failure |
| D1 Size | 8GB | 9.5GB |
| Daily Cost | $5 | $10 |

Alerts sent via **Resend email** to configured administrators.

---

## Security

- **Authentication:** Heartwood OAuth (admin-only access)
- **Session Validation:** All requests validate via `/session/validate`
- **API Tokens:** Stored as Wrangler secrets, never committed
- **CORS:** Restricted to vista.grove.place in production

---

## Data Retention

| Tier | Duration | Storage | Resolution |
|------|----------|---------|------------|
| Hot | 0-7 days | KV | 5-minute |
| Warm | 7-90 days | D1 | Hourly aggregates |
| Cold | 90+ days | R2 | Daily archives |

---

## Development

### Commands

```bash
# Development
pnpm dev:collector      # Run collector locally
pnpm dev:api            # Run API locally
pnpm dev:dashboard      # Run dashboard locally

# Build & Type Check
pnpm build              # Build all packages
pnpm typecheck          # Check types

# Database
pnpm db:migrate         # Run D1 migrations

# Deploy
pnpm deploy:all         # Deploy everything
pnpm deploy:collector   # Deploy collector only
pnpm deploy:api         # Deploy API only
pnpm deploy:dashboard   # Deploy dashboard only

# Logs
pnpm logs:collector     # Tail collector logs
pnpm logs:api           # Tail API logs
```

---

## Documentation

- **[Vista Spec](docs/specs/vista-spec.md)** - Full project specification
- **[AGENT.md](AGENT.md)** - Development workflows
- **[AgentUsage/](AgentUsage/)** - Detailed guides

---

## License

Private - Grove Platform Internal

---

**Stack:** TypeScript | SvelteKit | Cloudflare Workers | D1 | KV | R2 | Chart.js | TailwindCSS

**Monitoring:** 9 Workers | 9 D1 DBs | 6 R2 Buckets | 7 KV Namespaces
