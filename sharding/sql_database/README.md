# Database Files

## Quick Setup

Import `stayease.sql` — contains the full schema, seed data, user roles, and performance indexes.

```bash
# MySQL CLI
source stayease.sql

# Or via MySQL Workbench: Server > Data Import
```

Default login: `admin` / `admin123`

---

## Modular Files (in `database/`)

Run in this order to satisfy foreign key constraints:

| File | Contents |
|------|----------|
| `stayease_ddl.sql` | Schema — tables, PKs, FKs |
| `stayease_dml.sql` | Seed data — users, rooms, complaints, payments |
| `security_setup.sql` | MySQL user roles and grant privileges |