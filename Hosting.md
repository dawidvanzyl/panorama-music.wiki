# Hosting

This page lists what any host must provide for Panorama Music. Use it if you do not use the supplied Compose file, for example on a container platform with a managed database.

The application is one container image, built from the `Dockerfile` in the repository. The image contains the API and the built frontend.

## What the host must provide

| Need | Detail |
|---|---|
| Container runtime | It must run the image built from the `Dockerfile`. |
| Port | The API listens on the port in `ASPNETCORE_URLS` or `ASPNETCORE_HTTP_PORTS`. The image defaults to `10000`. The Compose file sets `3000`. Point the platform at the port that you choose. |
| Health check | `GET /api/health` returns `200 OK`. |
| PostgreSQL 16 or later | The `Migrations` connection needs a user that can create roles and schemas. The `DefaultConnection` uses the `panorama_app` role, which the API creates. See [Database](Database). |
| Database connection style | If the platform offers pooled and direct connections, use the pooled one for `DefaultConnection`. |
| Outbound email | The API sends plain SMTP without sign-in or TLS. Some hosts block outbound SMTP ports such as 25 and 587. If yours does, use a relay on another port or another host. See [Email](Email). |
| HTTPS in front | One reverse proxy or platform edge, and no more. See [Reverse proxy and HTTPS](Reverse-Proxy-and-HTTPS). |
| Durable storage for the certificate | The platform does not back up the certificate. Keep a copy elsewhere. See [Data Protection key](Data-Protection-Key). |
| Outbound internet access | For the Pwned Passwords check. |

## Settings

Set the same variables as in [Configuration reference](Configuration-Reference). On a platform without the Compose file you must also set:

| Variable | Value |
|---|---|
| `ASPNETCORE_ENVIRONMENT` | `Production` |
| `DataProtection__KeyProtection` | `Certificate` |
| `Email__Provider` | `Smtp` |
| `ConnectionStrings__DefaultConnection` | Connection string for the `panorama_app` role |
| `ConnectionStrings__Migrations` | Connection string for the privileged user |

## Platforms that stop idle services

If the platform stops the container when it is idle, the first request after a pause is slow. The application keeps its state in the database, so nothing is lost.
