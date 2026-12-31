# Cloudflare R2 — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is object storage useful for in a document application?

**Answer**  
Object storage holds large, unstructured binary payloads—PDFs, scans, images, and model artifacts—outside the relational database with high durability and zero egress fees on R2. Keeping blobs out of Postgres shrinks backups, speeds queries, and scales storage independently of compute. It is a poor fit for small, frequently updated rows requiring ACID transactions or ad-hoc SQL joins.

## 2. How do buckets, keys and object metadata relate?

**Answer**  
A bucket is the top-level namespace for access control, lifecycle rules, and CORS configuration. Inside it, each object is uniquely identified by a string key (slashes like `tenants/t1/docs/id.pdf` merely mimic folders) and paired with key-value metadata such as `Content-Type`, `ETag`, size, and custom headers. Renaming a key requires copying to a new key and deleting the old one.

## 3. Why store a document in R2 and its searchable attributes in a database?

**Answer**  
R2 excels at cheap, durable streaming of immutable byte blobs, whereas a database excels at indexing, filtering, permissions, and transactional updates over structured fields like title, owner, tags, and upload status. Splitting responsibilities lets users search instantly without scanning objects, while downloads stream straight from R2. The tradeoff is maintaining consistency between the two systems during uploads and deletes.

## 4. How would you choose object keys that remain stable after renaming a file?

**Answer**  
Generate an opaque, immutable identifier (such as a UUID or ULID) scoped by tenant and document ID, storing the user-facing filename only in the database and setting it via `Content-Disposition` on download. That way, renaming a file updates one database column with zero object copies and avoids path-traversal or Unicode collision bugs.

```python
import uuid

def build_object_key(tenant_id: str, doc_id: str, ext: str = ".pdf") -> str:
    safe_ext = ext.lower() if ext.lower() in {".pdf", ".png", ".docx"} else ""
    version_id = uuid.uuid4().hex
    return f"tenants/{tenant_id}/docs/{doc_id}/{version_id}{safe_ext}"
```

## 5. How does a presigned request support a private upload?

**Answer**  
Your authenticated backend generates a short-lived, cryptographically signed `PUT` URL bound to one bucket, exact key, `Content-Type`, and expiry window, letting the browser upload straight to R2 without exposing API credentials or routing large bytes through your server.

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url=f"https://{ACCOUNT_ID}.r2.cloudflarestorage.com",
    aws_access_key_id=R2_ACCESS_KEY_ID,
    aws_secret_access_key=R2_SECRET_ACCESS_KEY,
    config=Config(signature_version="s3v4"),
    region_name="auto",
)

upload_url = s3.generate_presigned_url(
    "put_object",
    Params={"Bucket": "docs-private", "Key": key, "ContentType": "application/pdf"},
    ExpiresIn=300,
)
```

## 6. What checks belong before issuing a temporary download link?

**Answer**  
Authenticate the caller, verify tenant and resource-level authorization against the database (never trust a client-supplied object key), confirm the document status is active and not deleted or quarantined, and log the access event for auditing. Issue the shortest practical TTL (for example, 60–300 seconds) and set `ResponseContentDisposition` with a sanitized filename to prevent XSS or browser spoofing.

## 7. How would you restrict browser access to an upload endpoint?

**Answer**  
Protect the presign API endpoint with authentication, authorization, rate limiting, and allowlist validation on MIME type and file size. On the R2 bucket itself, configure a strict CORS policy permitting only your app origin and required methods/headers—remembering CORS is a browser guard, not a substitute for server-side auth.

```json
[
  {
    "AllowedOrigins": ["https://app.example.com"],
    "AllowedMethods": ["PUT", "GET"],
    "AllowedHeaders": ["Content-Type"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 600
  }
]
```

## 8. When would multipart upload be useful?

**Answer**  
Use multipart upload for large files (typically above 100 MB) or unreliable networks. Splitting the file into independently uploaded parts lets you parallelize transfers, retry only a single failed chunk instead of restarting from byte zero, and stream unknown-length payloads. Always pair multipart uploads with a lifecycle rule to abort incomplete uploads, otherwise orphaned parts quietly incur storage charges.

## 9. How would you recover if the object upload succeeds but metadata persistence fails?

**Answer**  
Use a two-phase upload state machine: insert a `pending` database record with the generated object key before issuing the presigned URL, then mark it `ready` after verifying the object exists with `head_object`. If the client never confirms or the commit fails, a periodic reconciliation job deletes orphaned `pending` objects past their TTL, and making finalization idempotent lets clients safely retry.

## 10. How would you ensure a processing worker receives the intended file version?

**Answer**  
Write each new upload to a unique, immutable key (including a version UUID) rather than overwriting in place, and enqueue the exact `{bucket, key, etag, sha256}` tuple in the job payload. The worker verifies the object's `ETag` or SHA-256 before processing and ignores stale jobs whose version ID no longer matches the database's current pointer.

## 11. What should happen to temporary objects after cancelled uploads?

**Answer**  
Place temporary or staging objects under a dedicated prefix (such as `tmp/`) and configure an R2 lifecycle rule to automatically expire objects after 24 hours and abort incomplete multipart uploads after a few hours. On explicit cancellation, call `delete_object` or `abort_multipart_upload` immediately as a fast path, while relying on the lifecycle rule as the durable safety net.

## 12. How would you verify that private documents cannot be downloaded across accounts?

**Answer**  
Write an automated integration test with two separate accounts (Tenant A and Tenant B) verifying that Tenant B receives `403`/`404` when requesting Tenant A's document ID, and that unsigned or tampered presigned URLs return `403` directly from R2. Also confirm no public bucket access (`r2.dev` or custom domain) is enabled for private buckets.

```python
def test_cross_tenant_download_blocked(client, tenant_a_doc, tenant_b_headers):
    resp = client.get(f"/api/docs/{tenant_a_doc.id}/download", headers=tenant_b_headers)
    assert resp.status_code in (403, 404)
```
