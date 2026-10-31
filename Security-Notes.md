# Security notes

## Design

- **Invite-only.** There is no public sign-up. An admin creates users, and each user registers with an invite link.
- **Seeded admin.** The first admin is created from `Admin__Email` and `Admin__Password`. In Production, the first sign-in is denied normal access and goes to the password reset. The password in your settings cannot stay valid.
- **Restricted database role.** The API runs as `panorama_app`. It can only add and read audit records, never change or delete them. See [Database](Database).
- **Encrypted keyring.** The Data Protection keyring is encrypted with your certificate. See [Data Protection key](Data-Protection-Key).
- **Rate limits.** Login, refresh and password-reset requests are limited per IP address and per account. The default is 10 in 60 seconds.
- **Common-password check.** New passwords are checked against the Pwned Passwords service. Only a partial hash leaves your host. The host needs outbound internet access for this.
- **Sessions.** A session ends after `JWT__AbsoluteSessionLifetimeDays` days, even if the user keeps refreshing.

## Your responsibilities

- Use HTTPS. Do not expose the API port directly. See [Reverse proxy and HTTPS](Reverse-Proxy-and-HTTPS).
- Keep `.env.prod` out of version control and limit who can read it. The file `.gitignore` already excludes it.
- Use strong, unique values for `JWT__Secret`, `POSTGRES_PASSWORD` and `POSTGRES_APP_PASSWORD`.
- Keep a safe copy of the certificate. See [Backups and upgrades](Backups-and-Upgrades).
- Keep the host, Docker and the images up to date.

## Standards

The project follows its own security standards, based on OWASP ASVS. See [`docs/security-standards.md`](https://github.com/dawidvanzyl/panorama-music/blob/master/docs/security-standards.md).

