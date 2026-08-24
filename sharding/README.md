# StayEase – Sharding & Distributed Architecture

Extends the StayEase web application from a monolithic MySQL database to a horizontally scaled 3-node distributed cluster using hash-based sharding.

**Demo:** [Sharding](https://youtu.be/UKfagpJ16jc)

---

## Architecture

### Shard Key & Partitioning
Transactional tables (`members`, `room_allocations`, `complaints`) are sharded across 3 MySQL nodes using `Member_ID % 3`:

| Hash | Node |
|------|------|
| 0 | Port 3307 |
| 1 | Port 3308 |
| 2 | Port 3309 |

Chosen because `Member_ID` is high-cardinality, immutable, and present in the `WHERE` clause of most application queries — keeping a student's profile, room allocation, and complaints co-located on one node.

### Reference Data Replication
MySQL cannot JOIN across physical servers. Static infrastructure tables (`rooms`, `hostels`, `roles`, `complaint_types`) are fully replicated to all three nodes so JOINs execute locally without cross-network calls.

### Query Routing (Flask layer)

**Direct routing** — single-key lookups and inserts: compute `Member_ID % 3`, open one connection to the target node.

**Scatter-Gather** — admin/warden dashboards: open concurrent connections to all 3 nodes, execute in parallel, merge and sort results in Python memory before returning a unified JSON response.

---

## Key Files

| File | Purpose |
|------|---------|
| `app/migrate_to_cluster.py` | Extracts from monolith, hashes, inserts into target shards |
| `app/utils.py` | `get_shard_connection(member_id)` router + scatter-gather port list + JWT wrappers |
| `app/routes_admin.py` | Scatter-Gather routing for global dashboards |
| `app/routes_portfolio.py` | Direct routing for user-specific lookups and inserts |
| `sql_codes/stayease_shard.sql` | Shard schema setup |
| `sql_database/stayease.sql` | Source monolith schema |

---

## Trade-offs

**CAP classification: AP** — when a node fails, surviving nodes keep serving their subset of users rather than blocking the entire system. ~66% of users experience zero disruption if one node goes down.

**Cross-shard aggregations** (e.g. `COUNT(*)` across all students) require scatter-gather and in-memory merging, introducing latency proportional to the slowest shard.

**Adding a fourth shard** requires re-hashing all existing data (modulo 4). Consistent hashing would eliminate this overhead for future scale-out.

**Write amplification** — any update to a replicated reference table must propagate to all 3 nodes (3x writes for `rooms`, `hostels`, etc.).

---

## Setup

```bash
pip install -r requirements.txt

# 1. Start 3 MySQL instances on ports 3307, 3308, 3309

# 2. Run migration (extracts from local monolith, distributes to cluster)
python app/migrate_to_cluster.py

# 3. Start the app
python app/app.py
```

---

## Structure

```
sharding/
├── app/
│   ├── static/
│   ├── templates/
│   ├── utils/
│   ├── app.py
│   ├── migrate_to_cluster.py
│   ├── routes_admin.py
│   ├── routes_auth.py
│   ├── routes_portfolio.py
│   ├── routes_security.py
│   └── utils.py
├── sql_codes/
│   └── stayease_shard.sql
├── sql_database/
│   └── stayease.sql
├── logs/
│   └── audit.log
└── requirements.txt
```