# Aluminum Company Management System (ERP)

A comprehensive **Enterprise Resource Planning (ERP)** platform built for aluminum manufacturing companies. The system integrates departments, employees, operations, and financial data into a single web application — centralizing business processes, improving organization, and providing fast access to accurate information.

[![Stack](https://img.shields.io/badge/Backend-Laravel%2012-red)](https://laravel.com)
[![Stack](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite-blue)](https://react.dev)
[![Stack](https://img.shields.io/badge/Language-TypeScript-3178c6)](https://www.typescriptlang.org)
[![Stack](https://img.shields.io/badge/Database-SQLite%20(default)-lightgrey)](https://www.sqlite.org)

## Overview

This monorepo delivers a full-stack ERP with role-based dashboards for **Admin**, **Supervisor**, **HR**, **Accountant**, **Sales**, and **Employee** users. Core modules include:

| Module | Capabilities |
|--------|--------------|
| **Operations** | Task management, order fulfillment, inventory & storehouse, client records |
| **Finance** | Revenue tracking, expenses, invoices, payment/receipt vouchers, aging reports |
| **HR** | Attendance, leave & salary requests, payroll, employee documents |
| **Admin** | User management, analytics, internal messaging, approval workflows |
| **AI Assist** | Supervisor task writing assist and employee AI chat (optional OpenAI integration) |

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | Laravel 12, PHP 8.2+, Sanctum API auth, SQLite (default) |
| **Frontend** | React 19, Vite, TypeScript, Tailwind CSS 4 |
| **Architecture** | REST API monorepo — `backend/` + `frontend/` |

## Prerequisites

- **PHP 8.2+** with extensions: `pdo_sqlite`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json`, `bcmath`, `fileinfo`, `curl`
- **Composer** — https://getcomposer.org
- **Node.js 20+** and **npm** — https://nodejs.org
- **Git** — https://git-scm.com

Verify installations:

```bash
php -v
composer -V
node -v
npm -v
git --version
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Mohammed123-najeh/Aluminum-company.git
cd Aluminum-company
```

### 2. Backend (Laravel)

```bash
cd backend

composer install

cp .env.example .env
php artisan key:generate

# Create SQLite database (Windows PowerShell)
New-Item -ItemType File -Path database/database.sqlite -Force

php artisan migrate
php artisan db:seed        # optional — seeds demo admin & sample data

php artisan storage:link
php artisan serve --host=127.0.0.1 --port=8000
```

API base URL: `http://localhost:8000`  
Health check: `GET http://localhost:8000/up`

> **Note:** The repo defaults to SQLite. For MySQL/PostgreSQL, update `DB_*` in `backend/.env` and re-run migrations.

### 3. Frontend (React + Vite)

In a second terminal:

```bash
cd frontend

npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

### Demo login (after seeding)

| Field | Value |
|-------|-------|
| Email | `admin@factory.com` |
| Password | `12345678` |

> These credentials are **development-only** defaults from `AdminSeeder`. Change them before any production deployment.

## Environment Variables

### Backend (`backend/.env`)

Copy from `backend/.env.example`. Key settings:

```env
APP_URL=http://localhost:8000
FRONTEND_URL=http://localhost:5173

DB_CONNECTION=sqlite

# Optional — AI task assist (server-side only)
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
```

### Frontend

Create `frontend/.env` if you need a custom API URL:

```env
VITE_API_URL=http://localhost:8000
```

For local dev, `frontend/.env.development` configures the Vite proxy target (default port `8001` on Windows when `8000` is busy).

## Common Commands

### Backend

```bash
php artisan serve              # start dev server
php artisan migrate            # run migrations
php artisan migrate:fresh      # reset database
php artisan db:seed            # seed demo data
php artisan route:list         # list API routes
composer test                  # run PHPUnit tests
```

### Frontend

```bash
npm run dev          # Vite dev server
npm run build        # production build → dist/
npm run preview      # preview production build
```

## Project Structure

```
Aluminum-company/
├── backend/          # Laravel 12 REST API
│   ├── app/          # Controllers, Models, Mail, Support
│   ├── database/     # Migrations, seeders, factories
│   ├── routes/       # api.php
│   └── tests/
├── frontend/         # React + Vite + TypeScript + Tailwind
│   ├── src/
│   │   ├── components/   # Role-based UI (admin, hr, accountant, …)
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── services/     # API client
│   └── public/
├── docs/             # Feature documentation
└── README.md
```

## Security Notes

- **Never commit** `.env` files, API keys, or database files — they are excluded via `.gitignore`.
- Rotate the default seeded admin password before deploying.
- Set `APP_DEBUG=false` and configure HTTPS in production.
- Keep `OPENAI_API_KEY` server-side only (already enforced in backend).

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `unable to open database file` | Ensure `backend/database/database.sqlite` exists |
| `No application encryption key` | Run `php artisan key:generate` |
| CORS errors | Match `FRONTEND_URL` in `.env`, then `php artisan config:clear` |
| Port in use | `php artisan serve --port=8001` or `npm run dev -- --port=5174` |

## License

Portfolio / demonstration project. Adapt licensing as needed for your organization.
