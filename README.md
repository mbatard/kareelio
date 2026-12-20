# Kareelio

[![CI](https://github.com/mbatard/kareelio/actions/workflows/ci.yml/badge.svg)](https://github.com/mbatard/kareelio/actions/workflows/ci.yml)
[![Docker](https://github.com/mbatard/kareelio/actions/workflows/docker.yml/badge.svg)](https://github.com/mbatard/kareelio/actions/workflows/docker.yml)
[![CodeQL](https://github.com/mbatard/kareelio/actions/workflows/codeql.yml/badge.svg)](https://github.com/mbatard/kareelio/actions/workflows/codeql.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

Job application tracker — manage your job search in one place.

## Stack

- **Backend**: Go 1.27.5, chi router, PostgreSQL 16, bcrypt, HttpOnly session cookies
- **Frontend**: React 18, TypeScript, Vite, TailwindCSS, i18next
- **Database**: PostgreSQL 16
- **Local deployment**: Docker Compose
- **Production deployment**: Kubernetes (manifests in `deploy/k8s/`)

## Features

- Track job applications through the full pipeline (draft → applied → interview → test → offer → decision)
- Per-user data isolation (multi-tenant by user ID, no data leakage)
- Admin role with full user management (create, disable, delete users)
- Admin dashboard with KPIs, conversion funnel, and breakdowns
- Admin audit log with actor, action, IP, timestamp, and metadata
- Admin account is protected (cannot be deleted, deactivated, or role-changed)
- Admin can reset user passwords from the edit page
- Email verification for public registrations with resend support
- Admin can force-resend verification emails for unverified non-admin users
- Encrypted job application sensitive fields with backfill and enforcement controls
- Light/dark/system theme toggle
- FR/EN/system language toggle
- Profile management (name, email, password, language, theme)
- Email validation (RFC-compliant, backend + frontend)
- Application table with sortable columns (company, title, status, location, remote, priority, date)
- Last-date column showing the most recent milestone date per application
- Application filtering by status and text search
- CSV export and import (append or replace mode) with transactional safety
- About page with version info
- Semantic Release with Conventional Commits
- Health and readiness endpoints

## Job Application Fields

| Field | Description |
|-------|-------------|
| Company | Company name |
| Title | Job title |
| Status | Draft, Applied, Responded, Interview, Test, Offer, Rejected, Withdrawn |
| Salary | Min/max, currency |
| Contract type | CDI, CDD, Freelance, Internship, Apprentice, Other |
| Location | City / area |
| Remote | On site, Hybrid, Full remote |
| Benefits | Perks and benefits |
| Announcement URL | Link to the job posting |
| Applied at | Application date |
| Response received | Yes/No + date |
| First contact | Date + Video/Phone/In Person |
| Test | Yes/No + date + notes |
| Offer | Yes/No + date + amount |
| Priority | Low, Medium, High |
| Source | LinkedIn, Welcome to the Jungle (WTTJ), Indeed, Referral, Agency, Website, Other |
| Recruiter contact | Contact details |
| Notes | Free-form notes |

## Quick Start (Docker Compose)

```bash
# Clone and configure
cp .env.example .env
# Edit .env with your values (at minimum, change passwords)

# Start everything
make dev

# Or manually
docker compose up --build
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:8080
- PostgreSQL: localhost:5432

Default admin credentials:
- Email: `admin@kareelio.local`
- Password: `admin`

> **Change the default password immediately in production.**

## Development

### Prerequisites

- Go 1.27.5+
- Node.js 20+
- PostgreSQL 16+ (or use Docker)

### Backend

```bash
cd backend
go mod download
go run ./cmd/server
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Tests

```bash
make test            # Run all tests
make test-backend    # Backend only
make test-frontend   # Frontend only
make govulncheck     # Scan Go code and dependencies for known vulnerabilities
make actionlint      # Lint GitHub Actions workflows
```

### Lint

```bash
make lint
```

## Configuration

Key environment variables:

| Variable | Description |
|----------|-------------|
| `APP_PUBLIC_URL` | Public frontend URL used in verification links |
| `REGISTRATION_ENABLED` | Enables or disables public registration |
| `VERIFICATION_TOKEN_TTL_HOURS` | Verification token lifetime, default `24` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM` | SMTP relay settings; local and K8s examples default to unauthenticated port `25` |
| `SMTP_USERNAME`, `SMTP_PASSWORD` | Optional SMTP credentials; leave empty for an unauthenticated trusted relay |
| `SMTP_TIMEOUT_SECONDS` | SMTP connect/send timeout, default `10` |
| `VITE_DEBUG_LOGS` | Enables safe frontend API lifecycle logs when set to `true`; dev mode logs by default |
| `DATA_ENCRYPTION_KEY_ID` | Identifier stored in encrypted field envelopes |
| `DATA_ENCRYPTION_KEY` | Base64 encryption key for job application sensitive fields |
| `JOB_APPLICATIONS_BACKFILL` | Runs job application encryption backfill at backend startup |
| `JOB_APPLICATIONS_BACKFILL_DRY_RUN` | Counts backfill candidates without writing when `true` |
| `JOB_APPLICATIONS_REQUIRE_ENCRYPTED_READS` | Fails startup/reads if encrypted data is required but unavailable |

For production mail, `SMTP_HOST` is provided from the Kubernetes secret, while `SMTP_PORT=25` and `SMTP_FROM` are configured in the ConfigMap. For production encryption, `DATA_ENCRYPTION_KEY_ID` and `DATA_ENCRYPTION_KEY` must be present in the Kubernetes secret; generate the key with a 32-byte base64 value such as `openssl rand -base64 32`. Do not commit real SMTP credentials or encryption keys.

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | /api/healthz | No | Health check |
| GET | /api/readyz | No | Readiness check |
| POST | /api/auth/register | No | Register and send verification email |
| POST | /api/auth/login | No | Login |
| POST | /api/auth/logout | Yes | Logout |
| GET | /api/auth/me | Yes | Current user |
| POST | /api/auth/verify-email | No | Verify email token |
| POST | /api/auth/resend-verification | No | Public resend for unverified account |
| GET | /api/profile | Yes | Get profile |
| PUT | /api/profile | Yes | Update profile |
| PUT | /api/profile/password | Yes | Change password |
| GET | /api/job-applications | Yes | List applications |
| POST | /api/job-applications | Yes | Create application |
| GET | /api/job-applications/:id | Yes | Get application |
| PUT | /api/job-applications/:id | Yes | Update application |
| DELETE | /api/job-applications/:id | Yes | Delete application |
| GET | /api/job-applications/export | Yes | Export applications as CSV |
| POST | /api/job-applications/import | Yes | Import applications from CSV |
| GET | /api/about | Yes | Version info |
| GET | /api/users | Admin | List users |
| POST | /api/users | Admin | Create user |
| GET | /api/users/:id | Admin | Get user |
| PUT | /api/users/:id | Admin | Update user |
| DELETE | /api/users/:id | Admin | Delete user |
| PUT | /api/users/:id/password | Admin | Reset user password |
| POST | /api/users/:id/resend-verification | Admin | Force-resend verification email for unverified non-admin user |
| GET | /api/admin/dashboard | Admin | Dashboard stats |
| GET | /api/admin/audit | Admin | Audit log |

## Kubernetes Deployment

Manifests are in `deploy/k8s/`. Security-hardened with `runAsNonRoot`, `readOnlyRootFilesystem`, `drop ALL` capabilities, `automountServiceAccountToken: false`, CiliumNetworkPolicy (deny-all + explicit allow), and Traefik IngressRoute with HSTS + rate limiting via Middleware CRDs.

```bash
cd deploy/k8s
cp secret.example.yaml secret.yaml
# Edit secret.yaml with production values

kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f networkpolicy.yaml
kubectl apply -f traefik-middlewares.yaml
kubectl apply -f postgres-statefulset.yaml
kubectl apply -f postgres-service.yaml
kubectl apply -f backend-deployment.yaml
kubectl apply -f backend-service.yaml
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-service.yaml
kubectl apply -f ingress.yaml
```

## Docker Images

Images are published to GitHub Container Registry on every push to `main` and on version tags. You can also rebuild and publish them manually from the Docker workflow.

| Image | GHCR |
|-------|------|
| Backend | `ghcr.io/mbatard/kareelio-backend` |
| Frontend | `ghcr.io/mbatard/kareelio-frontend` |

Pull:

```bash
docker pull ghcr.io/mbatard/kareelio-backend:main
docker pull ghcr.io/mbatard/kareelio-frontend:main
```

To rebuild and publish both images manually, run **Actions → Docker → Run workflow** on the desired branch. Builds use the Docker layer cache by default. Enable **Récupérer les images de base et reconstruire sans le cache Docker** to pull fresh base images and rebuild without the cache.

## Project Structure

```
kareelio/
├── .github/                    # CI/CD workflows, Dependabot
│   └── workflows/
│       ├── ci.yml              # Go tests + frontend build
│       ├── docker.yml          # Docker build + GHCR push
│       └── codeql.yml          # Security analysis
├── backend/                    # Go API
│   ├── cmd/server/             # Entry point
│   ├── internal/
│   │   ├── config/             # Environment configuration
│   │   ├── database/           # PostgreSQL connection + migrations
│   │   ├── encryption/         # Data encryption helpers
│   │   ├── handler/            # HTTP handlers
│   │   ├── mailer/             # Verification email delivery
│   │   ├── middleware/          # Auth, CORS, security, logging, audit
│   │   ├── model/              # Data types
│   │   ├── repository/         # Database queries
│   │   ├── router/             # Route definitions
│   │   └── validation/         # Email and input validation
│   ├── migrations/             # SQL migrations
│   ├── test/                   # Tests
│   ├── Dockerfile
│   └── go.mod
├── frontend/                   # React + TypeScript
│   ├── src/
│   │   ├── components/         # Shared components (KpiCard, MapCard, Navbar)
│   │   ├── contexts/           # Auth, Theme, Language
│   │   ├── constants/          # Shared constants (statusColors)
│   │   ├── i18n/               # Translations (FR, EN)
│   │   ├── pages/              # Page components
│   │   ├── services/           # API client
│   │   ├── types/              # TypeScript types
│   │   └── utils/              # Utility functions (email validation)
│   ├── Dockerfile
│   └── package.json
├── deploy/k8s/                 # Kubernetes manifests
├── docker-compose.yml          # Local development
├── Makefile                    # Common commands
├── package.json                # Semantic Release
└── .releaserc.json
```

## Security

### OWASP Top 10 Coverage

| Risk | Mitigation |
|------|------------|
| Broken Access Control | Data isolation by `owner_user_id`, RBAC, admin protections |
| Cryptographic Failures | bcrypt passwords, encrypted sensitive application fields, HttpOnly/SameSite session cookies |
| Injection | Parameterized queries (pgx), input validation |
| Insecure Design | CSRF protection, rate limiting, security headers |
| Security Misconfiguration | K8s security contexts, CiliumNetworkPolicy, Traefik hardening |
| Vulnerable Components | Pinned base images, no `latest` tags in K8s |
| Auth Failures | Rate limiting on login (10 req/min per IP), session timeout |
| Data Integrity Failures | CSV formula injection protection, strict import validation |
| Logging Failures | Comprehensive audit log and safe request/action logs without secrets or verification tokens |
| SSRF | Origin/Referer validation on state-changing requests |

### Specific Measures

- **Passwords**: bcrypt with default cost
- **Job application encryption**: sensitive fields are encrypted with an application-managed key and can be backfilled before enforcing encrypted reads
- **Email verification**: public registration requires token verification; resend flows avoid public account enumeration
- **Sessions**: HttpOnly, Secure, configurable SameSite policy, configurable duration
- **Rate limiting**: 10 requests/min per IP on `/api/auth/login`
- **CSRF**: Origin/Referer check on POST/PUT/PATCH/DELETE
- **CSV import**: Formula injection protection (prefix `=`, `+`, `-`, `@`), strict enum validation, 1000-row limit
- **CSV export**: All fields sanitized against formula injection
- **Password reset** (admin): revokes all sessions for the target user
- **Security headers**: CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy
- **K8s**: `runAsNonRoot`, `readOnlyRootFilesystem`, `drop ALL` capabilities, `automountServiceAccountToken: false`
- **K8s CiliumNetworkPolicy**: default deny-all, explicit allow for Traefik→frontend→backend→postgres
- **K8s IngressRoute**: Traefik with HSTS, rate limiting, security headers via Middleware CRDs
- **Image pinning**: specific version tags (no `latest` in K8s manifests)
- **Panic recovery**: middleware catches panics, returns 500
- **Request timeouts**: 30s timeout per request
- **Data isolation**: all job application queries filter by `owner_user_id` (never just `id`)
- **Admin protections**: cannot be deleted, deactivated, or role-changed; email locked

## Release

This project uses [Semantic Release](https://github.com/semantic-release/semantic-release).

Commits must follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add job application filtering
fix: resolve data leakage between users
chore(release): 1.0.0
```

## Development Note

Kareelio was built with AI-assisted development using [OpenCode](https://opencode.ai).

The codebase has been reviewed, tested, and curated by the project maintainer.
AI assistance was used as a development accelerator, but the project direction,
feature decisions, validation, and final responsibility remain with the maintainer.

## License

[GNU Affero General Public License v3.0](LICENSE) - Copyright (c) 2026 Mikael Batard
