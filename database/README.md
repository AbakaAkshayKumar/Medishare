# MediShare Database Setup

This folder contains the consolidated MySQL 8.0+ database schema for **MediShare**, ready to share on GitHub or import into any local/remote MySQL server.

## Files

- [`medishare_schema.sql`](./medishare_schema.sql) — Complete, up-to-date schema with all 9 tables (`users`, `equipment`, `bookings`, `condition_logs`, `equipment_media`, `reviews`, `waitlist`, `audit_logs`, `notifications`), indexes, foreign keys, and columns from all migration phases.

> **Related backend files (used automatically by Node.js):**
> - `backend/src/db/migrate.js` — Runs schema creation & safe incremental migrations
> - `backend/src/db/seed.js` — Seeds default demo user accounts (`admin`, `owner`, `seeker`)
> - `backend/src/db/seedEquipment.js` — Seeds sample medical equipment catalog

## Option 1: Import via MySQL Command Line

```bash
mysql -u root -p < database/medishare_schema.sql
```

## Option 2: Import via MySQL Workbench

1. Open **MySQL Workbench** and connect to your MySQL server.
2. Go to **File → Open SQL Script...** and select `database/medishare_schema.sql`.
3. Click the lightning bolt (**Execute**) button.

## Option 3: Run via Node.js Scripts (Recommended for Full Setup)

From the project root (after configuring `backend/.env` with your MySQL credentials):

```bash
npm run db:migrate
npm run db:seed
```

## Security Note Before Pushing to GitHub

- **Never commit** `backend/.env` or `frontend/.env` (both are already ignored in `.gitignore`).
- **Avoid committing** real user data dumps containing personal emails, phone numbers, or password hashes. Share `medishare_schema.sql` and use `npm run db:seed` for demo data instead.
