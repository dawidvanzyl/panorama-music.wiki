# Configuration reference

You set these values in `.env.prod`. `docker-compose.prod.yml` passes them to the containers. A value that the Compose file does not pass to the API has no effect. To pass more settings, edit the `environment` list of the `api` service.

## Network

| Variable | Required | Default | Description |
|---|---|---|---|
| `API_PORT` | No | `3000` | Host port for the API. It is bound to `127.0.0.1` only. |
| `AppBaseUrl` | Yes | none | The public URL users open, for example `https://music.example.com`. The app uses it to build the links in invite and password-reset messages. |

## PostgreSQL

| Variable | Required | Default | Description |
|---|---|---|---|
| `POSTGRES_USER` | Yes | none | The privileged database user. The API uses it for migrations only. |
| `POSTGRES_PASSWORD` | Yes | none | Password of that user (secret). |
| `POSTGRES_DB` | No | `panorama_music` | Database name. |
| `POSTGRES_APP_PASSWORD` | Yes | none | Password of the restricted `panorama_app` role that the API uses at run time (secret). The API creates the role. See [Database](Database). |

## Authentication

| Variable | Required | Default | Description |
|---|---|---|---|
| `JWT__Secret` | Yes | none | Signing secret for access tokens. Use at least 32 random characters (secret). |
| `JWT__Issuer` | No | `panorama-music-api` | Issuer that the API checks in each token. |
| `JWT__Audience` | No | `panorama-music-client` | Audience that the API checks in each token. |
| `JWT__AbsoluteSessionLifetimeDays` | No | `30` | Maximum session age in days. Refreshing a token does not extend it. |
| `Admin__Email` | Yes | none | Email of the first admin. The API creates the account when no admin exists. |
| `Admin__Password` | Yes | none | Starting password of that account (secret). The first sign-in forces a password reset. |

## Email

| Variable | Required | Default | Description |
|---|---|---|---|
| `Email__From` | Yes | none | Sender address. |
| `Email__ReplyTo` | No | same as `Email__From` | Reply-to address. |
| `Email__FromDisplayName` | No | `Panorama Music` | Sender name. |
| `Smtp__Host` | Yes | none | Host name of the SMTP relay. |
| `Smtp__Port` | No | `25` | Port of the SMTP relay. |

See [Email](Email) for the limits of the SMTP support.

## Data Protection

| Variable | Required | Default | Description |
|---|---|---|---|
| `DataProtection__CertificateBase64` | Yes | none | The PFX file, base64 encoded (secret). |
| `DataProtection__CertificatePassword` | Yes | none | Password of the PFX file (secret). |
| `DataProtection__ApplicationName` | No | `PanoramaMusic` | Stable name that isolates the keys. Do not change it after the first start. |

See [Data Protection key](Data-Protection-Key).

## Logging

| Variable | Required | Default | Description |
|---|---|---|---|
| `Serilog__MinimumLevel__Default` | No | `Information` | Minimum log level. |

## Fixed by the Compose file

You cannot change these in `.env.prod`.

| Setting | Value | Reason |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | `Production` | Production mode turns on the forced password reset for the first admin sign-in. |
| `DataProtection__KeyProtection` | `Certificate` | The keyring must never be stored without encryption. |
| `Email__Provider` | `Smtp` | SMTP is the supported transport. |

## Built-in defaults

The API also reads these settings from its own defaults. The Compose file does not pass them.

| Setting | Default |
|---|---|
| Login and password-reset rate limit | 10 requests for each IP address and 10 for each account, in a 60-second window |
| Pwned Passwords check | On |
