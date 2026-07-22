# Load Balancing in System Design

## What is Load Balancing?

A **Load Balancer (LB)** is a component that distributes incoming client requests across multiple servers to ensure that no single server becomes overloaded.

Instead of clients directly connecting to a server, they send requests to the **load balancer**, which forwards the request to one of the available backend servers.

```
                Client Requests
                      │
                      ▼
              +----------------+
              |  Load Balancer |
              +----------------+
                │     │      │
          ┌─────┘     │      └─────┐
          ▼           ▼            ▼
      Server 1    Server 2     Server 3
```

---

# Why Do We Need a Load Balancer?

Without a load balancer:

- One server may receive all requests.
- Server overload can cause slow response times.
- If the server crashes, the entire application becomes unavailable.

With a load balancer:

- Requests are distributed evenly.
- Better performance.
- High availability.
- Fault tolerance.
- Easy horizontal scaling.

---

# Benefits

- High Availability
- Fault Tolerance
- Scalability
- Better Resource Utilization
- Reduced Response Time
- Zero Downtime Deployments

---

# Types of Load Balancers

## 1. Layer 4 Load Balancer (Transport Layer)

- works at layer 4
- fetches IP Address from and port from TCP and UDP headers but not content
- It doesn't inspect HTTP data.

Protocols used:
- Layer 4 DR(Direct Routing) mode -  directly sending request packets to the selected servers(modifies the destination MAC address of incoming requests)
- Layer 4 NAT(Network Address Translation) mode
- Layer 4 SNAT(Source Network Address Translation) mode - acts as a full proxy.All traffic, both inbound and outbound, flows through the load balancer.


Examples:
- AWS Network Load Balancer (NLB)
- HAProxy (TCP mode)

---

## 2. Layer 7 Load Balancer (Application Layer)

Works using HTTP/HTTPS information.

Can route requests based on:

- URL path
- HTTP headers
- Cookies
- Hostname
- Query parameters

Example:

```
example.com/api/*  → API Servers

example.com/images/* → Image Servers
```

Examples:

- Nginx
- AWS Application Load Balancer (ALB)
- Traefik

---

# Layer 4 vs Layer 7 Load Balancing

| **Feature** | **Layer 4 Load Balancing (Transport Layer)** | **Layer 7 Load Balancing (Application Layer)** |
|--------------|----------------------------------------------|------------------------------------------------|
| **Operating Level** | Works at the **Transport Layer (Layer 4)** of the OSI model. Routes traffic based on **IP addresses, port numbers, and TCP/UDP protocols**. Similar to a traffic cop directing vehicles based on lanes and signs. | Works at the **Application Layer (Layer 7)** of the OSI model. Inspects **HTTP headers, URLs, cookies, hostnames, and request content**. Similar to a smart assistant reading the destination on every package before routing it. |
| **Decision Making** | Makes fast routing decisions using simple metrics such as **IP address, port number, active connections, or server availability**. | Makes intelligent routing decisions by analyzing **URLs, HTTP headers, cookies, query parameters, hostnames, and request content**. This provides more flexibility but takes slightly longer. |
| **Performance** | Very fast because it does not inspect application data. Best suited for **high-volume TCP/UDP traffic**. | Slightly slower because it inspects application-level data. The additional processing enables advanced routing and control. |
| **Cost** | Generally less expensive due to simpler processing and lower resource requirements. | More expensive because of advanced processing, content inspection, and additional features. |
| **Additional Features** | Primarily provides basic load balancing with limited additional capabilities. | Supports advanced features such as **SSL termination, content caching, URL-based routing, security filtering (WAF), authentication, request rewriting, and application health checks**. |
| **Best Use Cases** | Ideal for **databases, gaming servers, VoIP, TCP/UDP applications, and high-performance network traffic** where content inspection is unnecessary. | Ideal for **web applications, REST APIs, microservices, e-commerce websites, and applications requiring intelligent request routing** based on user data or content. |

---

## Quick Comparison

| **Layer 4** | **Layer 7** |
|--------------|-------------|
| Operates on TCP/UDP | Operates on HTTP/HTTPS |
| Routes using IP and Port | Routes using URL, Headers, Cookies, Hostname |
| Very Fast | Slightly Slower |
| Lower Cost | Higher Cost |
| Basic Routing | Intelligent Routing |
| Best for Network Traffic | Best for Web Applications |
```

# Load Balancing Algorithms

## 1. Round Robin

Requests are distributed one after another.

```
Request 1 → Server A

