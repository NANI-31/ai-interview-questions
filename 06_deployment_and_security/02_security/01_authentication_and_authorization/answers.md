# Authentication and Authorization — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does proving identity differ from deciding access?

**Answer**  
Authentication (AuthN) verifies *who* is making a request using credentials like passwords, passkeys, or signed tokens, establishing a trusted identity. Authorization (AuthZ) evaluates *what* that verified identity may do to a specific resource under current policy. Conflating the two—such as treating any signed-in user as trusted to edit records—creates immediate privilege-escalation vulnerabilities.

## 2. What is an authenticated session?

**Answer**  
An authenticated session is a bounded, revocable trust state linking subsequent requests to an earlier identity verification without re-prompting for credentials every time. It stores identity metadata, authentication strength/time, and expiration limits either server-side (opaque session ID in a cookie) or inside signed, short-lived tokens. Sessions must carry explicit idle and absolute lifetimes to limit stolen-credential windows.

## 3. How would you explain the difference between session cookies and bearer tokens?

**Answer**  
Session cookies store an opaque reference sent automatically by browsers on matching origins, making server-side revocation trivial but requiring `HttpOnly`, `Secure`, `SameSite`, and CSRF protections. Bearer tokens (like JWTs) are self-contained credentials passed explicitly in the `Authorization` header—ideal for APIs and mobile clients without CSRF exposure—but they cannot be revoked instantly without server-side deny-lists or short TTLs.

## 4. How do authentication failures and permission failures differ?

**Answer**  
Authentication failures return HTTP `401 Unauthorized` when credentials are missing, malformed, expired, or unverifiable—meaning the caller's identity is unknown or invalid. Permission failures return HTTP `403 Forbidden` when the caller *is* authenticated, yet policy forbids the action. Note one privacy exception: return `404 Not Found` for cross-tenant resource lookups to prevent confirming another tenant's resource IDs exist.

## 5. What distinguishes identity claims from resource permissions?

**Answer**  
Identity claims describe stable facts about the principal—such as `sub`, `email_verified`, or `auth_time`—asserted by the identity provider at sign-in. Resource permissions express dynamic rights over a target object (like `document:doc_42:write`) evaluated against current organizational membership, roles, and ownership. Embedding fine-grained permissions inside long-lived tokens causes stale access immediately after revocations or team transfers.

## 6. When does a valid role still need to be combined with a resource ownership check?

**Answer**  
Any multi-user or multi-tenant system where a role like `editor` or `viewer` grants capability over *one's own* or *one's team's* records requires pairing the role check with an ownership or tenant-membership check. Without it, a valid `editor` can exploit Broken Object Level Authorization (BOLA/IDOR) by swapping `doc_id` in the URL to modify another user's private document.

## 7. Why must an API check access even when a button is hidden?

**Answer**  
Hiding UI controls only improves usability; it provides zero security because attackers call backend APIs directly using `curl`, scripts, or modified browser clients. Every endpoint must enforce authentication, tenant isolation, and resource authorization independently on the server before querying or mutating state. Client-side role checks should merely mirror server policy to avoid confusing legitimate users.

## 8. How would you decide whether a signed-in user may read a specific document?

**Answer**  
Evaluate authorization centrally using three mandatory gates in order: verify the user belongs to the document's `tenant_id`, confirm their role or direct share grants `document:read`, and enforce ownership/visibility rules for drafts or restricted records. Deny by default whenever any lookup fails, the document is missing, or policy is ambiguous.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class UserContext:
    user_id: str
    tenant_id: str
    permissions: frozenset[str]

@dataclass(frozen=True)
class Document:
    doc_id: str
    tenant_id: str
    owner_id: str
    visibility: str  # "private" | "org"

def can_read_document(user: UserContext, doc: Document) -> bool:
    if user.tenant_id != doc.tenant_id:
        return False
    if "document:read_all" in user.permissions:
        return True
    if "document:read" not in user.permissions:
        return False
    return doc.visibility == "org" or doc.owner_id == user.user_id
```

## 9. When should a sensitive action require fresh authentication?

**Answer**  
Require step-up authentication (checking the token's `auth_time` or prompting for MFA/password) before irreversible or high-blast-radius actions: changing email or password, disabling MFA, issuing long-lived API keys, exporting bulk customer data, transferring billing ownership, or deleting an organization. This stops attackers from abusing an unattended unlocked session or a hijacked long-lived browser cookie.

## 10. How should a disabled account affect active sessions?

**Answer**  
Disabling an account must immediately revoke all server-side sessions and refresh tokens, increment a per-user `token_version` (or update a fast revocation cache) checked by API gateways, and block new sign-ins. Short access-token TTLs (5–15 minutes) limit residual exposure if an edge service validates JWTs statelessly without hitting the revocation store on every request.

## 11. Which parts of a user identity should be available to downstream services?

**Answer**  
Propagate the minimal trusted principal context: immutable `user_id`, active `tenant_id`, coarse roles or scopes, `session_id`/`jti` for revocation and audit correlation, and `auth_time` when step-up checks matter. Strip raw bearer credentials when invoking unrelated third-party services, and avoid forwarding mutable PII like emails or display names unless the downstream service genuinely requires them.

## 12. How would you centralize authorization checks across routes?

**Answer**  
Route every endpoint through reusable middleware, FastAPI dependencies, or a policy engine helper (like OPA/Cedar or a single `authorize(user, action, resource)` guard) rather than duplicating ad-hoc `if` statements inside handlers. Fail closed when a route forgets to declare a required policy—for instance, by denying access or failing a startup route-lint test automatically.

```python
from fastapi import Depends, HTTPException, status

def require_permission(permission: str):
    def dependency(user: UserContext = Depends(get_current_user)) -> UserContext:
        if permission not in user.permissions:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions",
            )
        return user
    return dependency
```

## 13. What should a service do if it cannot verify a user's permissions?

**Answer**  
Fail closed by immediately denying the request with HTTP `503 Service Unavailable` (for transient policy-store outages) or `403 Forbidden` (for missing/ambiguous policy data), never falling back to a cached "allow all" or default role. Emit a high-priority operational alert and structured audit log so teams can restore availability without silently opening an authorization bypass.

## 14. How would you test that an anonymous request and an unauthorized signed-in request are handled correctly?

**Answer**  
Write parametrized endpoint tests hitting every protected route across three identities: anonymous (no token → expect `401`), authenticated without the required permission or from another tenant (→ expect `403` or `404` for cross-tenant IDs), and authorized principal (→ expect `200`/`204`). Assert zero side effects occurred in the database for both denied cases.

```python
def test_document_access_matrix(client, make_token, seeded_doc):
    assert client.get(f"/docs/{seeded_doc.id}").status_code == 401

    wrong_role = make_token(user_id="u2", tenant_id=seeded_doc.tenant_id, perms=[])
    r_forbidden = client.get(f"/docs/{seeded_doc.id}", headers={"Authorization": f"Bearer {wrong_role}"})
    assert r_forbidden.status_code == 403

    other_tenant = make_token(user_id="u3", tenant_id="other_org", perms=["document:read_all"])
    r_tenant = client.get(f"/docs/{seeded_doc.id}", headers={"Authorization": f"Bearer {other_tenant}"})
    assert r_tenant.status_code in (403, 404)
```
