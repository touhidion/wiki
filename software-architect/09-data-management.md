# Data Management

## Overview
Database technologies, data architecture patterns, and strategies for managing data effectively at scale.

---

## 1. Database Types

### Relational Databases (SQL)

#### Characteristics
```
Structured data
Tables with rows and columns
ACID transactions
Schema required
SQL query language

Examples: PostgreSQL, MySQL, SQL Server, Oracle
```

#### When to Use
```
✓ Structured data
✓ Complex queries needed
✓ Transactions required (banking, e-commerce)
✓ Data integrity critical
✓ Relationships between entities
```

#### Schema Design
```sql
-- Normalized (3NF)
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    total DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(id),
    product_id INTEGER REFERENCES products(id),
    quantity INTEGER,
    price DECIMAL(10,2)
);

-- Benefits: No duplication, easy updates
-- Drawback: Requires joins for queries
```

#### Indexing
```sql
-- B-Tree Index (default)
CREATE INDEX idx_users_email ON users(email);

-- Composite Index
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- Partial Index
CREATE INDEX idx_active_users ON users(id) WHERE active = true;

-- Covering Index (includes columns)
CREATE INDEX idx_orders_covering ON orders(user_id) INCLUDE (total, created_at);

Query Optimization:
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 123;

Look for:
- Index Scan vs Seq Scan
- Execution time
- Rows processed
```

---

### NoSQL Databases

#### Document Databases (MongoDB, CouchDB)
```json
{
  "_id": "60d5ec49f1b2c72b8c8e4f5a",
  "username": "john_doe",
  "email": "john@example.com",
  "profile": {
    "firstName": "John",
    "lastName": "Doe",
    "age": 30
  },
  "orders": [
    {
      "orderId": "order-123",
      "total": 99.99,
      "items": [...]
    }
  ]
}

Characteristics:
- Flexible schema
- Nested documents
- JSON-like structure
- Good for hierarchical data

When to Use:
✓ Schema changes frequently
✓ Hierarchical data
✓ Rapid development
✓ Horizontal scaling needed
```

#### Key-Value Stores (Redis, DynamoDB)
```
Simple: key → value

SET user:123 "{'name':'John','email':'john@example.com'}"
GET user:123

SET session:abc123 "user_id=123" EX 3600  # Expires in 1 hour

Characteristics:
- Extremely fast (in-memory)
- Simple data model
- TTL support

When to Use:
✓ Caching
✓ Session storage
✓ Real-time leaderboards
✓ Rate limiting
✓ Simple key lookups
```

#### Column-Family Stores (Cassandra, HBase)
```
Wide-column storage

Table: Users
Row Key: user123
Columns:
  profile:name → "John Doe"
  profile:email → "john@example.com"
  stats:login_count → 42
  stats:last_login → "2026-01-20"

Characteristics:
- Scales horizontally
- Write-optimized
- Eventual consistency
- No joins

When to Use:
✓ Time-series data
✓ IoT data
✓ Massive write throughput
✓ Distributed systems
```

#### Graph Databases (Neo4j, Amazon Neptune)
```
Nodes and Relationships

(:Person {name: "John"})
    -[:FRIENDS_WITH]->
(:Person {name: "Jane"})
    -[:WORKS_AT]->
(:Company {name: "Tech Corp"})

Query (Cypher):
MATCH (john:Person {name: "John"})
      -[:FRIENDS_WITH*2]-(friendOfFriend)
RETURN friendOfFriend.name

Characteristics:
- Relationships are first-class
- Traversal-based queries
- Natural for connected data

When to Use:
✓ Social networks
✓ Recommendation engines
✓ Fraud detection
✓ Knowledge graphs
```

---

## 2. Database Scaling Strategies

### Read Replicas
```
Master (Write)
    ↓ replication
Replica 1 (Read)
Replica 2 (Read)
Replica 3 (Read)

Application:
- Writes → Master
- Reads → Replicas (load balanced)

Benefits:
+ Scale read capacity
+ Geographic distribution
+ Disaster recovery

Considerations:
- Replication lag (eventual consistency)
- Failover complexity
- Read-your-writes consistency
```

