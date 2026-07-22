# System Failures and Their Solutions

> Failure doesn't always mean the entire application is down. If any component fails, the whole system may become slow or unavailable.

## Main Reasons Systems Fail

### 1. Hardware Failure

**Examples**
- Hard disk crashes
- RAM becomes faulty
- CPU overheats
- Motherboard failure
- Power outage

**Solutions**
- Use backups.
- Use multiple servers across different data centers.

---

### 2. Network Failure

**Reasons**
- Cable cut
- Router failure
- ISP issue
- DNS issue
- Packet loss

**Solutions**
- Retry requests across different servers.
- Use a global load balancer.
- Maintain multiple network paths.

---

### 3. Database Failure

**Solutions**
- Database backups.
- Database replication / multi-region replication.

---

### 4. Traffic Spike

**Solutions**
- **Vertical Scaling:** Increase server resources (CPU, RAM, etc.).
- **Horizontal Scaling:** Add more servers.

---

### 5. Single Point of Failure (SPOF) *(Crucial)*

A system should never depend on a single server or component.

**Solution**
- Never keep only one server.
- Build redundancy for every critical component.

---

### 6. Software Bugs

**Reasons**
- Programming mistakes
- Memory leaks
- Slow database queries

**Solutions**
- Unit testing and integration testing
- Garbage Collection (GC) tuning
- Caching
- Read replicas
- Database sharding
- Search engines for optimized searching
- Analyze database queries before production using `EXPLAIN ANALYZE`, especially with large, duplicate, or dummy data.

---

### 7. Cache Failure

**Solutions**
- Cache warming
- Retry mechanism
- TTL (Time To Live)
- Distributed cache

---

### 8. Dependency Failure

**Reason**
- If one dependent service fails, other services relying on it may also fail.

**Solutions**
- Retry
- Timeout
- Proper error handling
- **Circuit Breaker Pattern:** Temporarily stops sending requests to a failing service to prevent cascading failures.

---

### 9. DDoS Attack

**Reason**
- Millions of fake requests overwhelm the server.

**Solutions**
- Rate limiting
- CAPTCHA
- IP blocking
- DDoS protection services
- CDN (Content Delivery Network)
- Web Application Firewall (WAF)

---

### 10. Human Mistakes

**Examples**
- Wrong deployment
- Accidental database deletion
- Bad configuration

**Solutions**
- Deployment automation
- Access control and approval workflows
- Database backups
- Configuration management and validation
- Rollback mechanisms

---

# Key Principles for Building Reliable Systems

- Assume every component can fail.
- Avoid single points of failure (SPOFs).
- Detect failures quickly using monitoring, logging, and health checks.
- Recover automatically using failover, retries, and auto-scaling.
- Design for graceful degradation so non-critical features can fail without bringing down the entire system.