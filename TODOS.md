# Vista - Project TODOs

> *"Vista tells the grove keeper about the grove itself."*

## Current Phase: Phase 1 (Infrastructure Setup)

---

## Phase 1: Core Infrastructure Setup

### Cloudflare Resources
- [ ] Create D1 database `vista-db`
  - [ ] Run: `wrangler d1 create vista-db`
  - [ ] Copy database_id to `packages/collector/wrangler.toml`
  - [ ] Copy database_id to `packages/api/wrangler.toml`
- [ ] Create KV namespace `VISTA_KV`
  - [ ] Run: `wrangler kv:namespace create VISTA_KV`
  - [ ] Copy id to both wrangler.toml files
- [ ] Create R2 bucket `vista-archive`
  - [ ] Run: `wrangler r2 bucket create vista-archive`

### Database Setup
- [ ] Run database migrations
  - [ ] Execute: `pnpm db:migrate`
  - [ ] Verify tables created in D1 dashboard

### Secrets Configuration
- [ ] Copy `secrets_template.json` to `secrets.json`
- [ ] Configure Cloudflare API token (Analytics:Read, D1:Read, R2:Read, Workers:Read)
- [ ] Configure Cloudflare account ID
- [ ] Set up Resend account and get API key
- [ ] Configure alert email address
- [ ] Copy `.dev.vars.example` to `.dev.vars`
- [ ] Set production secrets via wrangler:
  - [ ] `cd packages/collector && wrangler secret put CF_API_TOKEN`
  - [ ] `wrangler secret put CF_ACCOUNT_ID`
  - [ ] `wrangler secret put RESEND_API_KEY`
  - [ ] `wrangler secret put ALERT_EMAIL_TO`

### Heartwood OAuth Setup
- [ ] Generate client secret: `openssl rand -base64 32`
- [ ] Register Vista as OAuth client in Heartwood
- [ ] Set GROVEAUTH_CLIENT_ID secret
- [ ] Set GROVEAUTH_CLIENT_SECRET secret
- [ ] Set GROVEAUTH_REDIRECT_URI secret (`https://vista.grove.place/auth/callback`)

### Dependencies
- [ ] Install root dependencies: `pnpm install`
- [ ] Verify all packages install correctly
- [ ] Run typecheck: `pnpm typecheck`

---

## Phase 2: Data Collection (Collector Worker)

### Health Checks Module
- [ ] Implement `packages/collector/src/collectors/health-checks.ts`
  - [ ] Create `performHealthCheck()` function
  - [ ] Check all service endpoints from constants
  - [ ] Measure response time
  - [ ] Store results in `health_checks` table

### Cloudflare Analytics Collector
- [ ] Implement `packages/collector/src/collectors/cloudflare-analytics.ts`
  - [ ] Set up Cloudflare GraphQL API client
  - [ ] Fetch worker analytics (requests, errors, latency, CPU)
  - [ ] Parse and transform data
  - [ ] Store in `metrics` table

### D1 Metrics Collector
- [ ] Implement `packages/collector/src/collectors/d1-metrics.ts`
  - [ ] Query D1 API for database stats
  - [ ] Get size, rows_read, rows_written for each DB
  - [ ] Store in `d1_stats` table

### R2 Metrics Collector
- [ ] Implement `packages/collector/src/collectors/r2-metrics.ts`
  - [ ] Query R2 API for bucket stats
  - [ ] Get object_count and total_size_bytes
  - [ ] Store in `r2_stats` table

### KV Metrics Collector
- [ ] Implement `packages/collector/src/collectors/kv-metrics.ts`
  - [ ] Query KV API for namespace stats
  - [ ] Get read/write/delete counts
  - [ ] Store in `metrics` table

### Main Collector Orchestration
- [ ] Implement `packages/collector/src/index.ts`
  - [ ] Create scheduled event handler (runs every 5 min)
  - [ ] Orchestrate all collectors
  - [ ] Update KV with real-time snapshots
  - [ ] Calculate system overview
  - [ ] Handle errors gracefully

### Testing
- [ ] Test collector locally: `pnpm dev:collector`
- [ ] Trigger manual collection
- [ ] Verify data in D1 and KV
- [ ] Deploy collector: `pnpm deploy:collector`

---

## Phase 3: Alerting System