### Sharding (Horizontal Partitioning)
```
Split data across multiple databases

Shard by User ID:
Shard 1: Users 1-10000
Shard 2: Users 10001-20000
Shard 3: Users 20001-30000

hash(user_id) % num_shards = shard_number

Sharding Strategies:

1. Range-Based:
   users 1-1M → Shard A
   users 1M-2M → Shard B
   
2. Hash-Based:
   hash(user_id) % 3 = shard_number
   Evenly distributed
   
3. Geographic:
   US users → US Shard
   EU users → EU Shard
   
4. Entity-Based:
   Each tenant gets own shard (multi-tenant)
```

### Database Federation
```
Split by function

Users DB
Orders DB
Products DB
Analytics DB

Each database optimized for its purpose
Vertical scaling per function
```

---

## 3. Data Modeling

### Normalization (Relational)

#### Normal Forms
```
1NF (First Normal Form):
- Atomic values (no arrays)
- Each row unique
- No repeating groups

Bad:
| UserID | Name | Phone              |
|--------|------|---------------------|
| 1      | John | 555-1234, 555-5678  |

Good:
| UserID | Name | Phone    |
|--------|------|----------|
| 1      | John | 555-1234 |
| 1      | John | 555-5678 |

2NF (Second Normal Form):
- 1NF + no partial dependencies
- Non-key attributes depend on entire primary key

3NF (Third Normal Form):
- 2NF + no transitive dependencies
- Non-key attributes depend only on primary key
```

### Denormalization
```
Trade-off: Duplication for performance

Normalized:
Orders table: order_id, user_id, total
Users table: user_id, name, email

Query requires JOIN

Denormalized:
Orders table: order_id, user_id, user_name, user_email, total

No JOIN needed, faster reads
Must update user info in multiple places
```

---

## 4. Transaction Management

### ACID Properties
```
Atomicity:
All or nothing
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT; -- Both succeed or both fail

Consistency:
Database moves from one valid state to another
Constraints enforced (foreign keys, checks)

Isolation:
Concurrent transactions don't interfere
Isolation levels:
- Read Uncommitted: Dirty reads possible
- Read Committed: No dirty reads
- Repeatable Read: Same read twice = same result
- Serializable: Complete isolation

Durability:
Committed data persists (even after crash)
Write-ahead logging (WAL)
```

### Distributed Transactions

#### Two-Phase Commit (2PC)
```
Coordinator asks all participants: "Ready to commit?"
    ↓
All respond "Yes" → Coordinator: "Commit"
One responds "No" → Coordinator: "Abort"

Phase 1: Prepare
- Coordinator → Participants: "Prepare to commit"
- Participants: Vote Yes/No
- Participants: Lock resources

Phase 2: Commit/Abort
- If all Yes: Coordinator → "Commit"
- If any No: Coordinator → "Abort"
- Participants: Execute decision

Problems:
- Blocking (coordinator fails)
- Performance overhead
- Not suitable for microservices
```

#### Saga Pattern
```
Long-running transactions across services

Order Saga:
1. Reserve Inventory
2. Process Payment
3. Ship Order

Choreography (Event-driven):
OrderService: Create order → OrderCreated event
InventoryService: Reserve items → ItemsReserved event
PaymentService: Process payment → PaymentProcessed event
ShipmentService: Ship order → OrderShipped event

If PaymentFailed event:
InventoryService: Release reservation
OrderService: Mark order failed

Orchestration (Central coordinator):
Saga Orchestrator:
1. Call InventoryService.reserve()
2. Call PaymentService.process()
3. Call ShipmentService.ship()

If step fails → Execute compensating transactions
```

---

## 5. Caching Strategies

### Cache Patterns

