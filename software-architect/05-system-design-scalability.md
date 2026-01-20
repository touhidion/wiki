# System Design & Scalability

## Overview
Designing systems that can handle growth in users, data, and traffic while maintaining performance and reliability.

---

## 1. Scalability Fundamentals

### Vertical vs Horizontal Scaling

```
Vertical Scaling (Scale Up):
Server: 4 CPU, 8GB RAM
    ↓
Server: 16 CPU, 64GB RAM

Pros: Simple, no code changes
Cons: Hardware limits, single point of failure, expensive

Horizontal Scaling (Scale Out):
[Server]
    ↓
[Server] [Server] [Server]

Pros: No limits, fault tolerant, cost-effective
Cons: Complexity, data consistency challenges
```

### When to Use Each
```
Vertical:
✓ Database servers (to a point)
✓ Legacy applications
✓ Quick fixes
✓ Simpler operations

Horizontal:
✓ Stateless services
✓ Web servers
✓ Microservices
✓ Long-term growth
```

---

## 2. Load Balancing

### Concept
> Distribute incoming traffic across multiple servers

### Load Balancer Types
```
Layer 4 (Transport):
- Works at TCP/UDP level
- Fast, simple
- IP + Port based routing

Layer 7 (Application):
- Works at HTTP level
- Content-based routing
- SSL termination
- Header inspection
```

### Algorithms

#### Round Robin
```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A (cycle repeats)

Simple, but doesn't consider load
```

#### Least Connections
```
Server A: 10 active connections
Server B: 5 active connections  ← Route here
Server C: 15 active connections

Routes to server with fewest connections
```

#### IP Hash
```
hash(client_ip) % server_count = server_index

Same client → Same server
Good for session affinity
```

#### Weighted Round Robin
```
Server A (weight=3): Gets 3 requests
Server B (weight=1): Gets 1 request
Server C (weight=2): Gets 2 requests

Based on server capacity
```

### Architecture
```
        Internet
           ↓
    ┌──────────────┐
    │Load Balancer │
    │  (Primary)   │
    └──────┬───────┘
           │
    ┌──────┴───────┬───────────┬──────────┐
    ↓              ↓           ↓          ↓
[Server 1]    [Server 2]  [Server 3]  [Server N]

Health Checks:
- Load balancer pings servers every X seconds
- Removes unhealthy servers from pool
- Auto-recovers when server is healthy
```

---

## 3. Caching Strategies

### Cache Hierarchy
```
Browser Cache (Client)
    ↓ miss
CDN Cache
    ↓ miss
Application Cache (Redis/Memcached)
    ↓ miss
Database Cache
    ↓ miss
Database Disk
```

### Caching Patterns

#### Cache-Aside (Lazy Loading)
```
1. App checks cache
2. If miss → Read from DB
3. Write to cache
4. Return data

Read:
App → Cache → (miss) → DB → Cache → App

Write:
App → DB → Invalidate/Update Cache

Pros: Only cache what's needed
Cons: First request slow (cache miss)
```

#### Write-Through
```
1. Write to cache
2. Cache writes to DB
3. Return success

Write: App → Cache → DB (synchronous)
Read: App → Cache

Pros: Cache always consistent
Cons: Write latency (two writes)
```

#### Write-Behind (Write-Back)
```
1. Write to cache
2. Return immediately
3. Cache asynchronously writes to DB

Write: App → Cache → Return
       Cache → DB (async)

Pros: Fast writes
Cons: Risk of data loss, complexity
```

#### Read-Through
```
Cache sits between app and DB
Cache automatically loads missing data

Read: App → Cache (handles DB read) → App

Pros: Transparent caching
Cons: Initial miss penalty
```

### Cache Invalidation
```
Three Hard Things in Computer Science:
1. Naming things
2. Cache invalidation  ← This one!
3. Off-by-one errors

Strategies:
- TTL (Time to Live): Expire after X seconds
- Event-based: Invalidate on data change
- Write-through: Update cache with DB
- LRU (Least Recently Used): Evict old entries
```

