# Placement Portal Application

A full-stack campus placement portal prototype built as a college project for **Modern Application Development II (MAD-II)**. The application is intended to support interactions between students, recruiting companies, and placement administrators.

> **Project status: Archived - incomplete and no longer maintained.**
>
> Development has been discontinued. This repository is preserved as a record of the project and its development; it is not a finished product and should not be used in production.

## Overview

The project explores a role-based placement workflow. Students can register and maintain a profile, companies can register and propose placement drives, and administrators can review companies, drives, students, and applications.

The repository contains a Flask REST API, a Vue 3 frontend, SQLAlchemy models, and source code for optional Redis/Celery background processing. The backend and frontend are at different levels of completion: several API workflows are implemented, while multiple student- and company-facing frontend pages remain placeholder views.

## Current implementation

The items below describe functionality represented in the source code. They are not a claim that every workflow has been tested end to end.

### Backend

- JWT-based login and registration endpoints for students and companies.
- Role claims and route guards for administrator, company, and student access.
- Student profile retrieval and updates, approved-drive listing, drive applications, application history, placement records, and an application-export task endpoint.
- Company profile retrieval and updates, placement-drive creation and closing, application review/status updates, interview scheduling, and interview-result updates.
- Administrator endpoints for dashboard statistics and management actions involving companies, students, placement drives, and applications.
- SQLAlchemy models for users, students, student skills, companies, placement drives, eligible branches/years, applications, interviews, and placements.
- Marshmallow schemas for request validation and response serialization.

### Frontend

The Vue application includes authentication screens and administrator pages for the dashboard, companies, students, placement drives, and applications.

The student and company route groups are present, but several of their views are currently only placeholder templates. In particular, the student dashboard/profile/applications/placements views and company dashboard/profile/drives/applications views do not yet provide complete interfaces for the corresponding backend workflows.

### Background-processing code

The backend contains Celery task modules for CSV application exports, application-deadline and interview reminders, and monthly placement reports. These tasks depend on Redis and configured email delivery. Their end-to-end operation has not been verified as part of this archived snapshot.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | Vue 3, Vite, Pinia, Vue Router, Axios |
| UI styling | Bootstrap 5 and Bootstrap Icons (loaded from CDN) |
| Backend | Python, Flask, Flask-CORS |
| Database / ORM | SQLite by default, Flask-SQLAlchemy, SQLAlchemy |
| Authentication | Flask-JWT-Extended, Werkzeug password hashing utilities |
| Validation / serialization | Flask-Marshmallow, Marshmallow-SQLAlchemy |
| Caching / background jobs | Flask-Caching, Redis, Celery |
| Email | Flask-Mail |

## Repository structure

```text
Placement-Portal-Application-main/
├── backend/
│   ├── app/
│   │   ├── models/          # SQLAlchemy models
│   │   ├── routes/          # Flask API blueprints
│   │   ├── schemas/         # Marshmallow schemas
│   │   ├── services/        # Application/business logic
│   │   ├── tasks/           # Celery task definitions
│   │   ├── utils/           # Decorators, errors, response helpers
│   │   ├── config.py
│   │   ├── extensions.py
│   │   └── __init__.py      # Flask application factory
│   ├── celery_worker.py
│   ├── requirements.txt
│   ├── run.py
│   └── seed.py
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── router/
│   │   ├── services/
│   │   ├── stores/
│   │   └── views/
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
└── README.md
```

## Running locally

These steps describe the development setup. They do not imply that the incomplete application is production-ready.

### Prerequisites

- Python 3.10 or later
- Node.js 20.19 or later, or Node.js 22.12 or later (required by the Vite version recorded in `package-lock.json`)
- npm
- Redis, for the configured cache and Celery-related functionality

### 1. Start Redis

Start a local Redis server using your operating system's Redis installation. The default application configuration expects Redis at:

```text
redis://localhost:6379/0
```

Set `REDIS_URL` in the environment to use a different address.

### 2. Set up and run the backend

From the repository root:

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the Python dependencies and start Flask:

```bash
pip install -r requirements.txt
python run.py
```

The API is served at:

```text
http://localhost:5000
```