#### Cache-Aside (Lazy Loading)
```java
public User getUser(String userId) {
    // Try cache first
    User user = cache.get(userId);
    
    if (user == null) {
        // Cache miss - load from DB
        user = database.findById(userId);
        
        // Store in cache
        cache.set(userId, user, TTL_SECONDS);
    }
    
    return user;
}

public void updateUser(User user) {
    // Update DB
    database.save(user);
    
    // Invalidate cache
    cache.delete(user.getId());
}

Pros: Simple, only cache what's needed
Cons: Cache miss penalty, stale data possible
```

#### Write-Through
```java
public void updateUser(User user) {
    // Write to cache
    cache.set(user.getId(), user, TTL_SECONDS);
    
    // Cache writes to DB synchronously
    database.save(user);
}

Pros: Cache always consistent
Cons: Write latency, unused data cached
```

#### Write-Behind (Write-Back)
```java
public void updateUser(User user) {
    // Write to cache
    cache.set(user.getId(), user);
    
    // Queue for async DB write
    writeQueue.enqueue(user);
}

// Background worker
while (true) {
    User user = writeQueue.dequeue();
    database.save(user);
}

Pros: Fast writes, can batch
Cons: Data loss risk, complexity
```

---

## 6. Data Warehousing & Analytics

### OLTP vs OLAP
```
OLTP (Online Transaction Processing):
- Operational database
- Frequent, short transactions
- Normalized data
- Current data
- Row-based storage
- Example: User places order

OLAP (Online Analytical Processing):
- Analytics database
- Complex, long queries
- Denormalized (star schema)
- Historical data
- Column-based storage
- Example: Sales trends analysis
```

### Data Warehouse Architecture
```
Source Systems (OLTP)
    ↓ ETL (Extract, Transform, Load)
Staging Area
    ↓
Data Warehouse (Star Schema)
    ├─ Fact Tables (measurements)
    └─ Dimension Tables (context)
    ↓
Data Marts (Department-specific)
    ↓
BI Tools (Reporting, Dashboards)
```

### Star Schema
```
Fact Table (Sales):
┌────────────┬─────────┬───────────┬──────────┬────────┐
│ sale_id    │ date_id │ product_id│ store_id │ amount │
├────────────┼─────────┼───────────┼──────────┼────────┤
│ 1          │ 20260120│ 101       │ 5        │ 99.99  │
└────────────┴─────────┴───────────┴──────────┴────────┘
                ↓           ↓           ↓
       ┌────────────┐ ┌──────────┐ ┌──────────┐
       │ Date Dim   │ │ Product  │ │ Store    │
       │ - date     │ │ - name   │ │ - name   │
       │ - month    │ │ - category│ │ - city   │
       │ - quarter  │ │ - price  │ │ - region │
       └────────────┘ └──────────┘ └──────────┘

Query:
SELECT 
    d.month,
    p.category,
    s.region,
    SUM(f.amount) as total_sales
FROM sales_fact f
JOIN date_dim d ON f.date_id = d.date_id
JOIN product_dim p ON f.product_id = p.product_id
JOIN store_dim s ON f.store_id = s.store_id
WHERE d.year = 2026
GROUP BY d.month, p.category, s.region;
```

---

## 7. Data Migration

### Strategies

#### Big Bang
```
Schedule downtime
Migrate all data at once
Switch to new system
Resume operations

Pros: Clean cutover
Cons: Risky, long downtime
```

#### Dual Write
```
Phase 1: Write to both old and new
Phase 2: Migrate historical data
Phase 3: Read from new, write to both
Phase 4: Switch reads to new
Phase 5: Deprecate old

Pros: Zero downtime, can rollback
Cons: Complex, data consistency challenges
```

#### Strangler Pattern
```
Gradually migrate features
Route some requests to new system
Expand new system coverage
Eventually retire old system

API Gateway routes:
Old features → Old System
New features → New System

Pros: Gradual, low risk
Cons: Long migration period
```

---

## 8. Data Backup & Recovery