Request 2 → Server B

Request 3 → Server C

Request 4 → Server A
```

Best for:
- Servers with equal capacity.

Pros:
- Simple
- Even distribution

Cons:
- Doesn't consider server load.

---

## 2. Weighted Round Robin

Servers with higher capacity receive more requests.

Example:

```
Server A (Weight 5)

Server B (Weight 3)

Server C (Weight 2)
```

Distribution:

```
A A A A A
B B B
C C
```

Best for:
- Servers with different hardware capacities.

---

## 3. Least Connections

The request goes to the server with the fewest active connections.

Example:

```
Server A → 40 connections

Server B → 10 connections

Next request → Server B
```

Best for:
- Long-running requests
- Chat applications
- Streaming

---

## 4. Least Response Time

Chooses the server responding the fastest.

Example:

```
Server A → 200 ms

Server B → 40 ms

Next request → Server B
```

Best for:
- Dynamic workloads.

---

## 5. IP Hash

Ensures that each client consistently connects to the same server unless a server becomes unavailables

```
hash(Client IP) % Number of Servers
```

Best for:
- Session persistence
- User-specific caching

---

## 6. Random

Chooses a random server.

Simple but not commonly used in production.

---

# Health Checks

A load balancer continuously checks whether backend servers are healthy.

Example:

```
Every 10 seconds

GET /health

Server returns:

200 OK
```

If a server fails:

```
Server X ❌

↓

Load Balancer removes it from rotation.
```

Once it becomes healthy again:

```
Server X ✅

↓

Added back automatically.
```

s---

# Active-Active vs Active-Passive

## Active-Active

```
           Load Balancer
          /      |      \
         ▼       ▼       ▼
    Server1  Server2  Server3
```

- All servers handle traffic.
- Better resource utilization.
- Higher throughput.

---

## Active-Passive

```
Primary Server (Active)

↓

Backup Server (Standby)
```

- Backup only serves traffic if the primary fails.
- Simpler failover.
- Some resources remain idle.

---

# Hardware vs Software Load Balancer

| Hardware | Software |
|-----------|----------|
| Expensive | Low cost |
| Dedicated appliance | Runs on standard servers |
| Very high performance | Highly flexible |
| Hard to scale | Easy to scale |
| Vendor-specific | Open source options available |

Software Examples:
- Nginx
- HAProxy
- Envoy
- Traefik

---

# Cloud Load Balancers

Popular managed services:

- AWS Elastic Load Balancer (ALB, NLB)
- Google Cloud Load Balancer
- Azure Load Balancer
- Cloudflare Load Balancing

Benefits:

- Automatic scaling
- Built-in health checks
- SSL termination
- DDoS protection
- High availability

---

# Common Interview Questions

### Why not send traffic directly to servers?

- Prevents server overload.
- Improves availability.
- Enables scaling and failover.

---

### Can a Load Balancer Fail?

Yes. A load balancer itself can become a **Single Point of Failure (SPOF)**.

Solution:
- Deploy multiple load balancers.
- Use DNS failover.
- Use cloud-managed load balancers with built-in redundancy.

---

### Difference Between Reverse Proxy and Load Balancer

| Reverse Proxy | Load Balancer |
|----------------|---------------|
| Sits between clients and servers | Distributes requests across servers |
| Can cache responses | Primarily balances traffic |
| Handles SSL termination | Handles traffic distribution |
| Can also perform load balancing | Focuses on efficient request routing |

> **Note:** Modern reverse proxies like **Nginx** and **HAProxy** can function as both reverse proxies and load balancers.

---

# Best Practices

- Never rely on a single load balancer.
- Enable health checks.
- Use Layer 7 load balancing for web applications.
- Use Layer 4 load balancing for high-performance TCP/UDP traffic.
- Prefer stateless application servers.
- Store sessions in Redis or a database instead of server memory.
- Monitor request latency, throughput, and server health.
- Use auto-scaling along with load balancing for handling traffic spikes.

---

# Summary

A **Load Balancer** is a critical component in distributed systems that improves **performance, scalability, availability, and fault tolerance** by intelligently distributing client requests across multiple backend servers. Combined with health checks, auto-scaling, and redundancy, it helps build highly reliable and resilient applications.