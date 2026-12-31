# JWT — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What information do the header, payload and signature of a signed JWT represent?

**Answer**  
A signed JWT (JWS) has three base64url-encoded segments separated by dots. The **header** declares token metadata such as signing algorithm (`alg`) and key ID (`kid`). The **payload** holds claims about the subject and token lifetime (`sub`, `iss`, `aud`, `exp`). The **signature** cryptographically authenticates the exact header and payload bytes against tampering.

## 2. How does decoding differ from verifying a JWT?

**Answer**  
Decoding merely base64url-decodes the header and payload so anyone can read them—no secret or public key is used and zero integrity is proved. Verifying checks the cryptographic signature against a trusted key and pinned algorithm *plus* standard claims (`exp`, `nbf`, `iss`, `aud`). Never trust decoded claims for routing, tenant lookup, or authorization before verification succeeds.

## 3. Why should sensitive data be kept out of a readable token payload?

**Answer**  
Standard signed JWTs (JWS) guarantee integrity, **not** confidentiality—anyone intercepting the token via browser DevTools, proxy logs, or referrer headers can base64-decode its payload instantly. Keep passwords, SSNs, API keys, internal secrets, and private PII out of JWT payloads. Store only minimal opaque identifiers (like `sub`, `tenant_id`, and `jti`), or use JWE encryption when payload secrecy is mandatory.

## 4. What roles do issuer, audience and subject play?

**Answer**  
`iss` (issuer) identifies which trusted authorization server minted the token. `aud` (audience) names the specific API or service intended to accept it—blocking cross-service token replay. `sub` (subject) uniquely identifies the user or workload principal within the issuer's namespace. A verifier must validate exact expected values for both `iss` and `aud` before reading `sub`.

## 5. How do expiration and not-before claims differ?

**Answer**  
`exp` (expiration time) sets the Unix timestamp at or after which a token must be rejected, bounding exposure if leaked. `nbf` (not before) sets the earliest timestamp when a token becomes valid—useful for pre-issuing scheduled credentials or staggering rollouts across distributed clocks. Both are mandatory enforcement gates when present, compared against UTC time.

## 6. What does an issued-at timestamp establish?

**Answer**  
`iat` (issued at) records the Unix timestamp when the authorization server minted the token. It helps enforce maximum token age policies (for example, rejecting tokens older than 15 minutes regardless of `exp`), detect clock anomalies between hosts, and compare against a user's `password_changed_at` or `revoked_after` timestamp to invalidate stale tokens issued before a security event.

## 7. What is a token identifier useful for?

**Answer**  
`jti` (JWT ID) gives each minted token a globally unique identifier (such as a UUIDv4). It powers single-use replay prevention for sensitive action tokens, selective revocation via a short-lived deny-list (storing only `jti` until `exp`), and audit-log correlation without ever logging the raw bearer credential. Without `jti`, identical claims issued in the same second are indistinguishable.

## 8. Why should a verifier use a configured list of accepted algorithms?

**Answer**  
Trusting the token header's untrusted `alg` field exposes critical forgery attacks: setting `"alg": "none"` bypasses signatures completely, while algorithm-confusion attacks switch `RS256` to `HS256` so the attacker signs forged tokens using the server's *public* RSA key as an HMAC secret. Always pin an explicit allow-list (e.g. `algorithms=["RS256"]` or `["HS256"]`) server-side.

```python
import jwt

def verify_access_token(token: str, public_key: str, issuer: str, audience: str) -> dict:
    return jwt.decode(
        token,
        public_key,
        algorithms=["RS256"],  # Never read alg from token header
        issuer=issuer,
        audience=audience,
        options={"require": ["exp", "iat", "iss", "aud", "sub"]},
        leeway=30,
    )
```

## 9. How would you handle a small clock difference between services?

**Answer**  
Configure NTP clock synchronization across all hosts and pass a narrow verification `leeway` (typically 15–60 seconds) for `exp`, `nbf`, and `iat` checks. Keeping leeway small prevents spurious `401` errors caused by sub-minute drift between auth servers and API nodes without meaningfully extending stolen-token replay windows. Never disable time checks or set multi-minute leeway.

## 10. What should happen when a valid token belongs to a different application?

**Answer**  
Reject it immediately with HTTP `401 Unauthorized` due to an audience (`aud`) mismatch and log a structured failure event (without the raw token). Even if signed by the same identity provider, accepting a token minted for another app enables confused-deputy attacks where a low-privilege service replays a user's token against a higher-privilege API.

## 11. How would you distinguish token validity from current organization membership?

**Answer**  
Cryptographic token validity only proves the identity provider attested to those claims at `iat`. Current organization membership, active account status, and role assignments live in your authoritative database or fast permission store. For sensitive or multi-tenant routes, check active membership live (or via a short-TTL cache invalidated on membership events) instead of blindly trusting a stale `tenant_id` claim.

## 12. Why might a user still have an active token after logout?

**Answer**  
Because signed JWTs are self-contained and verified statelessly, clearing the client cookie or local storage does not stop a previously copied bearer token from verifying until its `exp` passes. To support true logout, combine short access-token TTLs (5–15 min) with immediate server-side refresh-token revocation—and add a `jti` deny-list or `token_version` check when instant cutoff is required.

## 13. How do access and refresh tokens differ in purpose?

**Answer**  
Access tokens are short-lived credentials (minutes) attached to every API request to prove identity and scopes with minimal revocation overhead. Refresh tokens are long-lived, opaque or strictly scoped credentials (days/weeks) sent *only* to the token endpoint to mint new access tokens—allowing silent re-authentication, centralized rotation, and instant session revocation without exposing long-lived secrets on every API call.

## 14. What tradeoffs come with short access-token lifetimes?

**Answer**  
Shorter lifetimes (5–15 minutes) sharply shrink the blast radius of leaked tokens and ensure role or membership revocations take effect quickly without heavy deny-list lookups. The tradeoff is increased refresh-endpoint traffic, slight latency spikes during concurrent refreshes, and potential failures during brief identity-provider outages—mitigated by proactive background refresh and refresh-token rotation.

## 15. How would you verify key rotation without interrupting existing sessions?

**Answer**  
Publish both old and new public keys in a JWKS endpoint under distinct `kid` values before switching the signer. Run smoke checks verifying that old-key tokens still validate during overlap, new-key tokens validate immediately, and retiring the old key after `max_token_ttl + leeway` rejects old signatures cleanly.