### Backup Strategies
```
Full Backup:
- Complete copy of all data
- Slow, large storage
- Simple recovery

Incremental Backup:
- Only changes since last backup
- Fast, small storage
- Slower recovery (need all incrementals)

Differential Backup:
- Changes since last full backup
- Medium speed/storage
- Medium recovery time

3-2-1 Rule:
- 3 copies of data
- 2 different media types
- 1 offsite copy
```

### Recovery Metrics
```
RTO (Recovery Time Objective):
How long to restore service?
Example: 4 hours

RPO (Recovery Point Objective):
How much data loss acceptable?
Example: 1 hour

Strategies by RPO/RTO:
┌─────────────┬──────────┬──────────┐
│ Strategy    │ RTO      │ RPO      │
├─────────────┼──────────┼──────────┤
│ Backup      │ Hours    │ Hours    │
│ Pilot Light │ Minutes  │ Minutes  │
│ Warm Standby│ Seconds  │ Seconds  │
│ Hot Standby │ Real-time│ None     │
└─────────────┴──────────┴──────────┘
```

---

## 9. Data Governance

### Principles
```
1. Data Quality:
   - Accuracy: Correct data
   - Completeness: No missing data
   - Consistency: Same across systems
   - Timeliness: Up-to-date
   
2. Data Security:
   - Access controls
   - Encryption
   - Audit logs
   
3. Data Privacy:
   - PII protection
   - Consent management
   - Right to erasure
   
4. Data Lifecycle:
   - Creation → Usage → Archival → Deletion
   - Retention policies
```

### Master Data Management (MDM)
```
Single source of truth for critical data

Example: Customer MDM
Multiple sources:
- CRM: Customer contact info
- ERP: Customer orders
- Support: Customer tickets

MDM creates golden record:
{
  "customerId": "C123",
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-1234",
  "address": {...},
  "orders": [...],
  "tickets": [...]
}

All systems reference MDM
```

---

## 10. Modern Data Architecture

### Data Lake
```
Store raw data in native format
Schema-on-read (vs schema-on-write)

S3/Azure Data Lake:
/raw/
  /transactions/2026/01/20/data.parquet
  /logs/2026/01/20/app.log
  /images/2026/01/20/*.jpg
  
/processed/
  /aggregated_sales/2026/01/
  /user_behavior/2026/01/

Pros: Flexible, scalable, cost-effective
Cons: Can become data swamp without governance
```

### Data Mesh
```
Decentralized data architecture

Domain-Oriented:
- Sales team owns sales data
- Marketing owns marketing data
- Each team treats data as product

Data Products:
- Well-documented
- Discoverable
- Addressable
- Trustworthy
- Self-serve

Federated Governance:
- Domain autonomy
- Global standards
```

---

## 11. Key Takeaways

### Database Selection
```
Relational:
✓ Complex transactions
✓ Strong consistency
✓ Complex queries

Document:
✓ Flexible schema
✓ Hierarchical data
✓ Rapid development

Key-Value:
✓ Caching
✓ Sessions
✓ Simple lookups

Graph:
✓ Relationships
✓ Social networks
✓ Recommendations
```

### Scaling Approach
```
1. Start with read replicas
2. Add caching layer
3. Optimize queries and indexes
4. Consider sharding (last resort)
5. Use right database for use case
```

### Data Best Practices
```
✓ Plan for scale from start
✓ Regular backups and test restores
✓ Monitor query performance
✓ Data governance policies
✓ Security and compliance
✓ Documentation
✓ Disaster recovery plan
```

---

## Visualization

```mermaid
graph TD
    A[Data Management] --> B[SQL Databases]
    A --> C[NoSQL Databases]
    A --> D[Caching]
    A --> E[Data Warehousing]
    
    B --> F[Transactions]
    C --> G[Scalability]
    D --> H[Performance]
    E --> I[Analytics]
    
    style A fill:#FFD700
    style H fill:#90EE90
```

**Remember:** Choose the right database for the job—one size doesn't fit all!
