# ERP Management System

A full-stack **Enterprise Resource Planning (ERP)** system built with **Flask** (backend) and **React + Vite** (frontend). It manages production, inventory, HR, sales, finance, and more — all in one platform.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Modules](#modules)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. MySQL Database Setup](#2-mysql-database-setup)
  - [3. Backend Setup](#3-backend-setup)
  - [4. Frontend Setup](#4-frontend-setup)
- [Environment Variables Reference](#environment-variables-reference)
- [Running the App](#running-the-app)
- [First Login](#first-login)
- [API Overview](#api-overview)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

---

## Tech Stack

| Layer      | Technology                                              |
|------------|---------------------------------------------------------|
| Frontend   | React 18, Vite, Tailwind CSS, Radix UI, Socket.IO Client |
| Backend    | Python 3.10+, Flask 2.3, Flask-SQLAlchemy, Flask-JWT-Extended |
| Database   | MySQL 8+                                                |
| Auth       | JWT Bearer tokens + Google OAuth (Authlib)              |
| Real-time  | Flask-SocketIO + EventLet (WebSocket)                   |
| Email      | MailerSend API / SMTP via Flask-Mail                    |
| Deployment | Gunicorn (backend), Vercel (frontend)                   |

---

## Modules

| Module        | Description                                              |
|---------------|----------------------------------------------------------|
| Production    | Production order tracking and planning                   |
| Purchase      | Purchase orders and vendor management                    |
| Store         | Stock tracking and inventory management                  |
| Assembly      | Assembly team workflows and test results                 |
| Showroom      | Showroom product listings                                |
| Sales         | Orders, customers, targets, and performance dashboards   |
| Dispatch      | Dispatch request management                              |
| Transport     | Transport jobs and part-load tracking                    |
| Finance       | Financial transactions and reporting                     |
| HR            | Employees, attendance, leave, payroll, job postings      |
| Gate Entry    | Visitor / vehicle entry and exit logs                    |
| Watchman      | Watchman department management                           |
| Reception     | Reception department management                          |
| Approval      | Cross-department approval workflows                      |
| Audit Trail   | Full audit logging across all modules                    |
| Admin         | User management, role and department assignment          |

---

## Project Structure

```
erp_latest-main/
├── backend/
│   ├── app.py                  # Flask app factory + entry point
│   ├── config.py               # Environment-based configuration
│   ├── requirements.txt        # Python dependencies
│   ├── .env.example            # Environment variable template  ← copy this to .env
│   ├── models/                 # SQLAlchemy database models
│   ├── routes/                 # Flask Blueprints (one per module)
│   ├── services/               # Business logic layer
│   └── utils/                  # JWT helpers, mail, permissions, validators
└── frontend/
    ├── src/
    │   ├── components/         # Per-department UI components
    │   ├── pages/              # Top-level pages (Dashboard, Auth, Audit)
    │   ├── hooks/              # Custom React hooks
    │   ├── lib/                # Axios instance + API helpers
    │   └── utils/              # Date formatters, logger, websocket utils
    ├── .env                    # Frontend environment (create manually)
    └── package.json
```

---

## Prerequisites

Make sure the following are installed before you begin:

| Tool        | Version  | Download |
|-------------|----------|----------|
| Python      | 3.10+    | https://www.python.org/downloads/ |
| Node.js     | 18+      | https://nodejs.org/ |
| MySQL       | 8+       | https://dev.mysql.com/downloads/ |
| Git         | Any      | https://git-scm.com/ |

> **Windows users:** Use **Command Prompt** or **PowerShell** (not Git Bash) for the Python virtual environment steps.

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

---

### 2. MySQL Database Setup

Open your MySQL client (MySQL Workbench, DBeaver, or the `mysql` CLI) and run:

```sql
CREATE DATABASE production_management CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

> You do **not** need to create any tables manually. The app creates all tables automatically on first run.

---

### 3. Backend Setup

```bash
cd backend
```

**Step 1 — Create and activate a virtual environment**

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` at the start of your terminal prompt.

**Step 2 — Install Python dependencies**

```bash
pip install -r requirements.txt
```

> This may take a few minutes. If `weasyprint` or `opencv` fail, see [Troubleshooting](#troubleshooting).

**Step 3 — Create your `.env` file**

```bash
# Windows
copy .env.example .env

# macOS / Linux
cp .env.example .env
```

Now open `backend/.env` in any text editor and fill in your values:

```env
# --- Database ---
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DATABASE=production_management

# --- Flask ---
FLASK_ENV=development
FLASK_DEBUG=True

# --- Secret Key (REQUIRED) ---
# Generate one by running: python -c "import secrets; print(secrets.token_hex(32))"
SECRET_KEY=paste_your_generated_secret_key_here

# --- Admin Account (REQUIRED — used only on first run) ---
ADMIN_DEFAULT_PASSWORD=choose_a_strong_admin_password

# --- Email / MailerSend (needed for password reset emails) ---
MAILERSEND_API_KEY=your_mailersend_api_key
MAILERSEND_FROM_EMAIL=noreply@yourdomain.com

# --- Frontend URL ---
FRONTEND_BASE_URL=http://localhost:5173
```

Generate your SECRET_KEY by running this once:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Paste the output as the value of `SECRET_KEY` in `.env`.

**Step 4 — Start the backend server**

```bash
python app.py
```

You should see:

```
🔧 Running custom migrations...
✅ Database tables created successfully!
✅ Admin user created successfully!
 * Running on http://0.0.0.0:5000
```

The backend API is now running at **http://localhost:5000**

---

### 4. Frontend Setup

Open a **new terminal window** (keep the backend running) and run:

```bash
cd frontend
```

**Step 1 — Install Node dependencies**

```bash
npm install
```

**Step 2 — Create the frontend `.env` file**

```bash
# Windows
echo VITE_API_URL=http://localhost:5000/api > .env

# macOS / Linux
echo "VITE_API_URL=http://localhost:5000/api" > .env
```

Or create `frontend/.env` manually with this content:

```env
VITE_API_URL=http://localhost:5000/api
```

**Step 3 — Start the frontend dev server**

```bash
npm run dev
```

You should see:

```
  VITE v7.x.x  ready in xxx ms
  ➜  Local:   http://localhost:5173/
```

The frontend is now running at **http://localhost:5173**

---

## Environment Variables Reference

### Backend (`backend/.env`)

| Variable                | Description                                                  | Required |
|-------------------------|--------------------------------------------------------------|----------|
| `MYSQL_HOST`            | MySQL server hostname                                        | ✅ Yes   |
| `MYSQL_USER`            | MySQL username                                               | ✅ Yes   |
| `MYSQL_PASSWORD`        | MySQL password                                               | ✅ Yes   |
| `MYSQL_DATABASE`        | Database name (`production_management`)                      | ✅ Yes   |
| `SECRET_KEY`            | Flask secret key — must be a strong random value             | ✅ Yes   |
| `ADMIN_DEFAULT_PASSWORD`| Initial password for the seeded `admin` account              | ✅ Yes   |
| `MAILERSEND_API_KEY`    | MailerSend API key (for password reset emails)               | ✅ Yes   |
| `MAILERSEND_FROM_EMAIL` | Sender email address for outgoing mail                       | ✅ Yes   |
| `FRONTEND_BASE_URL`     | Frontend URL used in password reset links                    | ✅ Yes   |
| `FLASK_ENV`             | `development` or `production`                                | Optional |
| `FLASK_DEBUG`           | `True` for dev, `False` for production                       | Optional |
| `GOOGLE_CLIENT_ID`      | Google OAuth client ID (for Google Sign-In)                  | Optional |
| `GOOGLE_CLIENT_SECRET`  | Google OAuth client secret                                   | Optional |
| `CORS_ORIGINS`          | Allowed frontend origins for CORS                            | Optional |

### Frontend (`frontend/.env`)

| Variable        | Description                         | Required |
|-----------------|-------------------------------------|----------|
| `VITE_API_URL`  | Full URL to the backend API          | ✅ Yes   |

---

## Running the App

Once both servers are running, open your browser and go to:

```
http://localhost:5173
```

| Service  | URL                        |
|----------|----------------------------|
| Frontend | http://localhost:5173      |
| Backend  | http://localhost:5000      |
| API Base | http://localhost:5000/api  |
| Health   | http://localhost:5000/api/health |

---

## First Login

On first run, the system automatically creates an admin account using the credentials from your `.env`:

| Field    | Value                                      |
|----------|--------------------------------------------|
| Username | `admin`                                    |
| Password | Whatever you set as `ADMIN_DEFAULT_PASSWORD` |

> **Important:** Change the admin password immediately after your first login.

**To approve new users:**

1. A new user registers through the signup page — their account starts as **Pending**
2. Log in as `admin` and go to **Admin Dashboard**
3. Approve or reject pending users from the user management panel

---

## API Overview

All API routes are prefixed with `/api`.

| Route Prefix       | Module                                      |
|--------------------|---------------------------------------------|
| `/api/auth`        | Login, register, password reset, OAuth      |
| `/api/production`  | Production orders                           |
| `/api/purchase`    | Purchase orders                             |
| `/api/store`       | Inventory / store                           |
| `/api/assembly`    | Assembly workflows                          |
| `/api/sales`       | Sales orders, customers, targets            |
| `/api/finance`     | Financial transactions                      |
| `/api/hr`          | Employees, leave, payroll                   |
| `/api/dispatch`    | Dispatch requests                           |
| `/api/transport`   | Transport jobs                              |
| `/api/gate-entry`  | Gate entry / exit logs                      |
| `/api/approval`    | Approval workflows                          |
| `/api/audit`       | Audit trail                                 |
| `/api/health`      | Health check (`GET` — no auth required)     |

**Authentication:** Login returns a JWT Bearer token. Pass it in every protected request:

```
Authorization: Bearer <your_token>
```

---

## Deployment

### Backend — Gunicorn (Linux / Railway / Render)

```bash
cd backend
gunicorn -w 4 -b 0.0.0.0:5000 "app:create_app()"
```

Set these in your production `.env`:

```env
FLASK_ENV=production
FLASK_DEBUG=False
FRONTEND_BASE_URL=https://your-frontend-domain.com
```

### Frontend — Vercel

1. Push your code to GitHub
2. Import the repo in [vercel.com](https://vercel.com)
3. Set **Root Directory** to `frontend`
4. Add this environment variable in Vercel project settings:

```
VITE_API_URL=https://your-backend-domain.com/api
```

5. Deploy — Vercel auto-builds on every push to `main`

---

## Troubleshooting

**`SECRET_KEY environment variable must be set` error**
→ You forgot to add `SECRET_KEY` to `backend/.env`. Generate one and add it:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

**`Access denied for user 'root'@'localhost'` (MySQL error)**
→ Check `MYSQL_USER` and `MYSQL_PASSWORD` in your `.env` match your local MySQL credentials.

**`ModuleNotFoundError` on `pip install`**
→ Make sure your virtual environment is activated — you should see `(venv)` in your terminal prompt. Re-run `venv\Scripts\activate` (Windows) or `source venv/bin/activate` (macOS/Linux).

**`weasyprint` installation fails on Windows**
→ WeasyPrint requires GTK. Either install [GTK for Windows](https://github.com/tschoonj/GTK-for-Windows-Runtime-Environment-Installer) or skip it if you don't need PDF generation — comment out `weasyprint` in `requirements.txt`.

**`npm install` fails**
→ Make sure you are inside the `frontend/` folder and using Node.js 18 or higher. Check with `node --version`.

**Frontend shows blank page or API errors**
→ Make sure `frontend/.env` has `VITE_API_URL=http://localhost:5000/api` and the backend is running on port 5000.

**CORS errors in browser console**
→ Verify the backend is running and `VITE_API_URL` in `frontend/.env` matches the actual backend URL exactly (no trailing slash).

---

## Security Notes

- **Never commit your `.env` file** — it is excluded by `.gitignore`. Only `.env.example` should be in the repository.
- `SECRET_KEY` must be a long random string. The app refuses to start without it.
- `ADMIN_DEFAULT_PASSWORD` is only used on the very first run to seed the admin user. Remove it from `.env` after setup if desired.
- All admin endpoints require a valid JWT token with `admin` or `management` department role.
- Password reset tokens are single-use and expire automatically.

---

## Contributing

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes and commit: `git commit -m "feat: describe your change"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## License

This project is proprietary. All rights reserved.
