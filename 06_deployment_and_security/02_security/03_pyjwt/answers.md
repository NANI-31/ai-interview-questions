# PyJWT — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does `jwt.encode` need to create a signed token?

**Answer**  
`jwt.encode` requires three core arguments: a JSON-serializable `payload` dictionary (claims like `sub`, `iss`, `aud`, `iat`, `exp`), a signing `key` (strong HMAC secret or private RSA/ECDSA key), and an explicit `algorithm` (e.g., `"HS256"` or `"RS256"`). Optionally pass `headers={"kid": "..."}` to support zero-downtime key rotation.

```python
from datetime import datetime, timedelta, timezone
import jwt

def mint_token(user_id: str, tenant_id: str, private_key: str, issuer: str, audience: str) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": user_id,
        "org_id": tenant_id,
        "iss": issuer,
        "aud": audience,
        "iat": now,
        "exp": now + timedelta(minutes=15),
    }
    return jwt.encode(payload, private_key, algorithm="RS256", headers={"kid": "key-2026-01"})
```

## 2. Which arguments would you supply to `jwt.decode` to validate issuer and audience?

**Answer**  
Pass explicit `algorithms` (never inferred from the token header), `issuer`, `audience`, and `options={"require": [...]}` so missing claims fail immediately rather than bypassing checks. Add a small `leeway` (typically 30 seconds) to tolerate minor distributed clock skew while rejecting expired or prematurely used tokens.

```python
import jwt

def decode_verified(token: str, public_key: str, issuer: str, audience: str) -> dict:
    return jwt.decode(
        token,
        public_key,
        algorithms=["RS256"],
        issuer=issuer,
        audience=audience,
        leeway=30,
        options={"require": ["exp", "iat", "iss", "aud", "sub", "org_id"]},
    )
```

## 3. How would you represent an expiration time using timezone-aware Python datetimes?

**Answer**  
Always construct timestamps with `datetime.now(timezone.utc)`—never naive `datetime.utcnow()` (deprecated and prone to local-timezone conversion bugs)—and add a `timedelta`. PyJWT automatically serializes timezone-aware `datetime` objects to UTC Unix epoch integer seconds for `exp`, `iat`, and `nbf`, ensuring consistent verification across servers in any timezone.

## 4. What is the difference between requiring a claim and validating it when present?

**Answer**  
Validating a claim *when present* checks its rule only if the key exists in the payload—meaning an attacker-supplied or misconfigured token missing `exp` or `aud` could silently slip through. Adding the claim name to `options={"require": ["exp", "iss", "aud", "sub"]}` forces PyJWT to raise `MissingRequiredClaimError` whenever that claim is omitted, closing fail-open gaps.

## 5. How would you require a nonempty subject and organization identifier?

**Answer**  
PyJWT's `options={"require": ["sub", "org_id"]}` guarantees the keys *exist*, not that their values are non-empty strings or free of whitespace. After `jwt.decode`, explicitly validate type and non-emptiness (e.g., `isinstance(val, str) and bool(val.strip())`), raising an authentication error if a token carries `""`, `null`, or non-string types.

```python
def require_nonempty_claim(claims: dict, name: str) -> str:
    value = claims.get(name)
    if not isinstance(value, str) or not value.strip():
        raise ValueError(f"Claim '{name}' must be a non-empty string")
    return value.strip()
```

## 6. How would you configure acceptable algorithms in a shared verifier?

**Answer**  
Centralize token verification in one shared module/class that reads an explicit pinned allow-list (such as `ALLOWED_ALGORITHMS = ("RS256",)`) from validated service config at startup, never exposing `algorithms` as a caller-controlled argument or reading `alg` from unverified headers. Reject `"none"` and mismatched symmetric/asymmetric algorithms during startup config validation itself.

## 7. How should a FastAPI dependency handle an expired signature?

