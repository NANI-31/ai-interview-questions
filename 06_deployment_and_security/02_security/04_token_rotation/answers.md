# Token Rotation — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What changes during refresh-token rotation?

**Answer**  
Each time a client presents a valid refresh token, the authorization server **invalidates (marks used/revoked) the old refresh token** and mints both a fresh short-lived access token and a brand-new refresh token belonging to the same session family. Replaying a previously rotated token immediately signals theft and triggers automatic revocation of the entire session family.

## 2. How does replacing a refresh token differ from rotating a signing key?

**Answer**  
**Refresh-token rotation** replaces an individual user's credential on every refresh to limit theft lifetime and detect replay. **Signing-key rotation** replaces the server's cryptographic secret or keypair (e.g., RSA/ECDSA keys identified by `kid` in JWKS) on a scheduled cadence to limit exposure of all issued tokens simultaneously without forcing users to re-authenticate.

## 3. What information identifies tokens belonging to the same session?

**Answer**  
Assign every login session a unique `family_id` (or `session_id`) shared by every rotated refresh token derived from that original sign-in, alongside each token's unique `jti`, `user_id`, `tenant_id`, `device_id`/client metadata, `parent_jti`, and absolute session expiration. Storing only a SHA-256 hash of the refresh token protects the session table if leaked.

## 4. What should happen to the previous refresh token after a successful exchange?

**Answer**  
Mark the old token as `used` (or `rotated_at = now`) rather than hard-deleting it immediately. Keeping its hash and `family_id` briefly lets the server distinguish a completely bogus token from a **replayed already-used token**—critical for detecting theft and revoking the entire `family_id` immediately if the old credential ever reappears outside a brief grace window.

## 5. How do you make replacement atomic?

**Answer**  
Perform the check-and-consume step and new-token insert inside a single database transaction using an atomic conditional update (`UPDATE ... SET used_at = CURRENT_TIMESTAMP WHERE token_hash = ? AND used_at IS NULL AND revoked_at IS NULL`), verifying `rowcount == 1`. That guarantees two concurrent requests presenting the exact same refresh token can never both mint new tokens.

```python
import hashlib
import secrets
import sqlite3

def rotate_refresh_token(conn: sqlite3.Connection, raw_token: str) -> tuple[str, str]:
    old_hash = hashlib.sha256(raw_token.encode("utf-8")).hexdigest()
    new_raw = secrets.token_urlsafe(32)
    new_hash = hashlib.sha256(new_raw.encode("utf-8")).hexdigest()

    with conn:
        row = conn.execute(
            "SELECT family_id, user_id, tenant_id, used_at, revoked_at FROM refresh_tokens WHERE token_hash = ?",
            (old_hash,),
        ).fetchone()
        if row is None:
            raise ValueError("Invalid refresh token")
        family_id, user_id, tenant_id, used_at, revoked_at = row
        if revoked_at is not None or used_at is not None:
            # Token reuse detected: revoke the entire session family
            conn.execute("UPDATE refresh_tokens SET revoked_at = CURRENT_TIMESTAMP WHERE family_id = ?", (family_id,))
            raise PermissionError("Refresh token reuse detected; session revoked")
        cur = conn.execute(
            "UPDATE refresh_tokens SET used_at = CURRENT_TIMESTAMP WHERE token_hash = ? AND used_at IS NULL",
            (old_hash,),
        )
        if cur.rowcount != 1:
            raise PermissionError("Concurrent rotation conflict")
        conn.execute(
            "INSERT INTO refresh_tokens (token_hash, family_id, user_id, tenant_id) VALUES (?, ?, ?, ?)",
            (new_hash, family_id, user_id, tenant_id),
        )
    return new_raw, family_id
```

## 6. What happens when two browser tabs refresh at the same time?

**Answer**  
Without coordination, Tab A wins rotation and marks the old token `used`, while Tab B arrives milliseconds later—triggering a false-positive reuse alarm that logs the user out everywhere. Prevent this with client-side cross-tab locks (`navigator.locks` or BroadcastChannel) and a short server grace window (5–10s) scoped to the same `family_id`.

## 7. How would you handle a refresh response lost in transit?

**Answer**  
If the server rotates and commits the new token before a mobile connection drops, the client never receives it and retries with the old token. Support a short, bounded retry grace window (seconds) keyed by an idempotency key or `parent_jti` that safely re-delivers or replaces the minted token without firing false theft revocation—while still revoking the whole family if reuse occurs later.

## 8. What session state should be cleared on logout?

**Answer**  
Server-side, revoke the active refresh-token `family_id`, clear any associated server session record, and add the current access token's `jti` to a short-lived deny-list if instant cutoff is required. Client-side, clear `HttpOnly` refresh cookies (matching original path/domain/SameSite attributes), drop in-memory access tokens, and purge user- or tenant-specific browser caches.

## 9. How would you support signing out one device without ending every session?

**Answer**  
Give every login device its own independent `family_id` (storing non-sensitive metadata like `user_agent` summary, `created_at`, and `last_used_at`). Signing out one device revokes only *that* `family_id`'s refresh tokens, leaving sessions on the user's phone or laptop intact; a separate "sign out all devices" action revokes all families for `user_id` and bumps `token_version`.

## 10. How do absolute and idle session lifetimes interact?

**Answer**  
The **idle lifetime** (e.g., 7 days since last refresh) expires inactive sessions automatically and resets on rotation. The **absolute lifetime** (e.g., 30 days since original authentication) never extends on refresh, forcing periodic full re-authentication. Effective expiry is always `min(last_active + idle_ttl, login_time + absolute_ttl)`, preventing attackers from keeping stolen sessions alive indefinitely.

## 11. What should be recorded for a refresh event without storing the token itself?

**Answer**  
Log the `event_type` (`token.rotated` or `token.reuse_detected`), `family_id`, `user_id`, `tenant_id`, truncated `jti` or non-reversible hash prefix, `outcome`, `reason_code`, source IP, and UTC timestamp. Never log raw refresh tokens, access tokens, or full token hashes that could act as bearer secrets or lookup shortcuts during a log exposure.

## 12. How would you test that old session credentials stop working after revocation?

**Answer**  
Write an end-to-end test that logs in to obtain `(access_1, refresh_1)`, rotates to `(access_2, refresh_2)`, then revokes the session/family. Assert: (1) replaying `refresh_1` fails and triggers family revocation, (2) `refresh_2` also fails after family revocation, (3) any subsequent attempt to refresh returns `401`, and (4) `access_2` fails immediately if using a deny-list or after its short TTL otherwise.