The default configuration uses SQLite. The database file is created at `backend/instance/placement.db` when the application initializes. The application currently calls `db.create_all()` during startup; a database migration workflow is not included in this repository.

### 3. Create a local administrator account

In a second terminal, from the `backend` directory with the virtual environment activated, run:

```bash
flask --app run.py seed-admin
```

The seed command reads `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the environment. If they are not set, the source code falls back to `admin@ppa.com` and `admin123`.

**Security note:** These fallback credentials are for local development only. Set your own values before creating the administrator account, and never expose the default credentials on a public or deployed instance.

### 4. Set up and run the frontend

In another terminal, from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Vite serves the frontend at:

```text
http://localhost:5173
```

The Vite development configuration proxies requests beginning with `/api` to `http://localhost:5000`.

## Configuration

The backend loads environment variables through `python-dotenv`. No `.env.example` file is included in this repository. The following variables are read by the application:

| Variable | Purpose | Default / requirement |
| --- | --- | --- |
| `FLASK_ENV` | Selects the configuration (`default`, `development`, or `production`) | `default` |
| `SECRET_KEY` | Flask application secret | Development placeholder in source; set explicitly |
| `JWT_SECRET_KEY` | JWT signing secret | Falls back to `SECRET_KEY`; set explicitly |
| `DATABASE_URL` | SQLAlchemy database connection | SQLite database under `backend/instance/` |
| `REDIS_URL` | Redis connection for caching and Celery | `redis://localhost:6379/0` |
| `ADMIN_EMAIL` | Email for the seeded administrator | `admin@ppa.com` |
| `ADMIN_PASSWORD` | Password for the seeded administrator | `admin123` |
| `MAIL_SERVER` | SMTP server | `localhost` |
| `MAIL_PORT` | SMTP port | `1025` |
| `MAIL_USE_TLS` | Enable SMTP TLS (`true` / `false`) | `false` |
| `MAIL_USERNAME` | SMTP username | Unset |
| `MAIL_PASSWORD` | SMTP password | Unset |
| `MAIL_DEFAULT_SENDER` | Default sender address | `noreply@placement.local` |

The production configuration validates that `SECRET_KEY`, `JWT_SECRET_KEY`, `DATABASE_URL`, and `REDIS_URL` are set. Email-related tasks also require a working SMTP configuration.

## API overview

The Flask API is organized into these route groups:

| Route group | Purpose |
| --- | --- |
| `/api/auth` | Student/company registration and login |
| `/api/admin` | Admin dashboard and management actions |
| `/api/student` | Student profile, drives, applications, placements, and export |
| `/api/company` | Company profile, drives, application review, and interviews |
| `/api/drives` | Public listing and detail retrieval for approved placement drives |
| `/api/applications` | Authenticated application detail retrieval |

Authentication uses bearer JWTs for protected endpoints. Access to protected routes depends on the role encoded in the token; company drive and recruitment actions additionally require company approval.

## Data model

The backend defines the following main entities:

- **User:** email, password hash, role, account status, and login metadata.
- **Student:** student profile, academic information, resume path, and related skills.
- **Company:** company profile, approval status, and account status.
- **PlacementDrive:** job/drive details, eligibility criteria, deadline, and approval status.
- **Application:** a student's application to a placement drive and its status.
- **Interview:** interview schedule, mode, venue/link, notes, and result.
- **Placement:** placement details associated with a student, company, and application.

## Known limitations

- The project is incomplete and has been archived; no further maintenance is planned.
- Several student- and company-facing Vue views are placeholders rather than finished user interfaces.
- The presence of backend routes and task modules does not establish that every workflow is fully integrated or tested.
- There is no automated test suite in the repository.
- There is no database migration setup, Docker Compose configuration, CI/CD pipeline, or deployment configuration in this repository snapshot.
- The default configuration contains development-oriented settings and must not be used as-is for deployment.
- Redis and SMTP are external services; background jobs and email features require separate configuration and verification.

## Archived project note

This repository is retained for educational and reference purposes. It reflects the state of the project when development stopped. Some features are partially implemented, some frontend screens are placeholders, and setup or runtime behavior may require further work.

## Author and academic context

**Author:** Tanuj Nain  
**Course:** Modern Application Development II (MAD-II)  
**Project:** Placement Portal Application
