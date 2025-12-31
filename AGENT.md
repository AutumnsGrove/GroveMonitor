# Project Instructions - Agent Workflows

> **Note**: This is the main orchestrator file. For detailed guides, see `AgentUsage/README.md`

---

## Project Purpose
**Vista** (internally: GroveMonitor) is the centralized monitoring dashboard for Grove Platform infrastructure. Accessible at `vista.grove.place`, it provides unified observability across 9+ workers, databases, and storage services with real-time metrics, health checks, alerting, and cost tracking.

*"Rings tells writers about their readers. Vista tells the grove keeper about the grove itself."*

## Tech Stack
- **Language**: TypeScript
- **Frontend Framework**: SvelteKit with Cloudflare Pages adapter
- **Backend**: Cloudflare Workers (Cron + API)
- **Database**: Cloudflare D1 (SQLite)
- **Storage**: Cloudflare KV (real-time metrics), R2 (snapshots)
- **Key Libraries**: Chart.js (visualizations), date-fns (date utilities), TailwindCSS (styling)
- **Package Manager**: pnpm (monorepo workspace)

## Architecture Notes
**Monorepo Structure**: Three packages (collector, api, dashboard) sharing common types
- `packages/collector/` - Cron worker that runs every 5 minutes to collect metrics from Cloudflare APIs and perform health checks
- `packages/api/` - API worker serving authenticated dashboard data from D1 and KV
- `packages/dashboard/` - SvelteKit UI deployed to Cloudflare Pages
- `shared/` - Shared TypeScript types and constants
- `migrations/` - D1 database schema migrations
- `docs/specs/` - Project specifications

**Data Flow**: Collector → Cloudflare APIs → D1 (time-series) + KV (real-time) → API Worker → Dashboard

**Authentication**: Heartwood OAuth integration (admin-only access). All requests validate sessions through `/session/validate`. Non-admin users receive 403 Forbidden.

**Alerting**: Email alerts via Resend API when thresholds are breached (error rates >5%, latency >2000ms, health check failures, database size, costs)

**Data Retention**:
- Hot (0-7 days): KV for real-time snapshots
- Warm (7-90 days): D1 with hourly aggregates
- Cold (90+ days): R2 archives

---

## Essential Instructions (Always Follow)

### Core Behavior
- Do what has been asked; nothing more, nothing less
- NEVER create files unless absolutely necessary for achieving your goal
- ALWAYS prefer editing existing files to creating new ones
- NEVER proactively create documentation files (*.md) or README files unless explicitly requested

### Naming Conventions
- **Directories**: Use CamelCase (e.g., `VideoProcessor`, `AudioTools`, `DataAnalysis`)
- **Date-based paths**: Use skewer-case with YYYY-MM-DD (e.g., `logs-2025-01-15`, `backup-2025-12-31`)
- **No spaces or underscores** in directory names (except date-based paths)

### TODO Management
- **Always check `TODOS.md` first** when starting a task or session
- **Update immediately** when tasks are completed, added, or changed
- Keep the list current and manageable

### Git Workflow Essentials

**After completing major changes, you MUST commit your work.**

**Conventional Commits Format:**
```bash
<type>: <brief description>

<optional body>

🤖 Generated with [Claude Code](https://claude.ai/code)

Co-Authored-By: [Model Name] <agent@localhost>
```

**Common Types:** `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`

**Examples:**
```bash
feat: Add user authentication
fix: Correct timezone bug
docs: Update README
```

**For complete details:** See `AgentUsage/git_guide.md`

---

## When to Read Specific Guides

**Read the full guide in `AgentUsage/` when you encounter these situations:**

### Secrets & API Keys
- **When managing API keys or secrets** → Read `AgentUsage/secrets_management.md`
- **Before implementing secrets loading** → Read `AgentUsage/secrets_management.md`
- **When integrating external APIs** → Read `AgentUsage/api_usage.md`

### Cloudflare Development
- **When deploying to Cloudflare** → Read `AgentUsage/cloudflare_guide.md`
- **Before using Cloudflare Workers, KV, R2, or D1** → Read `AgentUsage/cloudflare_guide.md`
- **When setting up Cloudflare MCP server** → Read `AgentUsage/cloudflare_guide.md`

### Package Management
- **When using UV package manager** → Read `AgentUsage/uv_usage.md`
- **Before creating pyproject.toml** → Read `AgentUsage/uv_usage.md`
- **When managing Python dependencies** → Read `AgentUsage/uv_usage.md`

### Version Control
- **Before making a git commit** → Read `AgentUsage/git_guide.md`
- **When initializing a new repo** → Read `AgentUsage/git_guide.md`
- **For git workflow and branching** → Read `AgentUsage/git_guide.md`
- **For conventional commits reference** → Read `AgentUsage/git_guide.md`

### Database Management
- **When working with databases** → Read `AgentUsage/db_usage.md`
- **Before implementing data persistence** → Read `AgentUsage/db_usage.md`
- **For database.py template** → Read `AgentUsage/db_usage.md`

### Search & Research
- **When searching across 20+ files** → Read `AgentUsage/house_agents.md`
- **When finding patterns in codebase** → Read `AgentUsage/house_agents.md`
- **When locating TODOs/FIXMEs** → Read `AgentUsage/house_agents.md`

### Testing
- **Before writing Python tests** → Read `AgentUsage/testing_python.md`
- **Before writing JavaScript/TypeScript tests** → Read `AgentUsage/testing_javascript.md`
- **Before writing Go tests** → Read `AgentUsage/testing_go.md`
- **Before writing Rust tests** → Read `AgentUsage/testing_rust.md`


### Code Quality
- **When refactoring code** → Read `AgentUsage/code_style_guide.md`
- **Before major code changes** → Read `AgentUsage/code_style_guide.md`
- **For style guidelines** → Read `AgentUsage/code_style_guide.md`

### Project Setup
- **When starting a new project** → Read `AgentUsage/project_setup.md`
- **For directory structure** → Read `AgentUsage/project_setup.md`
- **Setting up CI/CD** → Read `AgentUsage/project_setup.md`

---

## Quick Reference

### Security Basics
- Store API keys in `secrets.json` (NEVER commit)
- Add `secrets.json` to `.gitignore` immediately
- Provide `secrets_template.json` for setup
- Use environment variables as fallbacks


### House Agents Quick Trigger
**When searching 20+ files**, use house-research for:
- Finding patterns across codebase
- Searching TODO/FIXME comments
- Locating API endpoints or functions
- Documentation searches

---

## Code Style Guidelines

### Function & Variable Naming
- Use meaningful, descriptive names
- Keep functions small and focused on single responsibilities
- Add docstrings to functions and classes

### Error Handling
- Use try/except blocks gracefully
- Provide helpful error messages
- Never let errors fail silently

### File Organization
- Group related functionality into modules
- Use consistent import ordering:
  1. Standard library
  2. Third-party packages
  3. Local imports
- Keep configuration separate from logic

---

## Communication Style
- Be concise but thorough
- Explain reasoning for significant decisions
- Ask for clarification when requirements are ambiguous
- Proactively suggest improvements when appropriate

---

## Complete Guide Index
For all detailed guides, workflows, and examples, see:
**`AgentUsage/README.md`** - Master index of all documentation

---

*Last updated: 2025-12-31*
*Project: Vista (GroveMonitor)*
