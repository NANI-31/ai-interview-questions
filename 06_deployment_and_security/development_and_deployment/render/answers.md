# Render — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does a web service need to start successfully on Render?

**Answer**  
A Render web service needs a valid build command that installs dependencies and compiles assets, a start command that stays running in the foreground binding to `0.0.0.0` on `$PORT`, required environment variables/secrets configured, and a health check endpoint that returns `2xx` within the startup timeout window. Missing `$PORT` binding or exiting immediately after launch fails the deploy.

## 2. How do build and start commands differ for a FastAPI service?

**Answer**  
The build command runs once during deployment to install dependencies, compile extensions, or verify artifacts—then exits cleanly. The start command launches the long-lived ASGI server serving live traffic on `0.0.0.0:$PORT`. Putting migrations or model downloads in the start command slows restarts and causes worker race conditions.

```yaml
# render.yaml
services:
  - type: web
    name: scoring-api
    runtime: python
    buildCommand: pip install --no-cache-dir -r requirements.txt
    startCommand: uvicorn app.main:app --host 0.0.0.0 --port $PORT --workers 2
    healthCheckPath: /healthz
```

## 3. Why must the server listen on the host and port expected by the platform?

**Answer**  
Render routes external HTTPS traffic through a reverse proxy to the container on the dynamically assigned `$PORT` environment variable. Binding to `127.0.0.1` restricts sockets to loopback inside the container, making the service unreachable from the proxy, and hardcoding port `8000` causes health checks and port scans to fail silently until the deploy times out.

## 4. Where should a deployed service obtain model paths and database credentials?

**Answer**  
Inject them through Render environment variables, secret files (mounted read-only at runtime), or environment groups shared across services—never hardcoded in source control or baked into Docker images. Keeping paths and credentials external lets you rotate secrets or swap model versions in staging versus production without modifying code.

## 5. How would you confirm the model artifact exists in the deployed build?

**Answer**  
Verify presence, non-zero size, and SHA-256 checksum during the build step so broken builds fail before swapping live traffic, and also assert artifact load inside the startup lifespan hook and expose `model_version` on `/readyz`.

```bash
pip install -r requirements.txt && python -c "
from pathlib import Path; import hashlib, sys
p = Path('models/model.joblib')
assert p.is_file() and p.stat().st_size > 0, f'Missing model: {p}'
print('model_sha256:', hashlib.sha256(p.read_bytes()).hexdigest())
"
```

## 6. What would you inspect if a healthy local API fails a deployment health check?

**Answer**  
Check that the server binds `0.0.0.0:$PORT` (not `localhost:8000`), verify the exact `healthCheckPath` returns HTTP `200` without auth redirects or trailing-slash `307` redirects, inspect startup logs for slow model loading exceeding the health-check timeout, and confirm required database/env vars are actually reachable from Render's network.

## 7. Why might the first prediction be slower than subsequent requests?

**Answer**  
Cold-start overhead: on the first request after deploy or wake-from-idle (on free tiers that spin down), the service may lazily load model weights, initialize thread pools/BLAS libraries, establish database connections, or warm CPU caches. Fix it by loading the model during app startup (FastAPI `lifespan`) and running a tiny warmup inference before marking the service ready.

## 8. How would you estimate memory needs for multiple workers loading one forest each?

**Answer**  
Multiply per-worker footprint by worker count plus runtime overhead and safety margin—Python refcounting triggers copy-on-write duplication, so fork does not share memory cleanly. With a 150 MB process, a 250 MB forest, and 3 workers, estimate `3 × (150 + 250) = 1.2 GB` plus ~30% peak headroom (≈1.6–2.0 GB). Always measure RSS under load before resizing.

## 9. What could happen to locally written files after redeployment?

**Answer**  
Render's container filesystem is ephemeral by default, so any files written locally—user uploads, SQLite databases, logs, or cached reports—are wiped on every redeploy, restart, or crash recovery. Store persistent data in a managed database (Render Postgres) or object storage (such as Cloudflare R2), or attach a Render Persistent Disk only for single-instance stateful needs.

## 10. How would you distinguish a startup crash from a failed request in service logs?

**Answer**  
Startup crashes happen during deploy/boot before the platform logs `Your service is live`, typically showing `ModuleNotFoundError`, missing env vars, port bind errors, or OOM kills during model loading, leaving the old deploy running. Failed requests occur **after** boot with HTTP access lines (`500`, `502`, `504`), request IDs, and per-request tracebacks while the process stays alive.

## 11. How would you verify the deployed model version after a release?

**Answer**  
Expose an unauthenticated (or token-gated) `/readyz` or `/version` endpoint returning the loaded `model_version`, artifact SHA-256 prefix, and Git commit SHA (`$RENDER_GIT_COMMIT`), then assert those exact values in a post-deploy smoke test.

```python
import os
from fastapi import FastAPI

app = FastAPI()

@app.get("/readyz")
def readyz():
    return {
        "status": "ready",
        "model_version": os.getenv("MODEL_VERSION", "unknown"),
        "git_commit": os.getenv("RENDER_GIT_COMMIT", "local")[:8],
    }
```

## 12. How would you roll back a scoring API without breaking its frontend?

**Answer**  
Use Render's instant rollback to the previous immutable deploy (or redeploy the prior model version env var), which only works safely if the API contract stayed backward-compatible—no removed fields, renamed keys, or incompatible enum values. Keep request/response schemas additive across releases so reverting the API never breaks clients already deployed on the frontend.
