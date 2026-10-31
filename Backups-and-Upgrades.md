# Backups and upgrades

## What to back up

| Item | How often | Notes |
|---|---|---|
| The database | Daily, and before every upgrade | All application data and the keyring are in it. |
| The PFX certificate and its password | Once, and after any change | Not in the database. See [Data Protection key](Data-Protection-Key). |
| `.env.prod` | After any change | It holds your secrets. Store it as safely as the certificate. |

## Back up the database

Run this from the repository folder. Use your own value for `POSTGRES_USER` and `POSTGRES_DB`.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod \
  exec -T db pg_dump -U postgres -d panorama_music > backup.sql
```

## Restore the database

Stop the API first so that nothing writes during the restore. Restore into an empty database.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod stop api
docker compose -f docker-compose.prod.yml --env-file .env.prod \
  exec -T db psql -U postgres -d panorama_music < backup.sql
docker compose -f docker-compose.prod.yml --env-file .env.prod start api
```

Test your restore on a spare host before you need it.

## Upgrade

1. Back up the database.
2. Pull the new code and rebuild:

```bash
git pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

3. Check `curl http://127.0.0.1:3000/api/health`.

The API runs the new migrations when it starts. Before you upgrade, read the commit history since your version (`git log`). There is no automatic way back from a migration. To go back, restore the backup that you made in step 1 and run the old code.
