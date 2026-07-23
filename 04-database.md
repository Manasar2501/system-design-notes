# 1. SQL vs NoSQL

## SQL

### Examples
- PostgreSQL
- MySQL
- Oracle

### Pros
- ACID transactions
- Strong consistency
- Supports joins
- Mature ecosystem
- Structured schema
- Can create retention policies

### Cons
- Harder horizontal scaling
- Fixed schema

### Use Cases
- Banking
- Orders
- Payments
- Inventory
- User Accounts

---

## NoSQL

### Types (key-value, Document, Wide Column, Graph)

#### Key-Value
Examples:
- Redis
- DynamoDB

Use Cases:
- Sessions
- Cache
- Feature Flags

---

#### Document
Examples:
- MongoDB
- CouchDB

Use Cases:
- User Profiles
- CMS
- Product Catalog

---

#### Wide Column(data is laid out on disk for fast key-based access at scale)
Examples:
- Cassandra
- ScyllaDB

Use Cases:
- Time Series
- IoT
- Logging
- Large-scale Writes

Cons:
- poor fit when the application needs lots of joins, , flexible filtering or complex transactions. 
---

#### Graph
Example:
- Neo4j

Use Cases:
- Social Networks
- Recommendation Systems
- Fraud Detection

---

# 2. CAP Theorem

Distributed systems cannot simultaneously guarantee:

- Consistency (C)
- Availability (A)
- Partition Tolerance (P) -> Partition - when a group of servers cannot communicate with another group due to a network failure.

Since network partitions are unavoidable, systems usually choose:

- **CP** → Consistency + Partition Tolerance
- **AP** → Availability + Partition Tolerance

Examples:

| Database | Preference |
|----------|------------|
| PostgreSQL (Single Node) | Strong Consistency |
| Cassandra | AP |
| MongoDB | CP-ish |
| Redis Cluster | Mostly AP |

Interview Question:

> What happens during a network partition?

> A network partition occurs when nodes in a distributed system cannot communicate due to a network failure. During the partition, the system cannot guarantee both consistency and availability simultaneously. According to the CAP theorem, it must choose one:
>- "CP systems reject or delay some requests to keep data consistent."
>- "AP systems continue serving requests but may return stale or conflicting data, resolving differences later through eventual consistency."
>The choice depends on the application's requirements—for example, banking systems prioritize consistency, while social media applications often prioritize availability.
---

# 3. ACID

- **Atomicity** → All or nothing
- **Consistency** → Database remains valid
- **Isolation** → Transactions don't interfere
- **Durability** → Data survives crashes

Use Cases:
- Banking
- Payments
- Orders

---

# 4. BASE

- Basically Available
- Soft State
- Eventual Consistency

Use Cases:
- Social Media
- Analytics
- Chat Systems
- Likes

---

# 5. Consistency Models

## Strong Consistency
Always read the latest value.

Example:
- Bank Balance

---

## Eventual Consistency
Eventually all replicas converge.

Example:
- Twitter Likes

---

## Read Your Writes

Users immediately see their own updates.

Example:
- Updating Profile

---

## Monotonic Reads

Reads never go backward.

---

## Causal Consistency

Maintains cause-effect ordering.

---

# 6. Database Scaling

## Vertical Scaling

Increase:
- CPU
- RAM
- Storage

Pros:
- Simple

Cons:
- Hardware limits

---

## Horizontal Scaling

Add more database servers.

Pros:
- Massive scalability

Cons:
- Operational complexity

---

# 7. Replication

## Primary-Replica

Writes:
```
Client → Primary
```

Reads:
```
Client → Replica
```

Pros:
- Read scaling

Cons:
- Replication lag

---

## Multi-Primary

Multiple writable nodes.

Challenge:
- Conflict Resolution

---

## Leaderless

Example:
- Cassandra

Writes go anywhere.

Uses:
- Quorum Reads/Writes

---

# 8. Sharding

Split data across multiple servers.

## Good Shard Keys

- Hash(UserID)
- UUID

## Bad Shard Keys

- Country
- Gender

Reason:
Hot partitions.

Interview Questions:
- How do you migrate shards?
- How do you rebalance shards?

---

# 9. Partitioning

## Horizontal Partitioning

Split rows.

Example:

Server A:
```
UserID 1 - 1M
```

Server B:
```
UserID 1M - 2M
```

---

## Vertical Partitioning

Split columns.

Example:
- User
- Profile
- Settings

---

# 10. Indexing

## B-Tree Index

Best for:
- Equality
- Range Queries
- Sorting

---

## Hash Index

Best for:
- Equality Lookups

---

## Composite Index

Example:

```
(first_name, last_name)
```

Works:

- first_name
- first_name + last_name

Not efficient:

- last_name only

Remember:

> Left Prefix Rule

---

## Covering Index

Entire query served from index.

No table lookup needed.

---

# 11. Query Optimization

Avoid:

- SELECT *
- N+1 Queries

Prefer:

- Pagination
- Indexed Columns
- EXPLAIN Plans

Pagination Types:

