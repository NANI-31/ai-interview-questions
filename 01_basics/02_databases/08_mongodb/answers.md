# MongoDB — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What distinguishes BSON from JSON?

**Answer**  
JSON is a human-readable text format with limited types (strings, numbers, booleans, arrays, objects, null), whereas BSON (Binary JSON) is a length-prefixed binary encoding used internally by MongoDB. BSON adds rich types like `ObjectId`, `Date`, `Decimal128`, `BinData`, and `Int64`, and supports faster traversal without parsing full text.

## 2. How do collections, documents and fields relate?

**Answer**  
A MongoDB database contains collections (roughly analogous to relational tables), each collection holds flexible BSON documents (roughly rows), and each document consists of key-value fields (roughly columns). Unlike rigid tables, documents in the same collection can have different fields or nested subdocuments, though keeping schemas mostly consistent simplifies indexing and queries.

## 3. When would you choose embedding over referencing?

**Answer**  
Embed subdocuments when data is strictly owned by one parent, bounded in size, and almost always read together—such as shipping addresses on an order—to avoid extra lookups and gain single-document atomicity. Reference separate collections when entities are shared, queried independently, updated frequently, or could grow past the 16 MB document limit.

## 4. What changes if you replace find with findOne?

**Answer**  
`find()` returns a cursor you iterate lazily over zero or more matching documents, allowing chaining like `.sort()`, `.skip()`, and `.limit()`. `findOne()` executes immediately and returns a single document object (or `null` when nothing matches), which is cleaner for unique-key lookups but never signals whether multiple documents matched.

## 5. How would you explain the difference between insertOne and updateOne?

**Answer**  
`insertOne()` always creates a brand-new document and throws a duplicate-key error if its `_id` (or another unique index key) already exists. `updateOne()` searches for the first document matching a filter and modifies specified fields in place, doing nothing if no document matches unless `upsert: true` is set.

## 6. How do update operations and replacement operations differ?

**Answer**  
Update operations (using operators like `$set`, `$inc`, or `$push`) patch only the targeted fields and leave untouched fields and `_id` intact. Replacement operations (`replaceOne`) swap the entire document body (preserving only `_id`), so omitting an existing field silently deletes it—making accidental data loss a common pitfall.

## 7. What distinguishes projection from filtering?

**Answer**  
Filtering chooses *which documents* are returned using query predicates (like `{ status: "open" }`), whereas projection chooses *which fields* of each matched document are included or excluded (like `{ title: 1, _id: 0 }`). Combining both reduces network payload and unlocks covered queries when all projected fields reside inside the matching index.

## 8. When would you choose aggregation pipelines over application aggregation?

**Answer**  
Use aggregation pipelines when filtering, grouping, reshaping, or computing totals over large collections, because MongoDB pushes work close to the data, exploits indexes in early stages, and sends back only compact results. Application-side aggregation makes sense only for tiny datasets or complex custom logic that is awkward to express in pipeline operators.

## 9. What does an ObjectId represent?

**Answer**  
An `ObjectId` is MongoDB's default 12-byte unique identifier combining a 4-byte Unix timestamp (seconds), a 5-byte random value per process, and a 3-byte incrementing counter. It generates safely on clients without round-trips and carries a roughly chronological order, though it should not be relied on as an exact transaction timestamp across machines.

## 10. How do missing fields differ from explicit null values?

**Answer**  
A filter like `{ phone: null }` matches *both* documents where `phone` is explicitly `null` and documents where `phone` is absent entirely. To distinguish them, check `{ phone: { $type: "null" } }` for explicit nulls or `{ phone: { $exists: false } }` for missing fields—mixing them up frequently skews sparse data counts.

## 11. How do you query nested fields using dotted paths?

**Answer**  
Pass the dotted field path as a string key in the filter object so MongoDB matches individual nested properties regardless of sibling fields or key ordering (unlike matching an exact subdocument object, which is order- and completeness-sensitive).

```js
// Matches even if address has extra fields like zip or different key order
db.users.find({ "address.city": "Seattle", "address.country": "US" });
```

## 12. When must conditions match the same element of an array?

**Answer**  
Use `$elemMatch` whenever two or more predicates must hold on the *same* array element; plain dotted conditions allow element A to satisfy the first filter and element B to satisfy the second, producing false positives.

```js
// Wrong: matches if one item has sku "A1" and a DIFFERENT item has qty >= 5
db.orders.find({ "items.sku": "A1", "items.qty": { $gte: 5 } });

// Right: both conditions must hold on the same element
db.orders.find({ items: { $elemMatch: { sku: "A1", qty: { $gte: 5 } } } });
```

