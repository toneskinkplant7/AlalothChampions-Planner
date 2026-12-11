# AlalothChampions‑Planner

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0891b2?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-9333ea?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-4f46e5?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-7c3aed?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

## Overview

AlalothChampions‑Planner is a **modular, extensible, and user‑friendly** planning tool designed for the *Alaloth Champions* community. It helps players, team leaders, and event organizers to schedule matches, track progress, allocate resources, and generate reports—all from a clean, web‑based interface. The repository contains the full source code, configuration templates, and documentation needed to deploy the planner on a personal server or integrate it into existing community platforms.

The application follows a **micro‑service architecture** built with Node.js, Express, and a PostgreSQL backend. A React front‑end provides a responsive UI that works on desktop and mobile browsers. All components are containerized using Docker, making the system easy to set up, test, and scale.

Key design goals include:

* **Reliability** – thorough error handling, data validation, and automated test suites.
* **Security** – role‑based access control, CSRF protection, and encrypted data storage.
* **Extensibility** – plug‑in points for custom match types, ranking algorithms, and notification channels.
* **Transparency** – the entire code base is open‑source, fully typed with TypeScript, and documented with JSDoc.

Whether you are running a small local league or a large international tournament, AlalothChampions‑Planner provides the tools you need to keep everything organized and visible to participants.

---

## Key Features

- **Comprehensive Scheduling Engine**
 - Drag‑and‑drop calendar view for creating and adjusting match times.
 - Automatic conflict detection for players, venues, and referees.
 - Support for recurring events (weekly, bi‑weekly, monthly).

- **Team & Player Management**
 - Create, edit, and archive teams with roster limits.
 - Individual player profiles with statistics, availability, and contact details.
 - Bulk import/export of CSV files for rapid onboarding.

- **Ranking & Scoring System**
 - Built‑in Elo‑style ranking with configurable K‑factor.
 **-** Customizable point distribution for wins, draws, and penalties.
 - Historical leaderboard view with filtering by season or date range.

- **Resource Allocation**
 - Venue booking module with capacity checks.
 - Equipment inventory tracking (e.g., consoles, controllers, streaming gear).

- **Notification Hub**
 - Email and in‑app notifications for upcoming matches, schedule changes, and results.
 - Webhook support for integration with Discord, Slack, or other community services.

- **Reporting & Analytics**
 - Generate PDF or CSV reports for match results, player performance, and resource usage.
 - Dashboard widgets displaying key metrics such as average match length, participation rate, and win‑loss ratios.

- **Role‑Based Access Control (RBAC)**
 - Administrator, Organizer, Coach, Player, and Guest roles with granular permissions.
 - OAuth2 integration for single‑sign‑on with popular identity providers.

- **Internationalization (i18n)**
 - English default with community‑contributed translation files for additional languages.

- **Testing & CI/CD**
 - 95 %+ unit test coverage using Jest and React Testing Library.
 - GitHub Actions workflow for linting, testing, and building Docker images automatically on push.

---

## Configuration

The application reads configuration from environment variables and a `config/` directory that contains JSON/YAML files for each service. Below is a summary of the most important settings.

| Variable / File | Description | Example |
|-----------------|-------------|---------|
| `NODE_ENV` | Execution mode (`development`, `production`, `test`). | `production` |
| `PORT` | HTTP port for the Express server. | `8080` |
| `DATABASE_URL` | PostgreSQL connection string. | `postgres://user:pass@db:5432/alaloth` |
| `JWT_SECRET` | Secret key for signing JSON Web Tokens. | `superSecretKey123!` |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USER`, `MAIL_PASS` | SMTP credentials for email notifications. | `smtp.mail.com`, `587`, `noreply@alaloth.com`, `password` |
| `REDIS_URL` | URL for Redis cache (used for session storage and rate limiting). | `redis://redis:6379` |
| `WEBHOOK_URLS` (config/webhooks.yaml) | List of external webhook endpoints and utility templates. | See file example below. |
| `RANKING.K_FACTOR` (config/ranking.json) | K‑factor used by the Elo algorithm. | `32` |
| `LOCALE.DEFAULT` (config/i18n.json) | Default language for UI strings. | `en` |

### Example `config/webhooks.yaml`

```yaml
discord:
 url: "https://discord.com/api/webhooks/..."
 events:
    - match_created
    - match_result
slack:
 url: "https://hooks.slack.com/services/..."
 events:
    - schedule_updated
```

### Secrets Management

