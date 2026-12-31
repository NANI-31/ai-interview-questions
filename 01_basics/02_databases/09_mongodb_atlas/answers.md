# MongoDB Atlas — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does Atlas manage for a MongoDB application?

**Answer**  
MongoDB Atlas manages cloud provisioning, automated replica-set failover, rolling version upgrades, TLS encryption, automated backups with point-in-time recovery, monitoring alerts, and network peering/allowlists. That frees teams from running `mongod` administration manually, though you still own schema design, indexing, query efficiency, and least-privilege access rules.

## 2. How do a cluster, a database and a collection differ?

**Answer**  
A cluster is the physical/managed deployment (typically a replica set or sharded set of servers) providing compute, memory, and storage. Inside a cluster live logical databases that group namespaces and permissions, and inside each database live collections holding the actual BSON documents.

## 3. How does a database user differ from an Atlas project member?

**Answer**  
An Atlas project member logs into the Atlas control plane (UI/API) to manage clusters, backups, alerts, and IP allowlists. A database user authenticates directly over the MongoDB wire protocol (`mongodb+srv://...`) to read or write application data inside databases and collections; applications should use database users, never project credentials.

## 4. How would you grant an application access to only its required collections?

**Answer**  
Create a dedicated database user assigned a custom role listing exact collection-level privileges (for example, `find`, `insert`, `update`) rather than built-in `atlasAdmin` or `readWriteAnyDatabase`. Scope each microservice to its own user so credential leaks stay contained.

```json
{
  "roleName": "ticketsAppRole",
  "privileges": [
    {
      "resource": { "db": "support", "collection": "tickets" },
      "actions": ["find", "insert", "update"]
    }
  ],
  "roles": []
}
```

## 5. What configuration must a deployed service have to connect to a cluster?

**Answer**  
Store the `mongodb+srv://` connection string (with credentials) in a secrets manager or environment variable, specify a default database name and retryable writes (`retryWrites=true&w=majority`), ensure TLS is enabled, and allowlist the service's egress IPs or connect via private networking (VPC peering/PrivateLink).

```js
// Read URI from environment; never hardcode credentials in source control
const uri = process.env.MONGODB_URI;
const client = new MongoClient(uri, {
  serverSelectionTimeoutMS: 5000,
  maxPoolSize: 20,
});
```

## 6. How would you investigate a server selection timeout after deployment?

**Answer**  
Check Atlas Network Access first—missing egress IP allowlists or misconfigured VPC peering block connections silently until timeout. Next verify DNS SRV resolution, outbound firewall rules on port `27017`, TLS certificate trust inside minimal container images, and confirm the cluster is running and not paused.

## 7. Why might creating a client for every request exhaust connections?

**Answer**  
Each `MongoClient` initializes its own TCP connection pool, TLS handshakes, and background topology-monitoring threads. Instantiating one per HTTP request leaves sockets piling up faster than garbage collection closes them, hitting Atlas tier connection limits and adding handshake latency; always share one module-level client per process.

## 8. What effect can region selection have on API response time?

**Answer**  
Network round-trip latency adds up on every sequential database call—placing an API in `us-east-1` while Atlas sits in `eu-west-1` can inject 80–120 ms per query instead of 1–3 ms inside the same cloud and region. Co-locate application servers and primary cluster nodes in the same region and cloud provider whenever possible.

## 9. What would you monitor before increasing cluster capacity?

**Answer**  
Inspect CPU utilization, RAM/WiredTiger cache hit ratio, disk IOPS and queue depth, active connection counts, replication lag, and slow-query profiler logs (examining `docsExamined` vs `nReturned`). Scaling up hardware wastes money if the real bottleneck is a missing index, unbounded `$lookup`, or leaked client connections.

## 10. How would you investigate a sudden increase in query latency?

**Answer**  
Compare Atlas Performance Advisor and slow-query logs around the timestamp of the spike to isolate offending query shapes and execution stats (`COLLSCAN`, high `docsExamined`, lock waits). Correlate against recent deploys, traffic bursts, large batch jobs, index builds, primary elections, or throttling on shared/burstable tiers.

## 11. How would you separate production data from development experiments?

**Answer**  
Use separate Atlas projects (and separate clusters) for production versus staging/development rather than just different database names on one cluster. Separate projects isolate blast radius, backups, IP allowlists, billing, IAM permissions, and prevent heavy developer queries or test scripts from starving production memory and IOPS.

## 12. What should be verified after restoring a backup to a different cluster?

**Answer**  
Confirm document counts, critical collection indexes, unique constraints, and `$jsonSchema` validators match expectations, then run representative application queries against the latest expected timestamp (especially after point-in-time restores). Verify database users, network allowlists, and test an end-to-end read/write flow before switching production traffic or connection strings.
