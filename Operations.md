# Operations

## Health check

`GET /api/health` returns `200 OK` when the API runs. Use it for monitoring and for container or proxy health checks.

```bash
curl http://127.0.0.1:3000/api/health
```

## Logs

The API writes structured JSON logs to standard output. Read them with Docker:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod logs -f api
```

Set the level with `Serilog__MinimumLevel__Default`. The default is `Information`. Framework messages below `Warning` are hidden.

## Correlation ID

Every request gets a correlation ID.

- If the request has an `X-Correlation-ID` header, the API uses that value. Otherwise it makes a new one.
- The ID is on every log entry for the request.
- The API returns it in the `X-Correlation-ID` response header.
- Error responses include it as `correlationId` in the body.

When a user reports an error, ask for the `correlationId`. Search the logs for it.

## Restart behaviour

The Compose file sets `restart: unless-stopped` on both containers. They come back after a host reboot.

## Common problems

| Symptom | Likely cause |
|---|---|
| The API stops at startup and says the certificate is missing | `DataProtection__CertificateBase64` or `DataProtection__CertificatePassword` is empty or wrong. |
| The API cannot connect to the database | `POSTGRES_PASSWORD` changed after the first start. The database keeps the old password. |
| Everyone sees one IP address in the logs | The proxy does not set `X-Forwarded-For`, or the API runs without the proxy. |
| Links in messages point to the wrong place | `AppBaseUrl` is wrong. |
| Password-reset email does not arrive | The relay is not reachable or does not accept the mail. See [Email](Email). |
