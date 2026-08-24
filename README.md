# StayEase – Hostel Management System

A full-stack web application and relational database system built for a Databases course (CS 432) at IIT Gandhinagar. The project evolved across four progressive assignments — from schema design to a live web app with JWT auth, ACID-compliant transactions, and a distributed sharding architecture.

> **Stack:** Python (Flask) · MySQL (InnoDB) · HTML/CSS/JavaScript · B+ Tree (custom engine) · JWT

---

## What It Does

StayEase centralises all hostel operations into a single web application with role-based dashboards for four user types:

| Role | Capabilities |
|------|-------------|
| **Admin** | Global oversight — all members, complaints, room capacities, and audit logs |
| **Warden** | Student movement tracking, damaged furniture inventory, hostel-level management |
| **Security** | Live visitor and student in/out tracking with real-time search and one-click sign-in/out |
| **Student** | View profile, room allocation, payment history; raise maintenance complaints |

---

## Architecture & Key Technical Work

### Module A – Database Design & Schema (Assignment 1)
- Designed a **3NF-normalized relational schema** with 12 entities (Members, Rooms, Room Allocations, Payments, Complaints, Visitor Logs, Movement Logs, Furniture Inventory, and more)
- Enforced referential integrity with `ON UPDATE CASCADE` / `ON DELETE RESTRICT` foreign keys
- Applied domain constraints (age > 0, valid gender/status enums, checkout > allocation date) and business logic constraints (one active allocation per member, resolved date required on closed complaints)
- No redundant relationships; surrogate PKs; composite unique constraints across email, contact number, and transaction reference

### Module B – Full-Stack Web Application (Assignment 1 Submission)
- Built a **Single Page Application** using Flask as the REST backend and vanilla JS for dynamic DOM manipulation
- Implemented **JWT-based session management** with programmatic backend route protection
- Deployed role-based dashboards with conditional UI rendering via hidden/shown sections based on authenticated role
- Live visitor and movement search using dropdown autocomplete with server-side filtering

### Module C – ACID Transactions & Custom B+ Tree Engine (Assignment 3)
- Built a **custom B+ Tree storage engine** from scratch in Python (each table backed by a dedicated B+ Tree, persisted as pickle files)
- Implemented a full **Write-Ahead Log (WAL)** with UUID-based transaction IDs, REDO/UNDO recovery on restart
- `begin()` / `commit()` / `rollback()` lifecycle with in-memory journal for reverse-order undo
- **Crash recovery** tested by destroying the in-memory DB object and verifying a fresh instance replays committed transactions from WAL
- All four ACID properties validated with dedicated test scripts:
  - **Atomicity:** 3-table transaction rolled back cleanly on Step 3 failure — no partial writes
  - **Consistency:** ghost record absent after rollback; referential integrity verified post-commit
  - **Isolation:** `threading.Lock()` serialises concurrent transactions — zero data corruption under parallel threads
  - **Durability:** committed records survive full object destruction and restart via WAL replay
