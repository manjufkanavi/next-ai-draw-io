# IaCGenie self-host runbook (T1)

Self-hosted `next-ai-draw-io` as the IaCGenie diagram-generation sidecar, pointed
at the local **Splash** inference server (OpenAI-compatible).

## Stack

| Piece | Value |
|---|---|
| Image | `iacgenie-diagrammer:t1` (built from this repo's `Dockerfile`) |
| Container | `iacgenie_diagramger`, host port **6002** → container 3000 |
| Model | `unsloth/Qwen4-35B-A3B-MLX-4bit` via Splash (`http://127.0.0.1:8000/v1` on the host) |
| Fallback proxy | `iacgenie_splash_proxy` (`nginx:alpine`, `deploy/splash-proxy/nginx.conf`) |

## Environment

`.env.iacgenie.example` is the template (copy to `.env`, no trailing inline comments —
`docker run --env-file` keeps them in the value):

```
AI_PROVIDER=custom
AI_MODEL=unsloth/Qwen4-35B-A3B-MLX-4bit
CUSTOM_API_KEY=local-n…key
CUSTOM_BASE_URL=http://splash-proxy:8000/v1
```

Keep `./data` fresh/empty: admin-panel settings (`data/settings.json`) override env vars.

`CUSTOM_API_KEY` must be **ASCII**: it is sent as `Authorization: Bearer <key>`, and Node
rejects HTTP header values containing non-Latin1 characters (`Cannot convert argument to a
ByteString…`). Any ASCII placeholder works — Splash ignores the key.

## Build & run

```bash
docker build -t iacgenie-diagrammer:t1 .
docker compose -f deploy/docker-compose.iacgenie.yml up -d
```

Or without compose:

```bash
docker run -d --name iacgenie_diagramger -p 6002:3000 \
  --env-file .env -v "$(pwd)/data:/app/data" iacgenie-diagrammer:t1
```

Note: the Docker prebuild downloads `draw.war` (~50 MB) and needs internet. If the
build machine cannot reach GitHub releases, follow `docs/en/offline-deployment.md`
(pre-place `public/drawio` + a `.version` stamp file; the download is then skipped).

## Splash Host-header quirk

Splash rejects requests whose `Host` header is not on its allowlist (it 403s
`host.docker.internal:8000`), and this app cannot inject a custom `Host` header on
the custom provider. Verify which Host values Splash accepts from inside the container:

```bash
for H in "host.docker.internal:8000" "localhost:8000" "127.0.0.1:8000"; do
  docker exec iacgenie_diagramger sh -c \
    "wget -S -qO- --header='Host: $H' http://host.docker.internal:8000/v1/models 2>&1 | head -3"
done
```

Result on the T1 machine (verified):

```
Host: host.docker.internal:8000  ->  HTTP/1.1 403 Forbidden   (rejected)
Host: localhost:8000             ->  HTTP/1.1 200 OK
Host: 127.0.0.1:8000             ->  HTTP/1.1 200 OK
```

So the fallback was taken: the `splash-proxy` nginx sidecar (in
`deploy/docker-compose.iacgenie.yml`) rewrites `Host` to `127.0.0.1:8000` (a value
Splash accepts) and `CUSTOM_BASE_URL` points at `http://splash-proxy:8000/v1`.
Both containers share the compose network so `splash-proxy` resolves by DNS.
Do not restart or reconfigure Splash itself.

## Smoke tests

```bash
# 1. App up (307 → /en is the locale redirect; 200 after following it)
curl -sIL http://localhost:6002/ | grep HTTP

# 2. Model connectivity (tool-call ping through the app)
curl -s -X POST http://localhost:6002/api/validate-model \
  -H 'Content-Type: application/json' \
  -d '{"provider":"custom","apiKey":"***","baseUrl":"http://splash-proxy:8000/v1","modelId":"unsloth/Qwen4-35B-A3B-MLX-4bit"}'
# expect {"valid":true,...}

# 3. End-to-end: open http://localhost:6002, prompt e.g.
#    "Create a flowchart: Start -> Process -> End", expect draw.io canvas shapes.
```