### Example: User Profile
```java
@Cacheable(value = "users", key = "#userId")
public User getUserProfile(String userId) {
    return userRepository.findById(userId);
}

@CacheEvict(value = "users", key = "#user.id")
public void updateUser(User user) {
    userRepository.save(user);
}

First call: DB hit → cached
Subsequent calls: Cache hit (fast!)
Update: Cache invalidated
```

---

## 4. Database Scaling

### Read Replicas
```
        Master (Write)
           ↓
    ┌──────┴──────┬──────────┐
    ↓             ↓          ↓
Replica 1    Replica 2   Replica 3
(Read)        (Read)      (Read)

All writes → Master
Reads → Replicas (load balanced)

Benefits:
+ Scale read capacity
+ Geographic distribution
+ Failover option

Challenges:
- Replication lag
- Eventual consistency
```

### Sharding (Horizontal Partitioning)
```
User Data Sharding by User ID:

Shard 1: Users 1-1000
Shard 2: Users 1001-2000
Shard 3: Users 2001-3000

Sharding Strategies:

1. Range-based:
   user_id < 1000 → Shard 1
   user_id < 2000 → Shard 2

2. Hash-based:
   hash(user_id) % shard_count
   
3. Geographic:
   US users → US Shard
   EU users → EU Shard
```

**Challenges:**
```
1. Rebalancing: Adding new shards
2. Hot spots: Uneven distribution
3. Cross-shard queries: Complex
4. Transactions: Across shards difficult
```

### Partitioning vs Sharding
```
Partitioning: Split table in same DB
- Horizontal: By rows (sharding)
- Vertical: By columns

Sharding: Split across different databases
```

### Indexing Strategy
```
B-Tree Index:
         [50]
      /       \
  [25]         [75]
 /   \        /    \
[10] [30]  [60]  [90]

SELECT * FROM users WHERE id = 60
→ O(log n) lookups

When to Index:
✓ Frequent WHERE/JOIN columns
✓ Foreign keys
✓ Sort columns (ORDER BY)

When NOT to Index:
✗ Small tables
✗ Frequently updated columns
✗ Low cardinality columns
```

---

## 5. Content Delivery Network (CDN)

### How CDN Works
```
User in Tokyo requests www.example.com/image.jpg

Without CDN:
Tokyo → US Server (300ms latency)

With CDN:
Tokyo → Tokyo CDN Edge (5ms latency)
If miss → Origin Server → Cache at edge

Components:
- Origin Server: Original content
- Edge Servers: Distributed caches
- POP (Point of Presence): Edge locations
```

### CDN Benefits
```
1. Reduced Latency: Content closer to users
2. Reduced Load: Origin server offloaded
3. DDoS Protection: Distributed network
4. Better Performance: Optimized delivery
```

### What to Cache
```
✓ Static assets (images, CSS, JS)
✓ Videos, audio files
✓ Downloaded files (PDFs, ZIPs)
✓ API responses (with TTL)

✗ User-specific data (without auth)
✗ Rapidly changing content
✗ Personalized pages
```

---

## 6. Rate Limiting & Throttling

### Purpose
```
Protect system from:
- Overload
- Abuse
- DDoS attacks
- Costly API calls

Ensure:
- Fair usage
- Predictable performance
```

### Algorithms

#### Token Bucket
```
Bucket: Holds tokens
Rate: Tokens added per second
Capacity: Max tokens

Request arrives:
- If token available → Process + remove token
- If no token → Reject (429 Too Many Requests)

Example:
Bucket size: 10
Refill rate: 1/second
Burst: Can use 10 immediately, then 1/second
```

#### Leaky Bucket
```
Requests enter bucket
Process at constant rate
If bucket full → Reject

Like water leaking from bucket at constant rate
Smooths traffic spikes
```

#### Fixed Window
```
Time: 00:00:00 - 00:01:00 → 100 requests allowed
Time: 00:01:00 - 00:02:00 → 100 requests allowed

Simple but edge case:
99 requests at 00:00:59
100 requests at 00:01:01
→ 199 requests in 2 seconds
```