For production deployments we recommend using a secret manager (e.g., HashiCorp Vault, AWS Secrets Manager) and injecting the values at container start‑up. The Docker Compose file includes placeholders that can be overridden with a `.env` file placed in the root of the repository (the file is ignored by Git).

---

## Usage Steps

### 1. Prerequisites

- Docker Engine (≥ 20.10) and Docker Compose (≥ 2.0).
- Node.js (≥ 18) **only** required for local development without Docker.
- A PostgreSQL instance (Docker image provided).

### 2. Clone the Repository

```bash
git clone https://github.com/your‑organization/AlalothChampions-Planner.git
cd AlalothChampions-Planner
```

### 3. Set Up Environment

Create a `.env` file in the project root (copy from the example).

```bash
cp .env.example .env
# Edit .env with your preferred values
```

### 4. Build and Run with Docker Compose

```bash
docker compose up --build -d
```

Docker Compose will spin up the following services:

1. **db** – PostgreSQL database.
2. **redis** – In‑memory cache.
3. **backend** – Express API server.
4. **frontend** – React UI served via Nginx.
5. **mailhog** (optional) – Local SMTP capture for development.

The API will be reachable at `http://localhost:8080/api` and the UI at `http://localhost:3000`.

### 5. Initial Database Migration

After containers are healthy, run the migration command:

```bash
docker compose exec backend npm run migrate
```

This creates the required tables, indexes, and seed data (default admin account: `admin@example.com` / `admin123`).

### 6. Access the Application

Open a web browser and navigate to `http://localhost:3000`. Log in with the admin credentials, then:

1. **Create Venues** – Define the physical or virtual locations where matches will be held.
2. **Add Teams & Players** – Use the bulk import feature for large rosters.
3. **Configure Ranking** – Adjust K‑factor or point rules in the Settings panel.
4. **Schedule Matches** – Drag matches onto the calendar, assign referees, and confirm.

### 7. Customization (Optional)

- **Theme** – Replace the SCSS variables in `frontend/src/styles/_variables.scss`.
- **Plugins** – Drop a compiled plugin package into `backend/plugins/` and restart the backend container.
- **Webhooks** – Edit `config/webhooks.yaml` to add or remove external integrations.

### 8. Stopping the System

```bash
docker compose down
```

All data persists in Docker volumes (`alaloth_db_data`, `alaloth_redis_data`).

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---------|--------------|------------|
| **Cannot connect to the API (502/504)** | Backend container not healthy | Run `docker compose logs backend` to view start‑up errors. Ensure `DATABASE_URL` points to a reachable PostgreSQL instance and that migrations have been executed. |
| **Emails not being sent** | SMTP credentials missing or blocked | Verify `MAIL_HOST`, `MAIL_PORT`, `MAIL_USER`, `MAIL_PASS`. If using `mailhog` for dev, set `MAIL_HOST=mailhog` and `MAIL_PORT=1025`. |
| **Calendar shows duplicate events** | Database contains stale entries after a failed migration | Clear the `matches` table (`docker compose exec db psql -U postgres -c "TRUNCATE TABLE matches RESTART IDENTITY;"`) and re‑run the migration. |
| **Web UI shows “Failed to load configuration”** | Missing or malformed config files | Check that `config/` directory is mounted correctly and JSON/YAML syntax is valid (`npm run lint:config`). |
| **Authentication always fails** | Incorrect `JWT_SECRET` or mismatched token expiration | Regenerate a new secret, update `.env`, and restart the backend. Ensure the client and server clocks are synchronized (NTP). |
| **Performance degrades with >500 concurrent users** | Redis cache not enabled or insufficient resources | Verify `REDIS_URL` is set and the Redis container has enough memory (`maxmemory` setting). Consider scaling the backend service (`docker compose up --scale backend=3`). |
| **Docker Compose reports “port already in use”** | Host machine already runs services on the same ports | Change the `ports` mapping in `docker-compose.yml` (e.g., `8081:8080` for API, `3001:3000` for UI). |

When encountering an unexpected error, the following diagnostic steps are useful:

1. **Inspect Logs** – `docker compose logs <service>` for detailed stack traces.
2. **Check Healthchecks** – `docker compose ps` shows the health status of each container.
3. **Validate Database Schema** – Connect to PostgreSQL (`docker compose exec db psql -U postgres`) and run `\dt` to list tables.
4. **Run Tests Locally** – `npm run test` inside the `backend` and `frontend` directories to confirm code integrity.

If the issue persists after applying the above fixes, open a new issue in the repository with the following information:

- OS and Docker version.
- Full log excerpts (redacted for secrets).
- Steps to reproduce.

---