## 13. What does an upsert do when no document matches?

**Answer**  
With `{ upsert: true }`, MongoDB atomically inserts a new document combining the filter's equality conditions and the update specification (plus `$setOnInsert` fields for creation-only metadata) when no document matches. Without a unique index matching the filter, concurrent upserts can still race and insert duplicate documents.

```js
db.daily_stats.updateOne(
  { date: "2026-04-01", orgId: "acme" },
  { $inc: { views: 1 }, $setOnInsert: { createdAt: new Date() } },
  { upsert: true }
);
```

## 14. How would you append a tag only when it is absent?

**Answer**  
Use `$addToSet` instead of `$push` so MongoDB appends the element only if an exact duplicate is not already present in the array. Note that `$addToSet` checks exact equality (so casing differences like `"VIP"` vs `"vip"` count as distinct) and does not preserve ordering guarantees across future edits.

```js
db.tickets.updateOne(
  { _id: ticketId },
  { $addToSet: { tags: "urgent" } }
);
```

## 15. What does `$unwind` do to documents containing arrays?

**Answer**  
`$unwind` deconstructs an array field, emitting one output document per element with that field replaced by the element value. By default it drops documents where the array is missing, `null`, or empty—pass `preserveNullAndEmptyArrays: true` when those parent documents must survive the stage.

## 16. How would you group tickets by status and count them per organization?

**Answer**  
Use `$group` with a compound `_id` of `{ orgId: "$orgId", status: "$status" }` and sum `1` per document, optionally following with `$match` to filter organizations first so an index can narrow the scan.

```js
db.tickets.aggregate([
  { $match: { archived: { $ne: true } } },
  { $group: { _id: { orgId: "$orgId", status: "$status" }, count: { $sum: 1 } } },
  { $sort: { "_id.orgId": 1, "_id.status": 1 } }
]);
```

## 17. Where would you place `$match` in a pipeline and why?

**Answer**  
Place `$match` (and any supporting `$sort`) as early as possible—ideally as the very first stage—before `$project`, `$unwind`, or `$group`. Early filtering reduces the number of documents flowing through memory-heavy stages and allows MongoDB to use collection indexes directly, whereas placing it after reshaping disables those index optimizations.

## 18. When does a `$lookup` become expensive?

**Answer**  
`$lookup` slows down sharply when the foreign join field lacks an index (causing a collection scan per input document), when joining large unsharded collections across shards, or when matched arrays grow so large that joined documents approach the 16 MB BSON limit or spill to disk.

## 19. How would you enforce unique email addresses within each organization?

**Answer**  
Create a compound unique index on `{ orgId: 1, email: 1 }`, normalizing emails (e.g., lowercase/trimmed) or using a case-insensitive collation so `"Alice@x.com"` and `"alice@x.com"` collide cleanly. Add a partial filter expression if documents can legitimately omit `email` so missing values do not collide.

```js
db.users.createIndex(
  { orgId: 1, email: 1 },
  {
    unique: true,
    collation: { locale: "en", strength: 2 },
    partialFilterExpression: { email: { $type: "string" } }
  }
);
```

## 20. How would you atomically claim a ticket only if it is still pending?

**Answer**  
Combine the status check directly inside `findOneAndUpdate`'s filter so MongoDB checks and flips the document atomically under a single-document write lock. If another worker claims it first, the call returns `null` rather than overwriting their claim.

```js
const claimed = db.tickets.findOneAndUpdate(
  { _id: ticketId, status: "pending" },
  { $set: { status: "in_progress", assigneeId: workerId, claimedAt: new Date() } },
  { returnDocument: "after" }
);
```

## 21. When is a multi-document transaction necessary?

**Answer**  
Use a multi-document transaction only when an invariant must update multiple documents or collections atomically—such as debiting one account while crediting another. Because single-document writes are already atomic in MongoDB, prefer modeling tightly coupled invariants inside one document before paying the latency, lock, and retry overhead of multi-document transactions.

## 22. What would you do if a document's history array grew without a bound?

**Answer**  
Move history items into a separate append-only collection referencing the parent document ID (or use the bucket pattern grouping events by day/batch) and optionally retain only the latest N entries on the parent. Unbounded arrays eventually hit the 16 MB document limit and trigger expensive document reallocations and index rewrites.

## 23. How would you evolve a collection whose existing documents have different shapes?

**Answer**  
Use the schema-versioning pattern: add a `schemaVersion` field, write tolerant application readers that handle both old and new shapes (filling defaults for missing fields), dual-write or migrate new documents to the latest shape, and backfill legacy documents in throttled batches before tightening `$jsonSchema` validation.