- Validated at the **Flask API layer** using [Locust](https://locust.io/) load testing: 100 concurrent users, **0% failure rate**; pessimistic row-level locking (`SELECT ... FOR UPDATE`) prevented race conditions — with 5 beds available, exactly 5 bookings succeeded and 95 returned `400 Bad Request`

### Module D – Database Sharding & Scalability (Assignment 4)
- Implemented **hash-based horizontal sharding** across 3 MySQL nodes on the IITGN cluster (ports 3307–3309) using `Member_ID % 3`
- Shard key chosen for high cardinality, query alignment (most queries filter by `Member_ID`), and immutability
- Wrote a **Python migration script** that extracts, classifies by hash, and inserts records into target shards with zero overlap
- Implemented two routing patterns in the Flask data-access layer:
  - **Direct routing** for single-key lookups and inserts (compute hash → open connection to one node)
  - **Scatter-Gather** for admin/warden dashboards (parallel queries to all 3 nodes, merge in Python memory)
- Static infrastructure tables (rooms, hostels, roles, complaint_types) **replicated across all nodes** to enable local JOINs without cross-server network calls
- System classified as **AP (CAP theorem)** — surviving shards keep serving ~66% of users when one node fails

---

## Project Structure

```
stay_ease/
├── CS432_Track1_Submission/       # Module B – Full web application
│   └── Module_B/
│       ├── app/
│       │   ├── static/            # CSS, JS frontend assets
│       │   ├── templates/         # HTML (SPA)
│       │   ├── app.py             # Flask entry point
│       │   ├── routes_admin.py    # Admin dashboard API routes
│       │   ├── routes_auth.py     # Login, JWT session handling
│       │   ├── routes_portfolio.py# Student dashboard API routes
│       │   ├── routes_security.py # Gate management & live search
│       │   └── utils.py           # DB connection handlers & JWT decorators
│       ├── sql/
│       │   └── stayease.sql       # Full schema + seed data dump
│       ├── benchmark.py           # Query performance benchmarking script
│       ├── benchmark_results.ipynb
│       ├── logs/audit.log         # System audit and login tracking
│       └── requirements.txt
│
├── CS432_Track1_Assign_3/         # Module A+B – B+ Tree engine & ACID validation
│   ├── bplustree.py               # Custom B+ Tree storage engine
│   ├── db_manager.py              # DatabaseManager (inherits TransactionManager)
│   ├── transaction_manager.py     # WAL + begin/commit/rollback/recover
│   ├── table.py                   # Table abstraction layer
│   ├── ACID_Demo.ipynb            # Full ACID test suite (Jupyter)
│   ├── stress_test.py             # 100-thread concurrency stress test
│   └── locustfile.py              # Locust load test (100 concurrent users)
│
└── CS432_Track1_Assign_4/         # Sharding & distributed architecture
    ├── migrate.py                 # Data migration script (extract → classify → insert)
    ├── shard_router.py            # Hash-based direct routing + scatter-gather
    └── app/                       # Updated Flask app with distributed data layer
```

---

## Running Locally

### Prerequisites
- Python 3.8+
- MySQL Server (with MySQL Workbench or equivalent)

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/stay_ease.git
cd stay_ease/CS432_Track1_Submission/Module_B

# 2. Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # Mac/Linux
# venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up the database
# In MySQL Workbench:
#   CREATE DATABASE stayease_db;
#   Run sql/stayease.sql

# 5. Configure DB credentials in utils.py
DB_HOST     = "localhost"
DB_USER     = "root"
DB_PASSWORD = "your_password"
DB_NAME     = "stayease_db"
SECRET_KEY  = "your_jwt_secret"

# 6. Start the server
python app/app.py
# Open http://127.0.0.1:5000/dashboard
```

### Default Test Logins
*(All passwords: `admin123`)*

| Role | Username |
|------|----------|
| Admin | `admin` |
| Warden | `riya` |
| Security | `security` |
| Student | `priya` |

---

## Demo Videos

| Module | Link |
|--------|------|
| Web Application (Module A) | [YouTube](https://youtu.be/zy84JT_yegc) |
| Web Application (Module B) | [YouTube](https://youtu.be/sLhqd4x2cTs) |
| ACID Transactions (Assign 3) | [YouTube](https://youtu.be/ErBcSeXjFSo) |
| Sharding Demo (Assign 4) | [YouTube](https://youtu.be/UKfagpJ16jc) |

---

## Team

| Name | Roll No. |
|------|----------|
| Aryan Kumar | 24110055 |
| Niraj Kumar | 24110222 |
| Nityanand Karmali | 24110226 |
| Parth Kale | 24110242 |
| Patil Nachiket Kiran | 24110250 |

*Developed as part of CS 432 – Databases, IIT Gandhinagar (2025–26)*