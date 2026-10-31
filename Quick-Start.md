# Quick start

This page takes you from a clean host to a running instance.

## 1. Get the code

```bash
git clone https://github.com/dawidvanzyl/panorama-music.git
cd panorama-music
```

## 2. Create the keyring certificate

Follow [Data Protection key](Data-Protection-Key). You get a base64 string and a password. You need both in the next step.

## 3. Fill in the settings

```bash
cp .env.prod.example .env.prod
```

Edit `.env.prod`. Set every value marked `REQUIRED`. The meaning of each value is in [Configuration reference](Configuration-Reference).

## 4. Start the stack

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

On first start the API runs the database migrations and creates the `panorama_app` database role. It also creates the first admin account.

## 5. Check that it runs

```bash
curl http://127.0.0.1:3000/api/health
```

The answer is `200 OK`. The API listens on `127.0.0.1` only. Put a reverse proxy in front of it: [Reverse proxy and HTTPS](Reverse-Proxy-and-HTTPS).

## 6. Sign in

Open your public URL. Sign in with `Admin__Email` and `Admin__Password`. The app sends you to a password reset first. This is by design. The password in `.env.prod` is not kept.

## Next steps

- Set up [backups](Backups-and-Upgrades). Back up the certificate too.
- Read the [Security notes](Security-Notes).