### Alert Thresholds
- [ ] Implement `packages/collector/src/alerting/thresholds.ts`
  - [ ] Load thresholds from `alert_thresholds` table
  - [ ] Check metrics against thresholds
  - [ ] Determine if alert should trigger (worker error >5%, latency >2000ms, etc.)

### Resend Email Integration
- [ ] Implement `packages/collector/src/alerting/email.ts`
  - [ ] Create email template for alerts
  - [ ] Send email via Resend API
  - [ ] Format: service name, metric, value, threshold, severity
  - [ ] Include link to dashboard

### Alert Management
- [ ] Create incidents when thresholds breached
  - [ ] Insert into `incidents` table
  - [ ] Update KV active incidents
- [ ] Implement alert deduplication
- [ ] Test alerting with low thresholds
- [ ] Verify emails received

---

## Phase 4: API Worker with Authentication

### Heartwood Auth Middleware
- [ ] Implement `packages/api/src/middleware/auth.ts`
  - [ ] Validate session via Heartwood `/session/validate`
  - [ ] Check `isAdmin: true` for access
  - [ ] Return 403 for non-admin users
  - [ ] Redirect unauthenticated to login

### Core API Setup
- [ ] Implement `packages/api/src/index.ts`
  - [ ] Set up router for API endpoints
  - [ ] Add auth middleware to all routes
  - [ ] Add CORS middleware (restrict to vista.grove.place)

### Metrics Endpoints
- [ ] Implement `packages/api/src/routes/metrics.ts`
  - [ ] `GET /api/overview` - System summary
  - [ ] `GET /api/services` - All services list
  - [ ] `GET /api/metrics/:service` - Service metrics
  - [ ] `GET /api/metrics/:service/history` - Historical data

### Health Endpoints
- [ ] Implement `packages/api/src/routes/health.ts`
  - [ ] `GET /api/health` - All health checks
  - [ ] `GET /api/health/:endpoint` - Specific endpoint history

### Database Endpoints
- [ ] Implement `packages/api/src/routes/databases.ts`
  - [ ] `GET /api/d1` - All D1 stats
  - [ ] `GET /api/d1/:database` - Specific database
  - [ ] `GET /api/r2` - All R2 stats
  - [ ] `GET /api/r2/:bucket` - Specific bucket
  - [ ] `GET /api/kv` - All KV stats

### Alerts Endpoints
- [ ] Implement `packages/api/src/routes/alerts.ts`
  - [ ] `GET /api/alerts` - Active alerts
  - [ ] `GET /api/alerts/history` - Past alerts
  - [ ] `POST /api/alerts/acknowledge/:id` - Acknowledge alert
  - [ ] `GET /api/alerts/thresholds` - Get thresholds
  - [ ] `PUT /api/alerts/thresholds/:id` - Update threshold

### Cost Endpoints
- [ ] Implement `packages/api/src/routes/costs.ts`
  - [ ] `GET /api/costs/daily` - Daily breakdown
  - [ ] `GET /api/costs/monthly` - Monthly summary
  - [ ] `GET /api/costs/projection` - Future projection

### Testing & Deployment
- [ ] Test API locally: `pnpm dev:api`
- [ ] Verify auth flow works
- [ ] Test CORS from dashboard origin
- [ ] Deploy API: `pnpm deploy:api`

---

## Phase 5: Dashboard UI (SvelteKit)

### SvelteKit Setup
- [ ] Initialize SvelteKit in `packages/dashboard/`
  - [ ] Create `src/routes/+layout.svelte` with nav
  - [ ] Set up TailwindCSS configuration
  - [ ] Create `src/lib/api.ts` for API client
  - [ ] Create reusable components in `src/lib/components/`

### Heartwood Auth Integration
- [ ] Implement OAuth callback route
- [ ] Create login/logout flows
- [ ] Store session in cookies
- [ ] Protect all routes with auth check

### Components Library
- [ ] Create `MetricCard.svelte` - Display single metric
- [ ] Create `StatusBadge.svelte` - Service status indicator
- [ ] Create `SparklineChart.svelte` - Mini trend chart
- [ ] Create `TimeSeriesChart.svelte` - Full Chart.js chart
- [ ] Create `ServiceGrid.svelte` - Grid of service cards
- [ ] Create `UptimeGrid.svelte` - 90-day GitHub-style grid

### Overview Page (`/`)
- [ ] Create `src/routes/+page.svelte`
  - [ ] Hero stats (total services, healthy/degraded/down)
  - [ ] Service grid with status badges
  - [ ] Active incidents list
  - [ ] 24h summary (requests, errors, costs)

