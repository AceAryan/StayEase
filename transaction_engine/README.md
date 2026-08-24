# StayEase – Transaction Engine

A custom ACID-compliant database engine built from scratch in Python, backed by a B+ Tree storage layer. Includes a Write-Ahead Log for crash recovery and a Flask integration layer for multi-user concurrency validation.

**Demo:** [ACID Transactions](https://youtu.be/ErBcSeXjFSo)

---

## Architecture

```
engine/
├── bplustree.py           # B+ Tree storage — one tree per table, O(log n) ops
├── table.py               # Table abstraction — logs every op to journal + WAL before touching tree
├── db_manager.py          # Inherits TransactionManager — manages databases and disk persistence
└── transaction_manager.py # begin / commit / rollback / recover + WAL
```

### Transaction Lifecycle

`begin()` — acquires `threading.Lock`, generates UUID transaction ID, writes `BEGIN` to WAL

`commit()` — writes `COMMIT` to WAL, persists all B+ Trees to disk as pickle files, releases lock

`rollback()` — iterates in-memory journal in reverse (LIFO), undoes each op, removes incomplete entry from WAL, releases lock

`recover()` — on restart, replays committed transactions (REDO) and reverses incomplete ones (UNDO)

### WAL Log Format

Each entry is a JSON line:
```json
{"tx_id": "a1b2c3d4", "op": "INSERT", "table": "members", "key": 130, "data": {...}}
{"tx_id": "a1b2c3d4", "op": "UPDATE", "table": "rooms",   "key": 101, "data": {"old": {...}, "new": {...}}}
{"tx_id": "a1b2c3d4", "op": "COMMIT", "table": null,      "key": null, "data": null}
```
- `UPDATE` stores both old and new values to support both UNDO and REDO
- Incomplete transactions are removed from the log after rollback or recovery

---

## ACID Validation

All four properties are tested in `tests/` and demonstrated end-to-end in `demo.ipynb`.

| Property | Test | Scenario |
|----------|------|----------|
| **Atomicity** | `test_A.py` | 3-table transaction fails at step 3 → full rollback, no partial writes |
| **Consistency** | `test_C.py` | Ghost record inserted then crashed → absent after rollback; referential integrity verified post-commit |
| **Isolation** | `test_I.py` | Two concurrent threads — Thread 2 blocks at `lock.acquire()` until Thread 1 commits; no dirty reads |
| **Durability** | `test_D.py` | DB object destroyed after commit → fresh instance reloads from disk and replays WAL; all records survive |

### Concurrency Stress Test

100 concurrent threads target a single room (capacity 5), with simulated crashes every 20th request:

```
Successful Bookings   : 5  (Expected: 5)
Room Full Rejections  : 90 (Expected: 90)
Simulated Crashes     : 5  (Expected: 5)
Unexpected Errors     : 0  (Expected: 0)

[FINAL] Room 101 Capacity Remaining: 0 (Expected: 0)
MODULE B CONCURRENCY TEST PASSED PERFECTLY!
```

### Locust Load Test (Flask API layer)

100 concurrent users, 0% failure rate. Pessimistic row-level locking (`SELECT ... FOR UPDATE`) on MySQL InnoDB prevents room overbooking — with 5 beds available, exactly 5 bookings succeed and 95 return `400 Bad Request`.

---

## Running

### Prerequisites
```bash
pip install -r requirements.txt   # jupyter + flask + mysql-connector
```

### Module A — Custom Engine

```bash
# Fresh run — clear previous state
rm -rf data/ stayease_wal.log

# Initialize DB and seed data
python setup_db.py

# Run ACID tests
python tests/test_A.py   # Atomicity
python tests/test_C.py   # Consistency
python tests/test_I.py   # Isolation
python tests/test_D.py   # Durability

# Or run everything in the notebook
jupyter notebook demo.ipynb
```

### Module B — Flask API + Concurrency

```bash
# Start the API
python web/app/app.py
# Available at http://localhost:5000

# Stress test (100 concurrent threads)
python tests/stress_test.py

# Locust load test
locust -f locust/locustfile.py
# Open http://localhost:8089 → 100 users, spawn rate 10
```

---

## Structure

```
transaction_engine/
├── engine/
│   ├── bplustree.py
│   ├── db_manager.py
│   ├── table.py
│   └── transaction_manager.py
├── tests/
│   ├── test_A.py
│   ├── test_C.py
│   ├── test_I.py
│   ├── test_D.py
│   └── stress_test.py
├── locust/
│   └── locustfile.py
├── web/                        # Flask API with MySQL + pessimistic locking
├── demo.ipynb
├── setup_db.py
└── requirements.txt
```