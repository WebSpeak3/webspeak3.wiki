# Running behind a Reverse Proxy

Browsers only allow microphone access on HTTPS pages (or `localhost`), so a public WebSpeak3 instance needs TLS. You can let the gateway do that itself (`TLS_CERT` / `TLS_KEY`), but usually it sits behind a reverse proxy that handles certificates.

## What the proxy has to pass through

Everything is served by the gateway on one port (default `8080`):

| Path | What |
|---|---|
| `/ws` | The **WebSocket** the browser talks to. Must be proxied as a WebSocket (`Upgrade` / `Connection` headers). This is the most common mistake: the page loads, but connecting never works. |
| `/api/*` | Optional endpoints (broadcast, Design Store, feedback). |
| `/healthz` | Returns `ok`, for health checks. |
| everything else | The web client itself. |

The gateway sends a keepalive every 20 seconds, so default proxy timeouts are fine. A single WebSocket message can be up to 34 MiB (file transfers), which none of the proxies below limit by default.

## `TRUST_PROXY` and the client IP

Behind a proxy, every connection comes from the proxy's address, so the per-IP limit (`MAX_CONNECTIONS_PER_IP`) would treat all users as one. With `TRUST_PROXY=1` the gateway uses the client IP the proxy reports instead: the `CF-Connecting-IP` header if present, otherwise the **first** address in `X-Forwarded-For`.

Only set it if the gateway can **only** be reached through the proxy (don't publish the gateway's port to the internet, or bind it to `127.0.0.1`). The proxy must also **overwrite** those headers instead of passing on what the browser sent, otherwise users can choose their own "IP". The examples below do that.

Also set `ALLOWED_ORIGINS` to your public address so other websites can't use your gateway.

## nginx

```nginx
server {
    listen 443 ssl;
    server_name voice.example.com;
    ssl_certificate     /etc/letsencrypt/live/voice.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/voice.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        # Overwrite, don't append - see TRUST_PROXY above.
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header CF-Connecting-IP "";
        proxy_read_timeout 1h;
    }
}
```

`$proxy_add_x_forwarded_for`, which many examples use, **appends** to what the browser sent; don't use it with `TRUST_PROXY=1`.

## Caddy

```caddy
voice.example.com {
    reverse_proxy 127.0.0.1:8080 {
        header_up -CF-Connecting-IP
    }
}
```

Caddy gets the certificate automatically, proxies WebSockets without extra settings, and replaces `X-Forwarded-For` with the real client IP by default.

## Traefik (Docker labels)

```yaml
services:
  webspeak3:
    image: moepchi/webspeak3:latest
    restart: unless-stopped
    environment:
      - TRUST_PROXY=1
      - ALLOWED_ORIGINS=https://voice.example.com
    labels:
      - traefik.enable=true
      - traefik.http.routers.webspeak3.rule=Host(`voice.example.com`)
      - traefik.http.routers.webspeak3.entrypoints=websecure
      - traefik.http.routers.webspeak3.tls.certresolver=letsencrypt
      - traefik.http.services.webspeak3.loadbalancer.server.port=8080
      - traefik.http.routers.webspeak3.middlewares=webspeak3-strip-cf
      - traefik.http.middlewares.webspeak3-strip-cf.headers.customrequestheaders.CF-Connecting-IP=
```

Traefik handles WebSockets automatically and, by default, ignores `X-Forwarded-For` from clients it doesn't trust.

## Cloudflare Tunnel

The repository's `docker-compose.yml` already includes a `cloudflared` service. Point the tunnel's public hostname at `http://webspeak3:8080`, put the token in `.env` as `CLOUDFLARE_TUNNEL_TOKEN`, and keep `TRUST_PROXY=1`. Cloudflare sets `CF-Connecting-IP` itself, and the gateway publishes no port, so nothing else can reach it.

## Client and gateway on different hosts

If the web client is hosted somewhere else (a static host or CDN) and only the gateway runs on your server:

- Build the client with `VITE_GATEWAY_URL=wss://gateway.example.com` (the `/ws` path is added automatically). It must be `wss://` if the page is HTTPS.
- Set `WEB_STATIC=0` on the gateway if it shouldn't serve the client too.
- Set `ALLOWED_ORIGINS` to the client's address, e.g. `https://client.example.com`.
- Features that rely on the gateway serving the page (runtime `DEFAULT_SERVER`, the `SERVER_PICKER` dropdown) don't apply then. Use the build-time variables instead; see [Configuration & Environment Variables](Configuration-and-Environment-Variables).

## Checking it works

- `https://voice.example.com/healthz` shows `ok`.
- The page loads and connecting to a server works. If the page loads but connecting hangs or fails right away, the `/ws` WebSocket isn't being passed through.
- The browser asks for microphone access. If it doesn't, the page isn't on HTTPS.