#### Sliding Window
```
Rolling window (e.g., last 60 seconds)
More accurate than fixed window
More complex to implement
```

### Implementation
```java
@RateLimit(requests = 100, per = "minute")
@GetMapping("/api/data")
public Response getData() {
    // API logic
}

Response Headers:
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1640000000
```

---

## 7. High Availability & Fault Tolerance

### Availability Metrics
```
Uptime SLA:
99%     → 3.65 days downtime/year
99.9%   → 8.76 hours/year
99.99%  → 52.56 minutes/year
99.999% → 5.26 minutes/year ("five nines")

Formula:
Availability = (Total Time - Downtime) / Total Time
```

### Redundancy
```
Active-Active:
[LB] → [Server A] ← Users
    → [Server B] ← Users
Both serving traffic

Active-Passive:
[LB] → [Server A] ← Users
    → [Server B] (standby)
B activates if A fails

N+1 Redundancy:
Need N servers, have N+1
Extra server for failover
```

### Health Checks
```
Load Balancer Health Check:
Every 5 seconds:
  GET /health → 200 OK?
  
If 3 consecutive failures:
  Mark server unhealthy
  Stop routing traffic
  
If recovery detected:
  Mark healthy
  Resume traffic

Health Check Endpoint:
/health:
  Check:
  ✓ Database connection
  ✓ Cache connection
  ✓ Disk space
  ✓ CPU/Memory
  Return: 200 OK or 503 Service Unavailable
```

### Disaster Recovery
```
RTO (Recovery Time Objective):
How long to recover service?
Example: 4 hours

RPO (Recovery Point Objective):
How much data loss acceptable?
Example: 1 hour of data

Strategies:
1. Backup and Restore (Slow, cheap)
2. Pilot Light (Core systems ready)
3. Warm Standby (Scaled down replica)
4. Multi-Site Active-Active (No downtime, expensive)
```

---

## 8. Circuit Breaker Pattern

### Concept
> Prevent cascading failures by failing fast

### States
```
Closed (Normal):
  Requests pass through
  Count failures
  
  ↓ (threshold exceeded)
  
Open (Failing):
  Requests fail immediately
  No calls to service
  Wait timeout period
  
  ↓ (timeout elapsed)
  
Half-Open (Testing):
  Allow limited requests
  Test if service recovered
  
  Success → Closed
  Failure → Open
```

### Example
```java
@CircuitBreaker(
    failureThreshold = 5,
    successThreshold = 2,
    timeout = 10000 // 10 seconds
)
public User getUser(String id) {
    return externalService.fetchUser(id);
}

Scenario:
1. 5 failures → Circuit opens
2. Wait 10 seconds
3. Try 1 request → Half-open
4. If success, try another → Success → Close
5. If failure → Back to open
```

### Benefits
```
+ Prevent resource exhaustion
+ Fail fast (better UX)
+ Give failing service time to recover
+ Prevent cascading failures
+ Monitor system health
```

---

## 9. Distributed Systems Concepts

### CAP Theorem
```
Can only achieve 2 of 3:

C - Consistency: All nodes see same data
A - Availability: System always responds
P - Partition Tolerance: Works despite network issues

Real-world: Network partitions happen
Choose: CP or AP

CP (Consistency + Partition):
- Bank transactions
- Inventory systems
Example: MongoDB, HBase

AP (Availability + Partition):
- Social media feeds
- DNS
Example: Cassandra, DynamoDB
```

### ACID vs BASE

#### ACID (Traditional Databases)
```
Atomicity: All or nothing
Consistency: Valid state always
Isolation: Concurrent transactions don't interfere
Durability: Committed data persists

Use: Banking, financial systems
```

#### BASE (Distributed Systems)
```
Basically Available: System available
Soft state: State may change without input
Eventually consistent: Given time, becomes consistent

Use: Large-scale distributed systems
```

