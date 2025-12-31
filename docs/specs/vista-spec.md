# Vista - Unified Infrastructure Observability Specification

## Project Overview

**Vista** (internally: GroveMonitor) is the centralized monitoring dashboard for Grove Platform infrastructure. Accessible at `vista.grove.place`, it provides unified observability across 9+ workers, databases, and storage services.

**Stack:** SvelteKit + Cloudflare Workers + D1 + KV + R2

## Core Goals

The system aims to:
- Create a single control center monitoring all Grove services
- Collect real-time metrics with 90-day historical retention
- Alert administrators via email when thresholds breach
- Track infrastructure costs across Cloudflare products
- Monitor uptime and health status
- Provide an intuitive, secure dashboard interface

## Vista vs. Rings

| Aspect | Rings | Vista |
|--------|-------|-------|
| **Purpose** | User engagement analytics | Infrastructure observability |
| **Audience** | Blog authors | Platform operators |
| **Focus** | Reader interactions | System health & costs |

"Rings tells writers about their readers. Vista tells the grove keeper about the grove itself."

## Architecture Overview

The system comprises three core components:

**Collector Worker** (cron-based)
- Runs every 5 minutes
- Fetches metrics from Cloudflare APIs (Analytics, D1, R2)
- Executes health checks against all `*.grove.place` endpoints
- Stores time-series data in D1, snapshots in KV

**API Worker**
- Serves authenticated endpoints for dashboard
- Requires valid Heartwood session
- Routes: `/metrics`, `/health`, `/alerts`, `/costs`

**Dashboard UI** (SvelteKit)
- Seven main views: Overview, Workers, Databases, Storage, Health, Alerts, Costs
- Authentication via Heartwood integration
- Real-time metric visualization

## Security & Authentication

**Mandatory Authentication:** Vista exposes sensitive infrastructure data—database IDs, costs, system health—making authentication non-optional.

### Heartwood Integration

Vista uses Heartwood (GroveAuth) for centralized authentication. OAuth client setup requires:

```
CLIENT_SECRET=$(openssl rand -base64 32)
# Store secrets in Wrangler
echo "vista" | wrangler pages secret put GROVEAUTH_CLIENT_ID
echo "$CLIENT_SECRET" | wrangler pages secret put GROVEAUTH_CLIENT_SECRET
echo "https://vista.grove.place/auth/callback" | wrangler pages secret put GROVEAUTH_REDIRECT_URI
```

### Session Validation

All requests validate sessions through Heartwood's `/session/validate` endpoint. Unauthenticated users redirect to login; non-admin users receive 403 Forbidden.

### Access Control

| Role | Access |
|------|--------|
| Admin (isAdmin: true) | Full dashboard |
| Regular users | Denied (403) |
| Unauthenticated | Redirect to login |

## Monitored Services

### Workers (9 Total)

All HTTP-accessible workers MUST expose `/health` endpoint returning `{ status: "ok" }` with 200 status.

**Services:**
- groveauth (auth.grove.place)
- scout (scout.grove.place)
- grove-domain-tool (domains.grove.place)
- autumnsgrove (autumnsgrove.dev)
- autumnsgrove-daily-summary (cron only)
- autumnsgrove-sync-posts (cron only)
- library-enhancer-api
- (2 additional services)

### Data Stores

- **D1 Databases:** 9 instances
- **R2 Buckets:** 6 instances
- **KV Namespaces:** 7 instances

## Metrics Collection

### Per-Worker Metrics (from Cloudflare Analytics API)
- Request count
- Error rate
- P95 latency
- Status code distribution
- Cache hit ratio

### Per-D1 Database
- Size in bytes
- Row reads/writes
- Query performance

### Per-R2 Bucket
- Object count
- Total storage size
- Bandwidth usage

### Per-KV Namespace
- Read/write operations
- Size metrics

### System-Wide
- Uptime percentage
- Active incident count
- Estimated daily costs

## Alerting Configuration

### Default Thresholds

The system monitors:
- Worker error rate > 5%
- P95 latency > 2000ms
- D1 database size > 500MB
- Health check failures (3+ consecutive)
- Monthly cost projections

### Email Alerts (via Resend)

Alerts include:
- Service name and metric type
- Current value and threshold
- Timestamp and severity level
- Link to dashboard for investigation

## Dashboard UI Pages

**1. Overview (/):** System-wide health snapshot, critical alerts, cost summary

**2. Workers (/workers):** Per-worker request rates, errors, latency charts

**3. Databases (/databases):** D1 storage usage, query performance, size trends

**4. Storage (/storage):** R2 bucket inventory, KV namespace metrics

**5. Health (/health):** Uptime calculations, endpoint status history

**6. Alerts (/alerts):** Threshold configuration, alert history, acknowledgment tracking

**7. Costs (/costs):** Daily/monthly breakdowns by service type, trend analysis

## Data Retention & Storage

### Storage Architecture

- **Hot data (0-7 days):** KV for real-time snapshots and dashboard caching
- **Warm data (7-90 days):** D1 time-series tables with hourly aggregates after 7 days
- **Cold data (90+ days):** Archived to R2 for historical analysis

### Data Volume Estimates

At 5-minute collection intervals across 22 services with 8 metrics each:
- ~2,112 data points per collection cycle
- ~607,000 points daily
- ~55 MB monthly storage (D1)

### Retention Jobs

Automated cleanup tasks:
- Daily: Aggregate older than 7 days to hourly rollups
- Weekly: Remove data older than 90 days from hot tables
- Monthly: Archive to R2 for compliance/audit

## Project Structure

```
GroveMonitor/
├── packages/
│   ├── collector/          # Cron worker for data collection
│   │   ├── src/
│   │   │   ├── collectors/
│   │   │   │   ├── cloudflare-analytics.ts
│   │   │   │   ├── d1-metrics.ts
│   │   │   │   ├── r2-metrics.ts
│   │   │   │   ├── kv-metrics.ts
│   │   │   │   └── health-checks.ts
│   │   │   └── alerting/
│   │   └── wrangler.toml
│   ├── api/                # API worker
│   │   ├── src/routes/
│   │   └── middleware/auth.ts
│   └── dashboard/          # SvelteKit UI
│       ├── src/routes/
│       └── lib/components/
├── migrations/             # D1 schema files
└── shared/types.ts
```

## Implementation Phases

**Phase 1:** Core infrastructure (D1, KV, workers)
**Phase 2:** Data collection from Cloudflare APIs
**Phase 3:** Alerting system with email delivery
**Phase 4:** API layer with authentication
**Phase 5:** Dashboard UI with visualizations
**Phase 6:** Polish, documentation, monitoring

## Success Metrics

- Dashboard loads in < 2 seconds
- Alerts trigger within 5 minutes of threshold breach
- 90-day data retention maintained
- Zero authentication bypasses
- < 1% false positive alert rate

## DNS Configuration

Vista requires:
- `vista.grove.place` CNAME to Cloudflare Pages project
- `api.vista.grove.place` CNAME to API worker
- Auth callback configured in Heartwood client registration
