# BugFlow — Intelligent Defect Tracking System with Resolution Assistance

BugFlow is a full-stack **Software Issue Tracking & Resolution Platform** built with **Python Flask**, **SQLite**, **Bootstrap 5**, **CSS**, **HTML**, and **scikit-learn TF-IDF** resolution intelligence. It implements all four milestones from foundation to workflow collaboration, REST API & CI/CD, security hardening, performance optimization, analytics, and automated testing.

## Key Features Across Milestones 1–4

- **Milestone 1 – Foundation & RBAC**:
  - Modular Flask + SQLite architecture (`users`, `projects`, `sprints`, `issues`, `comments`, `attachments`, `activity_logs`, `github_links`).
  - Role-Based Access Control for **Admin**, **Project Manager**, **Developer**, and **Tester**.
  - Dashboard with Total, Open, In-Progress, Resolved, and Critical Active KPIs + multi-criteria search & filtering.
- **Milestone 2 – Workflow, Classification, Collaboration & GitHub**:
  - Issue classification dropdowns: **Issue Type**, **Severity**, **Priority**, and **Affected Module**.
  - Strict workflow state machine (`Open -> In Progress -> Testing -> Resolved -> Closed`, plus `Reopened`) that rejects invalid transitions.
  - Comments, secure file attachments (upload/download), Sprint creation & Kanban Board, and full Activity History timeline.
  - GitHub repository connection, commit/PR linking, and webhook sync (`/api/v1/github/webhook`).
- **Milestone 3 – REST API, Analytics, Admin & CI/CD**:
  - HS256 JWT-authenticated REST API (`/api/v1/...`).
  - **Intelligent Resolution Assistant** (TF-IDF similarity matching against resolved defects, probable root cause, step-by-step fix playbook, and best-fit assignee recommendation).
  - Admin Console for user provisioning and RBAC management.
  - GitHub Actions CI/CD workflow (`.github/workflows/ci.yml`).
- **Milestone 4 – Testing, Performance, Security & Reporting**:
  - SQLite WAL mode + composite database indexes + eager loading (`joinedload`) + aggregated SQL counts.
  - CSRF protection, Werkzeug password hashing, parameterized queries, Jinja2 autoescaping, and HTTP security headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`).
  - Advanced Analytics: Bug Fix Rate, Average Resolution Time, Monthly Productivity, Module Hotspots, and Developer Leaderboard.

## Quickstart

```bash
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

### Demo Accounts (Seeded Automatically)

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `Admin@123` |
| Project Manager | `pm` | `Manager@123` |
| Developer | `dev1` | `Dev@123` |
| Tester | `tester` | `Tester@123` |

## Running Tests

```bash
pytest -v
```

## Documentation

- [REST API Reference](docs/API_REFERENCE.md)
- [Role-Based User Guide](docs/USER_GUIDE.md)
- [Deployment & Milestone 1–4 Verification Report](docs/DEPLOYMENT_AND_TEST_REPORT.md)