### Workers Page (`/workers`)
- [ ] Create `src/routes/workers/+page.svelte`
  - [ ] Table view of all workers
  - [ ] Sortable columns (requests, errors, latency)
- [ ] Create `src/routes/workers/[name]/+page.svelte`
  - [ ] Request volume chart (24h/7d/30d toggles)
  - [ ] Error rate chart
  - [ ] Latency distribution
  - [ ] Status code breakdown

### Databases Page (`/databases`)
- [ ] Create `src/routes/databases/+page.svelte`
  - [ ] D1 overview table
  - [ ] Size warnings near limits
- [ ] Create `src/routes/databases/[name]/+page.svelte`
  - [ ] Size over time chart
  - [ ] Read/write trends
  - [ ] Query performance

### Storage Page (`/storage`)
- [ ] Create `src/routes/storage/+page.svelte`
  - [ ] R2 buckets table (object count, size)
  - [ ] KV namespaces table (read/write patterns)
  - [ ] Combined storage cost estimate

### Health Page (`/health`)
- [ ] Create `src/routes/health/+page.svelte`
  - [ ] 90-day uptime grid (GitHub contribution style)
  - [ ] Response time history chart
  - [ ] Recent incidents timeline
  - [ ] Uptime percentage per service

### Alerts Page (`/alerts`)
- [ ] Create `src/routes/alerts/+page.svelte`
  - [ ] Active alerts list with acknowledge buttons
  - [ ] Alert history with resolution time
  - [ ] Threshold configuration UI
  - [ ] Email notification settings

### Costs Page (`/costs`)
- [ ] Create `src/routes/costs/+page.svelte`
  - [ ] Daily cost breakdown (stacked bar chart)
  - [ ] Monthly projection
  - [ ] Per-service cost breakdown
  - [ ] Cost trend analysis

### Testing & Deployment
- [ ] Test dashboard locally: `pnpm dev:dashboard`
- [ ] Verify all pages load
- [ ] Test authentication flow
- [ ] Test responsiveness (mobile/tablet)
- [ ] Deploy dashboard: `pnpm deploy:dashboard`
- [ ] Configure custom domain `vista.grove.place`

---

## Phase 6: Polish & Launch

### Data Retention Jobs
- [ ] Implement daily aggregation job (7+ days → hourly rollups)
- [ ] Implement weekly cleanup (90+ days → remove from D1)
- [ ] Implement monthly R2 archival

### Performance
- [ ] Optimize Chart.js bundle size
- [ ] Add loading skeletons for charts
- [ ] Implement data caching in dashboard
- [ ] Ensure dashboard loads < 2 seconds

### Mobile Responsiveness
- [ ] Test all pages on mobile
- [ ] Adjust layouts for small screens
- [ ] Make charts responsive

### DNS Configuration
- [ ] Configure `vista.grove.place` CNAME to Cloudflare Pages
- [ ] Configure `api.vista.grove.place` CNAME to API worker
- [ ] Verify auth callback URL in Heartwood

### Monitoring the Monitor
- [ ] Add health endpoint to collector (`/health`)
- [ ] Add health endpoint to API worker (`/health`)
- [ ] Set up self-monitoring alerts

### Launch Checklist
- [ ] All workers deployed and running
- [ ] Cron schedule active (every 5 min)
- [ ] Custom domains configured
- [ ] Heartwood OAuth working
- [ ] Secrets set in production
- [ ] Test email alert received
- [ ] Verify data flowing through all services
- [ ] Monitor for 24h to ensure stability

---

## Success Metrics

- [ ] Dashboard loads in < 2 seconds
- [ ] Alerts trigger within 5 minutes of threshold breach
- [ ] 90-day data retention maintained
- [ ] Zero authentication bypasses
- [ ] < 1% false positive alert rate

---

## Future Enhancements (Post-Launch)

- [ ] Add Slack integration (in addition to email)
- [ ] Add anomaly detection (ML-based)
- [ ] Create mobile app (PWA)
- [ ] Add cost optimization recommendations
- [ ] Implement incident post-mortems
- [ ] Add custom metric tracking
- [ ] Create public status page
- [ ] Add webhook callbacks for external integrations
- [ ] Implement SLO tracking

---

**Last updated**: 2025-12-31
**Current Phase**: Phase 1 (Infrastructure Setup)
