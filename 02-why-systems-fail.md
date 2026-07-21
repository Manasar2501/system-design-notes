# Why Do Systems Fail? — A Beginner's Guide to System Design

> "System Design isn't about making systems that never fail. It's about designing systems that continue working **even when failures happen**."

---

# Introduction

One of the biggest misconceptions beginners have is that **failure means the entire application is down.**

That's not true.

A failure can be as small as:
- Login works, but payment fails.
- Search works, but recommendations don't.
- Images load, but videos don't.
- The application becomes very slow instead of completely unavailable.

In distributed systems, **every component can fail**, and your job as a System Designer is to **minimize the impact of those failures.**

---

# High-Level Architecture

```
                User
                  │
                  ▼
           Load Balancer
                  │
      ┌───────────┴───────────┐
      ▼                       ▼
 Application Server 1   Application Server 2
      │                       │
      └───────────┬───────────┘
                  ▼
             Redis Cache
                  │
                  ▼
             Database Cluster
                  │
                  ▼
              File Storage
```

Every layer is a potential point of failure.

---

# 1. Hardware Failure

Every server is a physical machine.

Eventually, hardware fails.

## Examples

- Hard disk crashes
- RAM becomes faulty
- CPU overheats
- Motherboard failure
- Power outage

## Impact

If only one server exists, the entire application becomes unavailable.

## Solutions

### Low-Level

- Take regular backups.
- Monitor hardware health.
- Replace failing components.

### High-Level

- Multiple application servers
- Multiple Availability Zones
- Multi-region deployment
- High Availability (HA)

---

# 2. Network Failure

Even healthy servers become unreachable when the network fails.

## Reasons

- Cable cut
- Router failure
- ISP outage
- DNS failure
- Packet loss

## Impact

Users cannot communicate with servers.

## Solutions

### Low-Level

- Retry failed requests
- Exponential backoff
- Connection timeout

### High-Level

- Multiple network paths
- Global Load Balancer
- CDN
- Multiple ISPs

---

# 3. Database Failure

Almost every application depends on a database.

If the database becomes unavailable, many application features stop working.

## Impact

- Login fails
- Orders fail
- Payments fail

## Solutions

### Low-Level

- Regular backups
- Restore procedures

### High-Level

- Primary-Replica replication
- Automatic failover
- Multi-region replication
- Database clustering

---

# 4. Traffic Spike

Sometimes the system receives much more traffic than expected.

Example:

- IPL ticket booking
- Product launches
- Black Friday sales

## Impact

- High latency
- Request timeout
- Server crash

## Solutions

### Vertical Scaling

Increase resources of a single server.

```
CPU ↑
RAM ↑
Storage ↑
```

Pros

- Easy

Cons

- Has limits
- Expensive

### Horizontal Scaling

Add more servers.

```
Load Balancer

      │
 ┌────┴────┐
 ▼         ▼
Server1  Server2
      ▼
Server3
```

Pros

- Better scalability
- Better fault tolerance

---

# 5. Single Point of Failure (SPOF) ⭐ (Very Important)

A Single Point of Failure is any component whose failure causes the entire system to stop working.

Example

```
Users

↓

One Server

↓

Database
```

If the server crashes,

Everything crashes.

## Solution

Never keep only one server.

```
Users

↓

Load Balancer

↓

Server A

Server B

Server C
```

If one server fails,

Others continue serving requests.

---

# 6. Software Bugs

Sometimes infrastructure is healthy.

The application still crashes because of bugs.

## Common Reasons

- Programming mistakes
- Memory leaks
- Infinite loops
- Deadlocks
- Null pointer exceptions
- Slow database queries

## Solutions

### Low-Level

- Unit Testing
- Integration Testing
- Code Review
- Logging
- Profiling
- Garbage Collection tuning

### Database Optimization

- Indexing
- Cache frequently accessed data
- Read Replicas
- Sharding
- Search Engines (ElasticSearch)

Before deploying query changes, always verify execution plans.

```
EXPLAIN ANALYZE
```

This helps detect

- Full table scans
- Poor indexes
- Expensive joins
- Duplicate scans

before production.

---

# 7. Cache Failure

Cache improves performance.

If cache becomes unavailable,

Every request goes directly to the database.

This may overload the database.

## Solutions

### Low-Level

- Retry
- Cache warming
- TTL (Time To Live)

### High-Level

Distributed Cache

Example

- Redis Cluster
- Memcached Cluster

---

# 8. Dependency Failure

Modern applications depend on many external services.

Examples

- Payment Gateway
- Email Service
- SMS Provider
- Third-party APIs

If one dependency fails,

Your application may also fail.

## Solutions

### Low-Level

- Retry
- Timeout
- Proper error handling

### High-Level

## Circuit Breaker Pattern

Instead of continuously calling a failing service,

The Circuit Breaker temporarily stops requests.

Benefits

- Prevents cascading failures
- Protects resources
- Allows the external service to recover

---

# 9. DDoS Attack

Distributed Denial of Service (DDoS)

Millions of fake requests flood the server.

Legitimate users cannot access the application.

## Solutions

- Rate Limiting
- CAPTCHA
- IP Blocking
- CDN
- Web Application Firewall (WAF)
- Cloud DDoS Protection

---

# 10. Human Mistakes

Sometimes engineers accidentally cause outages.

Examples

- Wrong deployment
- Incorrect configuration
- Deleting production database
- Misconfigured firewall
- Expired certificates

## Solutions

- Code Review
- CI/CD Pipelines
- Rollback Strategy
- Infrastructure as Code (IaC)
- Backup & Disaster Recovery
- Deployment Approval Process

---

# Summary Table

| Failure | Common Cause | Low-Level Solution | High-Level Solution |
|----------|--------------|-------------------|---------------------|
| Hardware | Physical damage | Backup | Multi-region, HA |
| Network | ISP, DNS, Router | Retry | Global Load Balancer |
| Database | DB crash | Backup | Replication, Failover |
| Traffic Spike | Too many users | Vertical Scaling | Horizontal Scaling |
| SPOF | Single server | Add backup | Redundancy |
| Software Bugs | Programming errors | Testing | CI/CD, Rollback |
| Cache | Cache down | TTL, Retry | Distributed Cache |
| Dependency | External API | Timeout | Circuit Breaker |
| DDoS | Fake traffic | Rate Limiting | WAF, CDN |
| Human Error | Wrong deployment | Review | Automation |

---

# Key Takeaways

A good System Designer always assumes failures are normal.

Follow these principles:

- Assume every component can fail.
- Avoid Single Points of Failure (SPOF).
- Detect failures quickly using monitoring, logging, and health checks.
- Recover automatically using failover, retries, and auto-scaling.
- Design for graceful degradation so that non-critical features fail without bringing down the entire application.

---

# What's Next?

Once you're comfortable with failure handling, continue learning:

1. Client-Server Architecture
2. Latency vs Throughput
3. CAP Theorem
4. Load Balancer
5. Caching
6. Database Replication
7. Database Sharding
8. Consistency Models
9. Message Queues (Kafka/RabbitMQ)
10. Microservices
11. CDN
12. Auto Scaling
13. Monitoring & Logging
14. Disaster Recovery
15. High Availability

---

## Final Thought

> "Failures are inevitable. Good system design isn't about preventing failures—it is about anticipating them, minimizing their impact, and recovering quickly."