**Answer**  
Catch `jwt.ExpiredSignatureError` specifically and raise HTTP `401 Unauthorized` with a `WWW-Authenticate: Bearer error="invalid_token", error_description="token_expired"` header and a safe generic message. Do not return `403` (the client should trigger refresh/re-login, not assume permanent permission denial), and never include the raw token or internal stack trace in the response body.

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
import jwt

bearer = HTTPBearer(auto_error=False)

def get_current_claims(creds: HTTPAuthorizationCredentials | None = Depends(bearer)) -> dict:
    if creds is None:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Missing token")
    try:
        return decode_verified(creds.credentials, PUBLIC_KEY, ISSUER, AUDIENCE)
    except jwt.ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token expired",
            headers={"WWW-Authenticate": 'Bearer error="invalid_token"'},
        )
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid token")
```

## 8. How would you distinguish a malformed token from a valid token lacking permissions?

**Answer**  
Failure during `jwt.decode` (`DecodeError`, `InvalidSignatureError`, `ExpiredSignatureError`, `InvalidAudienceError`) is an authentication failure → HTTP `401 Unauthorized`. Only *after* `jwt.decode` succeeds and yields a valid user context do authorization checks run; failing role, scope, or tenant checks then returns HTTP `403 Forbidden` (or `404` for cross-tenant resource probes).

## 9. How would you map validated claims to a typed user context?

**Answer**  
Construct an immutable frozen dataclass or strict Pydantic model right after `jwt.decode` validates signature and claims, coercing scopes/roles to `frozenset[str]` and rejecting missing or whitespace-only `sub`/`org_id`. Downstream handlers accept only this typed `UserContext`—never raw `dict` payloads—eliminating typos, unexpected types, and unverified dictionary lookups across the codebase.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class UserContext:
    user_id: str
    org_id: str
    roles: frozenset[str]

def claims_to_context(claims: dict) -> UserContext:
    return UserContext(
        user_id=require_nonempty_claim(claims, "sub"),
        org_id=require_nonempty_claim(claims, "org_id"),
        roles=frozenset(claims.get("roles", [])),
    )
```

## 10. What would you log when token validation fails?

**Answer**  
Log the specific exception class/reason code (`ExpiredSignatureError`, `InvalidAudienceError`, `InvalidSignatureError`), `request_id`, source IP or rate-limit key, and `kid` header if safely parseable. Strictly omit the raw JWT string, signing secret, and unverified payload contents—even on failures, a nearly-valid or pasted secret token must never leak into observability platforms.

## 11. How would you test expiration behavior without waiting for a real token to expire?

**Answer**  
Mint a test token with `exp` set in the past (e.g., `datetime.now(timezone.utc) - timedelta(seconds=60)`)—or freeze the clock in tests—and assert `jwt.decode` raises `ExpiredSignatureError`. Also test the boundary right inside `leeway` (succeeds) and just outside `leeway` (fails), avoiding fragile `time.sleep` calls that slow CI suites down.

```python
from datetime import datetime, timedelta, timezone
import jwt
import pytest

def test_expired_token_rejected():
    past = datetime.now(timezone.utc) - timedelta(seconds=120)
    token = jwt.encode(
        {"sub": "u1", "org_id": "o1", "iss": "auth", "aud": "api", "iat": past - timedelta(minutes=5), "exp": past},
        "test-secret-key-at-least-32-bytes!",
        algorithm="HS256",
    )
    with pytest.raises(jwt.ExpiredSignatureError):
        jwt.decode(
            token,
            "test-secret-key-at-least-32-bytes!",
            algorithms=["HS256"],
            issuer="auth",
            audience="api",
            leeway=30,
        )
```

## 12. How would you confirm that two services agree on the token claims they require?

**Answer**  
Share a single versioned token contract test or JSON Schema fixture between issuer and verifier services. In CI, have the issuer mint real sample tokens (valid, expired, wrong audience, missing claim) and run the verifier's actual decoder against them—catching mismatched `iss`, `aud`, claim names (e.g., `org_id` vs `tenant_id`), or algorithm drift before deployment.
