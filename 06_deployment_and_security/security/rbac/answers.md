# RBAC — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How are users, roles and permissions related?

**Answer**  
RBAC introduces an indirection layer between identities and privileges: **users** are assigned one or more **roles** (e.g., `viewer`, `reviewer`, `admin`), and each role maps to a curated set of atomic **permissions** (`document:read`, `draft:approve`). Decoupling users from raw permissions makes onboarding, audits, and privilege revocations manageable without editing per-user ACLs.

## 2. How would you express read, review and administration rights in a permission matrix?

**Answer**  
Define a declarative, least-privilege mapping from role names to explicit `resource:action` permission sets—never scattered boolean flags or hierarchical string comparisons (`role >= "editor"`). Review the matrix alongside product owners so every role's blast radius is immediately auditable in code review and directly testable.

```python
ROLE_PERMISSIONS: dict[str, frozenset[str]] = {
    "viewer": frozenset({"document:read"}),
    "reviewer": frozenset({"document:read", "draft:comment", "draft:approve"}),
    "admin": frozenset({
        "document:read",
        "document:delete",
        "draft:comment",
        "draft:approve",
        "member:manage",
        "audit:read",
    }),
}
```

## 3. When is an ownership check needed in addition to a role?

**Answer**  
Pair RBAC with ownership checks (ABAC/ReBAC hybrid) whenever a role grants a capability only over a user's *own* items—such as editing personal drafts, deleting one's own API keys, or viewing private tickets. Checking only `has_permission("draft:edit")` without `draft.owner_id == user.user_id` allows horizontal privilege escalation (IDOR) across peers sharing the same role.

## 4. What should happen when a user has no assigned role?

**Answer**  
Fail closed under the deny-by-default principle: resolve effective permissions to an empty `frozenset()`, grant zero access to protected resources, and return HTTP `403 Forbidden` (or allow only explicitly public endpoints such as profile logout or onboarding invitation acceptance). Never fall back to a default `"viewer"` or `"member"` role when role lookup returns nothing.

## 5. How would you represent different roles for the same user in separate organizations?

**Answer**  
Store roles on a **membership join table** keyed by `(tenant_id, user_id)` rather than a global `users.role` column. That way the same account can be an `admin` in `org_a` and a read-only `viewer` in `org_b` with zero privilege bleed across tenants. Always resolve permissions using the active validated `tenant_id`.

```sql
CREATE TABLE memberships (
    tenant_id TEXT NOT NULL,
    user_id   TEXT NOT NULL,
    role      TEXT NOT NULL,
    status    TEXT NOT NULL DEFAULT 'active',
    PRIMARY KEY (tenant_id, user_id)
);
```

## 6. How would you prevent an administrator from approving their own sensitive request?

**Answer**  
Implement **Separation of Duties (SoD)** as an explicit policy invariant checked independently of role permissions: verify `request.requester_id != actor.user_id` before allowing approval actions like privilege elevations, refunds, or policy changes. Even a super-admin must obtain a second distinct approver, preventing unilateral fraud or accidental self-approval bypasses.

```python
def can_approve_request(actor_id: str, permissions: frozenset[str], requester_id: str) -> bool:
    if "request:approve" not in permissions:
        return False
    return actor_id != requester_id  # Separation of duties: no self-approval
```

## 7. How should the API respond to an unknown role?

**Answer**  
Treat an unrecognized role string (for example, after a typo, partial rollout, or legacy database row) as having zero permissions—deny access with `403 Forbidden` and emit a structured error alert for engineers. Avoid crashing silently into an allow branch or throwing unmonitored `KeyError` 500s that leak internal stack traces to callers.

## 8. How could cached permissions become stale after a role change?

**Answer**  
If roles or permissions are embedded inside long-lived JWTs or cached in Redis without invalidation, a demoted user keeps old privileges until TTL expiry—a critical revocation lag vulnerability. Mitigate with short cache/token TTLs, explicit event-driven invalidation on `membership.updated`, or a per-membership `authz_version` counter checked on sensitive mutations.

## 9. What problems arise from creating a new role for every exception?

**Answer**  
Role explosion (`finance_reviewer_apac_no_export_v2`) destroys RBAC's clarity and auditability, turning the matrix into brittle one-offs that nobody understands or dares remove. Handle genuine exceptions by decomposing coarse roles into clean atomic permissions, adding scoped resource attributes (team/folder ownership), or granting time-bounded direct permissions with mandatory expiration dates.

## 10. How would you add an export permission without changing unrelated access?

**Answer**  
Introduce a new atomic permission string—`document:export`—and explicitly assign it only to the roles authorized to export inside the central permission matrix, leaving `document:read` and all other permissions untouched. Guard export endpoints with `require_permission("document:export")` and add regression tests verifying existing read-only roles receive `403` on export while keeping read access.

## 11. How would you build a test matrix for roles, resources and actions?

**Answer**  
Create a parametrized table-driven test iterating every `(role, endpoint/action, ownership_case)` tuple against its expected HTTP status (`200` allowed, `403` denied, `401` anonymous, `404` cross-tenant). Driving tests directly from the specification matrix catches accidental over-permissioning, missing route guards, and regressions whenever a new role or endpoint is added.

## 12. What should an audit entry record when permissions change?

**Answer**  
Record an immutable event capturing `actor_id` (who changed it), `target_user_id`, `tenant_id`, `action` (`membership.role_updated`), `previous_role`/`previous_permissions`, `new_role`/`new_permissions`, `reason`/ticket ID, `request_id`, and UTC timestamp. Recording the exact before/after diff lets incident responders reconstruct who held elevated privileges at any historical moment during a breach investigation.
