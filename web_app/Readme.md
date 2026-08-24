# StayEase – Web Application

A full-stack hostel management system with role-based dashboards for four user types. Built with Flask, MySQL, and vanilla JavaScript as a Single Page Application.

**Demo:** [Module A](https://youtu.be/zy84JT_yegc) · [Module B](https://youtu.be/sLhqd4x2cTs)

---

## Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6) — SPA with dynamic DOM rendering per role
- **Backend:** Python 3, Flask
- **Database:** MySQL (InnoDB)
- **Auth:** JWT-based session management with backend route protection

---

## Features

| Role | Capabilities |
|------|-------------|
| **Admin** | Global member management, system-wide complaints, room capacities, audit logs |
| **Warden** | Student movement tracking, damaged furniture inventory, hostel-level ops |
| **Security** | Live visitor and student in/out tracking, real-time search, one-click sign-in/out |
| **Student** | Profile, room allocation, payment history, raise maintenance complaints |

---

## Setup

### Prerequisites
- Python 3.8+
- MySQL Server

### Steps

```bash
# 1. Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # Mac/Linux
# venv\Scripts\activate         # Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set up the database
# In MySQL Workbench or any SQL client:
CREATE DATABASE stayease_db;
USE stayease_db;
# Then run sql/stayease.sql

# 4. Configure credentials in utils.py
DB_HOST     = "localhost"
DB_USER     = "root"
DB_PASSWORD = "your_password"
DB_NAME     = "stayease_db"
SECRET_KEY  = "your_jwt_secret"

# 5. Run
python app/app.py
# Open http://127.0.0.1:5000/dashboard
```

### Test Logins
*(All passwords: `admin123`)*

| Role | Username |
|------|----------|
| Admin | `admin` |
| Warden | `riya` |
| Security | `security` |
| Student | `priya` |

---

## Structure

```
web_app/
├── app/
│   ├── static/              # CSS, JS
│   ├── templates/           # HTML (single index.html)
│   ├── utils/               # Helper modules
│   ├── app.py               # Flask entry point
│   ├── routes_admin.py      # Admin dashboard routes
│   ├── routes_auth.py       # Login & JWT session handling
│   ├── routes_portfolio.py  # Student dashboard routes
│   ├── routes_security.py   # Gate management & live search
│   └── utils.py             # DB connection & JWT decorators
├── sql/
│   └── stayease.sql         # Full schema + seed data
├── logs/
│   └── audit.log            # Login and system audit trail
├── benchmark.py             # Query performance benchmarking
├── benchmark_results.ipynb
└── requirements.txt
```