### Consistency Models
```
Strong Consistency:
  Read always returns latest write
  Example: Relational DB

Eventual Consistency:
  Given time, all replicas converge
  Example: DNS, Cassandra

Causal Consistency:
  Cause-effect order preserved
  Example: Social media comments

Read-Your-Writes:
  User sees own updates immediately
```

---

## 10. Real-World Example: Design Twitter

### Requirements
```
Functional:
- Post tweets (280 chars)
- Follow users
- View timeline (feed)
- 300M active users
- 100M tweets/day

Non-Functional:
- Low latency (< 200ms)
- High availability (99.99%)
- Eventually consistent
```

### Architecture
```
            [CDN]
              ↓
        [Load Balancer]
              ↓
    ┌─────────┴──────────┐
    ↓                    ↓
[API Servers]      [API Servers]
    ↓                    ↓
[Redis Cache]      [Redis Cache]
    ↓                    ↓
    └─────────┬──────────┘
              ↓
    [Database Cluster]
        (Sharded)
```

### Timeline Generation

**Pull Model (On-Read):**
```
User opens app:
1. Fetch list of following (100 users)
2. Get recent tweets from each
3. Merge and sort by time
4. Return top 50

Pros: Simple, less storage
Cons: Slow for popular users
```

**Push Model (Fanout on Write):**
```
User posts tweet:
1. Write to own timeline
2. Get list of followers (1M followers)
3. Write to each follower's timeline

User opens app:
1. Read pre-computed timeline

Pros: Fast reads
Cons: Expensive for celebrities, more storage
```

**Hybrid Approach:**
```
Regular users: Push (fanout)
Celebrities (>1M followers): Pull

User timeline:
1. Get pre-computed timeline (push)
2. Merge with celebrity tweets (pull)
3. Return sorted
```

### Sharding Strategy
```
Users: Hash(user_id) % shards
Tweets: Hash(tweet_id) % shards
Timelines: Hash(user_id) % shards

Benefits:
- Even distribution
- Independent scaling
- Fault isolation
```

### Caching
```
Cache:
- User profiles (99% hit rate)
- Timelines (80% hit rate)
- Popular tweets (90% hit rate)

TTL:
- User profile: 5 minutes
- Timeline: 30 seconds
- Tweet: No expiry (immutable)
```

---

## 11. Scalability Checklist

### Before Scaling
```
1. Measure:
   - Response times
   - Throughput
   - Resource usage
   
2. Identify Bottlenecks:
   - Slow queries
   - CPU-bound operations
   - Memory leaks
   - Network latency
   
3. Optimize:
   - Add indexes
   - Cache frequently accessed data
   - Optimize algorithms
   - Use async processing
```

### Scaling Strategies
```
1. Cache Aggressively
2. Use CDN for static content
3. Database read replicas
4. Horizontal scaling of services
5. Async processing (queues)
6. Database sharding (last resort)
```

---

## 12. Key Takeaways

### Design Principles
```
1. Design for failure
2. Decouple components
3. Scale horizontally when possible
4. Cache everything cacheable
5. Use async when real-time not needed
6. Monitor and measure constantly
```

### Common Pitfalls
```
❌ Premature optimization
❌ Over-engineering
❌ Ignoring monitoring
❌ Not testing at scale
❌ Single points of failure
❌ Ignoring data consistency needs
```

### Capacity Planning
```
Current: 1000 requests/sec
Growth: 20% per month

Month 1: 1000
Month 6: 2985
Month 12: 8916

Plan for 3-5x current capacity
```

---

## Visualization

```mermaid
graph TD
    A[Scalability] --> B[Vertical]
    A --> C[Horizontal]
    
    C --> D[Load Balancing]
    C --> E[Caching]
    C --> F[DB Replication]
    C --> G[Sharding]
    
    D --> H[High Availability]
    E --> H
    F --> H
    
    style A fill:#FFD700
    style H fill:#90EE90
```

**Remember:** Scalability is about growth without proportional increase in complexity or cost!
