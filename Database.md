# Database

Panorama Music uses PostgreSQL 16 or later. The Compose file starts a `postgres:16` container. The container publishes no port, so only the API can reach it.

## Two connections

The API uses two connections to the same database.

| Connection | User | Used for |
|---|---|---|
| `DefaultConnection` | `panorama_app` | All normal work at run time. |
| `Migrations` | `POSTGRES_USER` | Startup only: schema migrations and the creation of the `panorama_app` role. |

The Compose file builds both connection strings from your `.env.prod`. You do not write them.

## The `panorama_app` role

The role has full read and write access to the `identity`, `students` and `teachers` schemas. It has `INSERT` and `SELECT` only on the `audit.audit_events` table. The audit log is append-only: a compromised API cannot change or delete audit records.

The API creates the role and sets its password from `POSTGRES_APP_PASSWORD` each time it starts. To rotate the password, change the value and restart.

## Migrations

The API runs all pending migrations when it starts. You do not run them yourself. Back up the database before you upgrade. See [Backups and upgrades](Backups-and-Upgrades).

## Using your own PostgreSQL server

Use the production Compose file as a guide, and see [Hosting](Hosting) for what the server must allow.

## Do not use `RESET_DB`

The `RESET_DB` setting wipes every schema and loads test data. It exists for test runs only. The production Compose file does not pass it.