- Offset Pagination
- Cursor Pagination (Preferred at scale)

---

# 12. Transactions

## Single Database

Simple and reliable.

---

## Distributed Transactions

Patterns:

- Two Phase Commit (2PC)
- Saga Pattern
- Outbox Pattern

Know when **NOT** to use distributed transactions.

---

# 13. Locking

## Optimistic Locking

Uses:
- Version Column

Pros:
- High Throughput

Cons:
- Retry on conflict

---

## Pessimistic Locking

Locks rows before updates.

Pros:
- Prevents conflicts

Cons:
- Lower concurrency

---

# 14. Isolation Levels

| Level | Dirty Reads | Non-repeatable Reads | Phantom Reads |
|--------|-------------|----------------------|----------------|
| Read Uncommitted | ✅ | ✅ | ✅ |
| Read Committed | ❌ | ✅ | ✅ |
| Repeatable Read | ❌ | ❌ | ✅ |
| Serializable | ❌ | ❌ | ❌ |

---

# 15. Database Failures

## Primary Crash

Replica promoted to Primary.

---

## Split Brain

Two leaders exist simultaneously.

Prevent using:

- Raft
- Paxos

---

# 16. Read vs Write Heavy Systems

## Read Heavy

Use:

- Read Replicas
- Redis
- CDN

---

## Write Heavy

Use:

- Sharding
- Batch Writes
- LSM Tree Databases

Examples:
- Cassandra
- RocksDB

---

# 17. Hot Partitions

Problem:

One shard receives most traffic.

Solutions:

- Better Shard Key
- Hashing
- Virtual Nodes
- Random Suffix

---

# 18. Time Series Databases

Examples:

- TimescaleDB
- InfluxDB

Use Cases:

- Monitoring
- Metrics
- IoT
- Stock Prices

---

# 19. Full Text Search

Avoid:

```sql
LIKE '%keyword%'
```

Instead use:

- Elasticsearch
- OpenSearch
- Meilisearch

---

# 20. Cache vs Database

## Cache

Pros:
- Fast
- In-memory

Cons:
- Temporary
- Can lose data

Example:
- Redis

---

## Database

Pros:
- Persistent
- Source of Truth

---

# 21. Cache Patterns

## Cache Aside

```
App
 ↓
Cache
 ↓ (miss)
Database
```

Most common.

---

## Write Through

```
Write Cache
Write Database
```

---

## Write Back

```
Write Cache
↓
Database later
```

Fastest but risky.

---

# 22. Common Interview Trade-offs

| Requirement | Choose |
|------------|---------|
| Strong Consistency | SQL |
| Huge Write Throughput | Cassandra |
| Flexible Schema | MongoDB |
| Sessions | Redis |
| Search | Elasticsearch |
| Analytics | ClickHouse |
| Graph Relationships | Neo4j |
| Time Series | TimescaleDB |

---

# 23. Database Selection Cheat Sheet

| Scenario | Recommended Database |
|----------|-----------------------|
| Banking | PostgreSQL |
| Orders | PostgreSQL / MySQL |
| Product Catalog | MongoDB |
| Chat Messages | Cassandra |
| Sessions | Redis |
| Search | Elasticsearch |
| Analytics | ClickHouse |
| Metrics | TimescaleDB |
| Social Feed | Cassandra |
| Recommendations | Neo4j |

---

# 24. Interview Questions

- Why SQL over NoSQL?
- Why sharding instead of replication?
- What happens if the leader dies?
- How do you avoid hotspotting?
- How do you guarantee uniqueness?
- What if cache and database disagree?
- How do you migrate shards?
- Why eventual consistency?
- Which consistency level would you choose?
- Why composite indexes?
- Cursor vs Offset pagination?
- How does replication lag affect users?
- How do you handle distributed transactions?
- What happens during network partition?

---

# 25. Diagrams to Practice

Draw these frequently:

- Primary → Replica
- Sharded Database
- Read/Write Flow
- Cache + Database
- Load Balancer → Database
- Failover Process
- Replication
- Partitioning
- Quorum Reads/Writes
- Backup & Restore

---

# Weekly Revision Plan

## Monday
- SQL vs NoSQL
- ACID
- BASE
- CAP Theorem

---

## Tuesday
- Replication
- Sharding
- Partitioning

---

## Wednesday
- Indexing
- Query Optimization
- Transactions

---

## Thursday
- Isolation Levels
- Locking
- Consistency Models

---

## Friday
- Cache
- Database Selection
- Trade-offs

---

## Weekend

Pick one system design problem and justify every database decision.

Examples:

- URL Shortener
- Instagram
- WhatsApp
- Uber
- YouTube
- Twitter
- Netflix

---

# Golden Rule

> **System Design interviews are not about knowing every database.**

They are about answering:

- Why this database?
- Why not another one?
- What trade-offs am I accepting?
- What happens when the system scales?
- What happens during failures?

**Always explain your choices in terms of:**

- Scalability
- Consistency
- Availability
- Latency
- Throughput
- Operational Complexity
- Costs