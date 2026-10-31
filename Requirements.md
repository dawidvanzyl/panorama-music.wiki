# Requirements

You need the following to run Panorama Music.

| Item | Why |
|---|---|
| Docker Engine with Compose v2 | The stack runs as two containers: PostgreSQL and the API. The API also serves the frontend. |
| A domain name and a reverse proxy | The API speaks plain HTTP. The proxy terminates HTTPS. See [Reverse proxy and HTTPS](Reverse-Proxy-and-HTTPS). |
| An SMTP relay | The API sends password-reset email through it. It must accept mail from the API container without sign-in. See [Email](Email). |
| A PFX certificate | It encrypts the Data Protection keyring. See [Data Protection key](Data-Protection-Key). |
| Outbound internet access | New passwords are checked against the Pwned Passwords API. See [Security notes](Security-Notes). |

If you do not use Docker Compose, see [Hosting](Hosting) for what any host must provide.
