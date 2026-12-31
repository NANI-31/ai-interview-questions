# File Deduplication (SHA-256) — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does a SHA-256 digest represent in an upload workflow?

**Answer**  
A SHA-256 digest is a fixed 256-bit (64-hex-character) cryptographic fingerprint uniquely representing the exact byte sequence of an uploaded file. Because SHA-256 is collision-resistant, even a single flipped bit produces a completely different hash. In upload pipelines, it serves both as an integrity checksum (detecting corruption or tampering) and as a content-addressable deduplication key.

## 2. How does comparing file contents differ from comparing filenames?

**Answer**  
Filenames are user-controlled labels that easily collide across different files (two users uploading `report.pdf`) or differ across identical files (`final.pdf` vs. `final_v2.pdf`). Comparing SHA-256 content digests evaluates the actual underlying bytes, catching renamed duplicates reliably while preventing unrelated files sharing a filename from overwriting or erroneously merging with each other.

## 3. Why might visually identical PDFs have different digests?

**Answer**  
SHA-256 hashes raw bytes, not rendered pixels. Two visually identical PDFs frequently produce different digests due to embedded creation/modification timestamps, document IDs, producer software metadata, PDF object ordering, compression levels, or digital signature blocks. Deduplicating visually similar documents requires normalized text or perceptual page hashing—not raw byte digests—with explicit tradeoffs around false positives.

## 4. How would you calculate a digest for a large upload without buffering the whole file?

**Answer**  
Stream the upload sequentially in fixed-size chunks (for example, 64 KiB or 1 MiB) and feed each chunk into an incremental `hashlib.sha256()` instance, keeping memory usage constant at O(1). Reject uploads exceeding your max-byte limit mid-stream to prevent denial-of-service disk or memory exhaustion before finishing the hash.

```python
import hashlib
from typing import BinaryIO

def compute_sha256_stream(stream: BinaryIO, max_bytes: int, chunk_size: int = 65536) -> tuple[str, int]:
    hasher = hashlib.sha256()
    total = 0
    while chunk := stream.read(chunk_size):
        total += len(chunk)
        if total > max_bytes:
            raise ValueError(f"Upload exceeds limit of {max_bytes} bytes")
        hasher.update(chunk)
    return hasher.hexdigest(), total
```

## 5. How would you verify that different read chunk sizes produce the same result?

**Answer**  
Write a parameterized unit test streaming the same multi-kilobyte fixture through your hashing helper using odd and prime chunk sizes (such as `1`, `7`, `4096`, and `65536` bytes) plus full-buffer hashing. Assert every run returns the exact same 64-character hex digest and byte count, confirming no boundary slicing or encoding bugs exist.

```python
import hashlib
import io

def test_chunk_size_invariance():
    payload = b"dedup-test-" * 5000
    expected = hashlib.sha256(payload).hexdigest()
    for size in (1, 7, 1024, 65536):
        digest, count = compute_sha256_stream(io.BytesIO(payload), max_bytes=len(payload), chunk_size=size)
        assert digest == expected
        assert count == len(payload)
```

## 6. How would you scope duplicate detection to one organization?

**Answer**  
Include `tenant_id` in every deduplication uniqueness constraint—`UNIQUE (tenant_id, sha256)`—and namespace object storage keys per tenant (`tenants/{tenant_id}/blobs/{sha256}`). Global cross-tenant deduplication creates an existence oracle: an attacker can probe whether a rival organization already uploaded a confidential contract by checking whether their own upload finishes instantaneously or skips storage.

## 7. How would you decide whether a duplicate upload should create a new document reference?

**Answer**  
Usually yes: reuse the immutable stored blob bytes to save storage and skip redundant OCR, while creating a new logical document record preserving the user's filename, uploader, timestamp, folder, and ACLs. Skipping the logical record breaks user expectations when two teammates upload the same file under different project folders or retention policies.

## 8. What should happen when two identical uploads finish simultaneously?

**Answer**  
Make deduplication insertion atomic using a database `UNIQUE (tenant_id, sha256)` constraint or `INSERT ... ON CONFLICT DO NOTHING` combined with atomic object-store writes (write-once temp key promoted to final key). The losing request catches the conflict, discards its temporary upload blob, and links its new document metadata row to the winning blob record safely.

## 9. Why should an incomplete upload remain outside the deduplication index?

**Answer**  
Indexing a digest before the entire byte stream is verified and durably written causes subsequent uploads to match a truncated, corrupt, or nonexistent blob—silently losing data for every later user uploading the same file. Compute the digest over a temporary staging object, verify expected byte count, finalize storage, and only then insert into the index inside a transaction.

## 10. How would you handle a missing storage object for an existing digest?

**Answer**  
Perform a periodic or on-read existence/integrity check; if the database references a blob missing from object storage, treat the index entry as degraded rather than blindly returning success on duplicate uploads. Alert operations immediately, allow the incoming verified upload to heal (re-persist) the missing object at that content-addressed key, and log the recovery event.

## 11. When should the underlying file be removed if several document records reference it?

**Answer**  
Delete the physical blob only when zero live document records (including soft-deleted records still inside their legal retention or recovery window) reference `(tenant_id, sha256)`. Run garbage collection asynchronously with a grace period—re-checking the reference count inside a lock or conditional query—so an in-flight upload matching that digest cannot race with deletion and dangle.

```sql
DELETE FROM tenant_blobs b
WHERE b.tenant_id = :tenant_id
  AND b.sha256 = :sha256
  AND b.created_at < CURRENT_TIMESTAMP - INTERVAL '1 hour'
  AND NOT EXISTS (
      SELECT 1 FROM documents d
      WHERE d.tenant_id = b.tenant_id
        AND d.sha256 = b.sha256
        AND (d.deleted_at IS NULL OR d.retention_until > CURRENT_TIMESTAMP)
  );
```

## 12. How would you distinguish an unchanged file from a changed extraction configuration?

**Answer**  
Separate *blob identity* (`sha256` of raw uploaded bytes) from *processing artifact identity* (a composite hash of `blob_sha256`, parser/OCR version, chunking parameters, and model ID). That lets you avoid re-uploading or re-storing identical source files while reliably invalidating cached text extractions, embeddings, or chunks whenever your downstream extraction pipeline upgrades.
