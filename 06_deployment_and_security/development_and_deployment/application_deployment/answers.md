# Application Deployment — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What should be packaged for a reproducible application release?

**Answer**  
Package the built application artifact (or container image pinned by digest), locked dependency manifests, exact runtime version, schema migration scripts, and versioned model artifacts with checksums. Excluding environment-specific secrets keeps one immutable artifact promotable from staging to production. A common pitfall is installing unpinned packages at deploy time, causing "works in staging" drift.

## 2. How do development, staging and production configurations differ?

**Answer**  
Development prioritizes fast local iteration with relaxed logging, mock services, and local databases. Staging mirrors production topology, resource limits, and data schemas using anonymized data to catch integration bugs before release. Production enforces strict secrets, TLS, least-privilege IAM, structured logging, autoscaling, and real alerting; accidentally sharing production credentials or databases across environments is a critical pitfall.

## 3. What distinguishes a build-time setting from a runtime setting?

**Answer**  
Build-time settings are baked into the compiled bundle or container image during packaging, so changing them requires a rebuild (for example, Vite `VITE_*` variables in a React SPA). Runtime settings are injected when the process starts, letting the same artifact run across environments. Placing secrets in build-time frontend variables leaks them publicly inside JavaScript bundles.

## 4. How would you validate required secrets without printing them?

**Answer**  
Check for presence and basic format at application startup, failing fast with only the missing key names—never their values. Also strip secret fields from config dumps and exception locals so logs never capture credentials.

```python
import os
import sys

REQUIRED_ENV = ("DATABASE_URL", "JWT_SECRET", "R2_ACCESS_KEY_ID")
missing = [k for k in REQUIRED_ENV if not os.getenv(k, "").strip()]
if missing:
    print(f"Missing required config keys: {', '.join(missing)}", file=sys.stderr)
    sys.exit(1)
```

## 5. How would you deploy a React client and a Python service on separate domains?

**Answer**  
Host the static React build on a CDN (such as Vercel or Cloudflare Pages) and the Python API behind HTTPS on a container or PaaS host (such as Render), wiring them via an environment-configured API base URL. Configure an explicit CORS allowlist—never `*` with credentials—and ensure cookies use `SameSite`, `Secure`, and proper domain attributes.

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

## 6. What is the difference between liveness and readiness?

**Answer**  
Liveness reports whether the process itself is alive and not deadlocked; failing it triggers a container restart. Readiness reports whether the service can safely accept traffic right now—for example, database pool connected and ML model loaded into memory. Coupling readiness to restarts causes cascading crash loops whenever a downstream dependency hiccups briefly.

## 7. Which smoke tests would you run after deploying a model API?

**Answer**  
Hit health and readiness endpoints, verify the reported model version matches the release, and send a known fixture payload to confirm schema, latency, and expected prediction range—plus one malformed payload to confirm a clean `422` response.

```bash
set -euo pipefail
BASE_URL="https://api.example.com"

curl -sf "$BASE_URL/healthz" | grep -q '"status":"ok"'
curl -sf "$BASE_URL/readyz" | grep -q '"model_version":"v2.4.0"'
curl -sf -X POST "$BASE_URL/predict" \
  -H "Content-Type: application/json" \
  -d '{"features": [1.2, 3.4, 0.5]}' | grep -q '"score":'
test "$(curl -s -o /dev/null -w '%{http_code}' -X POST "$BASE_URL/predict" -H 'Content-Type: application/json' -d '{}')" -eq 422
```

## 8. How do you release a schema change that older clients can still use?

**Answer**  
Use the expand-and-contract pattern: first add new nullable columns or fields while keeping old ones intact so both old and new code work concurrently. Backfill existing rows, deploy readers/writers using the new schema, and only drop the deprecated column in a later release after confirming zero traffic depends on it. Renaming or dropping a column in one step breaks in-flight clients immediately.

## 9. How would you link a model artifact to its training code and API release?

**Answer**  
Stamp every model artifact with an immutable metadata manifest recording its Git commit SHA, dataset hash, hyperparameters, metrics, and artifact SHA-256 checksum, then reference that version in the API release tag and `/readyz` response.

```json
{
  "model_version": "churn-v2.4.0",
  "git_sha": "9f3c2a1b",
  "dataset_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "artifact_sha256": "7d865e959b2466918c9863afca942d0fb89d7c9ac0c99bafc3749504ded97730",
  "api_release": "2026.04.12-1",
  "trained_at": "2026-04-12T08:15:00Z"
}
```

## 10. When should a worker run separately from an API service?

**Answer**  
Move work to a separate queue-backed worker when tasks are slow (beyond a few hundred milliseconds), CPU- or memory-heavy, need retries, or must survive HTTP disconnects—such as PDF parsing, batch inference, or video encoding. Running them inline ties up API workers and triggers client timeouts. Keep fast, synchronous lookups inside the API to avoid unnecessary queue latency and operational complexity.

## 11. How would you plan a release with a small traffic rollout?

**Answer**  
Route a small canary slice (for example, 1%–5% of requests) to the new version while keeping the previous version live, comparing error rates, p95 latency, and business metrics side by side before promoting to 25%, 50%, and 100%. Define explicit bake windows and automatic rollback thresholds upfront. Using sticky routing prevents users from flickering between incompatible versions during the rollout.

## 12. How would you monitor error rates and response times after a deployment?

**Answer**  
Track RED metrics (Rate, Errors, Duration) sliced by endpoint and release version, alerting on 5xx ratio spikes and p95/p99 latency regressions relative to pre-deploy baselines. Pair dashboards with structured request logs carrying trace IDs and model versions so alerts jump straight to failing requests. Avoid relying solely on average latency, which masks severe tail-latency timeouts.

## 13. What would trigger a rollback?

**Answer**  
Trigger an immediate rollback on sustained 5xx error spikes, failing readiness checks, severe p95/p99 latency breaches, memory leaks approaching OOM limits, silent output regressions (such as constant predictions or NaN scores), or broken critical user flows like checkout or login. Set quantitative thresholds and an owner before deploying so the team acts decisively instead of debating during an outage.

## 14. How do you verify recovery when persistent data changed during a failed release?

**Answer**  
Reconcile schema compatibility and data integrity before restoring full traffic: inspect row counts, constraint checks, checksums, and audit logs for rows written while the bad release was live. Either run a tested compensating script to repair corrupted records or restore from a point-in-time backup into staging first, verifying invariants end to end so rolling back code does not silently leave corrupt state.
