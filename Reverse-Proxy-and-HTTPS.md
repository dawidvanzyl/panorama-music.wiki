# Reverse proxy and HTTPS

The API speaks plain HTTP. A reverse proxy must terminate HTTPS in front of it.

## The rule: exactly one proxy

The API trusts one forwarded hop. It reads the client IP address from the last `X-Forwarded-For` entry and the scheme from `X-Forwarded-Proto`. It uses the IP address for logs and rate limits.

- Run exactly one reverse proxy between the internet and the API.
- Do not publish the API port to the internet. The Compose file binds it to `127.0.0.1` for this reason.
- If you add a second proxy or a CDN in front of the first, the client IP address in the logs and rate limits becomes wrong, or an attacker can fake it. Change the trust setting in the code before you do this.

## Caddy

Caddy gets a certificate for you and sets the forwarded headers.

```
music.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

## nginx

```nginx
server {
    listen 443 ssl;
    server_name music.example.com;

    # ssl_certificate and ssl_certificate_key go here

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Proxy in a container

A proxy in another container cannot reach `127.0.0.1` on the host. In that case put the proxy on the same Docker network as the API and point it at `api:3000`. Keep the published port on `127.0.0.1` or remove it.

## After you set it up

- Set `AppBaseUrl` to the public `https://` URL.
- Test `https://your-domain/api/health`.
