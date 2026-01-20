# Architecture Patterns & Styles

## Overview
Proven architectural patterns that solve recurring design problems at the system level.

---

## 1. Layered Architecture (N-Tier)

### Structure
```
┌────────────────────────────────────┐
│    Presentation Layer              │  UI, Controllers, Views
├────────────────────────────────────┤
│    Business Logic Layer            │  Services, Domain Logic
├────────────────────────────────────┤
│    Data Access Layer               │  Repositories, DAL
├────────────────────────────────────┤
│    Database Layer                  │  RDBMS, NoSQL
└────────────────────────────────────┘

Rules:
- Each layer depends only on layer below
- Top layer can skip layers (shortcut)
- Changes isolated to layers
```

### When to Use
✓ Traditional enterprise applications
✓ Clear separation of concerns needed
✓ Team organized by layers
✓ CRUD-heavy applications

### Pros & Cons
```
Pros:
+ Easy to understand
+ Clear separation
+ Reusable layers
+ Easy to test each layer

Cons:
- Can become monolithic
- Performance overhead (layer traversal)
- Changes may cascade through layers
- Deployment complexity (all or nothing)
```

### Example
```java
// Presentation
@RestController
class UserController {
    @Autowired UserService service;
    
    @GetMapping("/users/{id}")
    User getUser(@PathVariable Long id) {
        return service.findById(id);
    }
}

// Business Logic
@Service
class UserService {
    @Autowired UserRepository repository;
    
    User findById(Long id) {
        return repository.findById(id)
            .orElseThrow(() -> new UserNotFoundException());
    }
}

// Data Access
@Repository
interface UserRepository extends JpaRepository<User, Long> { }
```

---

## 2. Microservices Architecture

### Structure
```
         ┌─── API Gateway ───┐
         │                   │
    ┌────┴────┐  ┌────┴────┐  ┌────┴────┐
    │ User    │  │ Order   │  │ Payment │
    │ Service │  │ Service │  │ Service │
    └────┬────┘  └────┬────┘  └────┬────┘
         │            │            │
    ┌────┴────┐  ┌────┴────┐  ┌────┴────┐
    │  User   │  │  Order  │  │ Payment │
    │   DB    │  │   DB    │  │   DB    │
    └─────────┘  └─────────┘  └─────────┘

Characteristics:
- Independently deployable
- Database per service
- Decentralized governance
- Resilient to failure
```

### When to Use
✓ Large, complex applications
✓ Multiple teams
✓ Different technologies per service
✓ Independent scaling needed
✓ Frequent deployments

### Pros & Cons
```
Pros:
+ Independent deployment
+ Technology heterogeneity
+ Scale independently
+ Fault isolation
+ Team autonomy

Cons:
- Distributed system complexity
- Network latency
- Data consistency challenges
- Testing complexity
- Operational overhead
- Debugging harder
```

### Key Patterns

#### Service Discovery
```
Service Registry (Eureka/Consul)
    ↓
[Service A] registers with [Service Registry]
[Service B] queries registry to find [Service A]
```

#### API Gateway
```
Mobile App ──┐
Web App ─────┼──→ [API Gateway] ──→ [Services]
Partner API ─┘         │
                       ├─ Authentication
                       ├─ Rate Limiting
                       ├─ Load Balancing
                       └─ Request Routing
```

#### Circuit Breaker
```
Service A → Service B
    ↓
If B fails repeatedly:
    Open Circuit → Fast Fail
    Half-Open → Try again
    Closed → Normal operation
```

---

## 3. Event-Driven Architecture

### Structure
```
Producer Services          Event Bus          Consumer Services
┌──────────┐              ┌─────────┐         ┌──────────┐
│ Order    │──publish───→ │ Kafka/  │──subscribe──→│ Email    │
│ Service  │              │ RabbitMQ│         │ Service  │
└──────────┘              └─────────┘         └──────────┘
                               │               ┌──────────┐
                               └─subscribe────→│Analytics │
                                               │ Service  │
                                               └──────────┘
```

### Event Types

**1. Event Notification**
```
OrderPlaced → {orderId: 123, userId: 456}
Notifies that something happened
```

**2. Event-Carried State Transfer**
```
UserUpdated → {userId: 456, name: "John", email: "john@example.com"}
Includes all relevant data
```

**3. Event Sourcing**
```
Store all changes as events:
OrderCreated → OrderItemAdded → OrderShipped → OrderDelivered
Rebuild state by replaying events
```

### When to Use
✓ Asynchronous processing needed
✓ Multiple consumers for same event
✓ Decoupled systems
✓ Real-time data processing
✓ Audit trail required

### Pros & Cons
```
Pros:
+ Loose coupling
+ Scalability
+ Flexibility (add consumers)
+ Resilience
+ Audit trail

Cons:
- Eventual consistency
- Message ordering challenges
- Debugging difficulty
- Duplicate message handling
- Complexity
```

---

## 4. CQRS (Command Query Responsibility Segregation)

### Structure
```
Commands (Write)          Queries (Read)
      ↓                        ↓
┌──────────┐            ┌──────────┐
│  Write   │            │   Read   │
│  Model   │──sync/async→│  Model   │
└──────────┘            └──────────┘
      ↓                        ↓
┌──────────┐            ┌──────────┐
│  Write   │            │   Read   │
│   DB     │            │   DB     │
│(Postgres)│            │ (MongoDB)│
└──────────┘            └──────────┘
```

### Core Concept
```
Separate read and write operations

Commands:
- CreateOrder
- UpdateInventory
- DeleteUser
→ Modify state

Queries:
- GetOrderById
- ListAllProducts
- SearchUsers
→ Return data
```

### When to Use
✓ Complex business logic
✓ Read/write ratio very different
✓ Different optimization for reads vs writes
✓ Multiple read models needed

### Example
```java
// Command Side
class CreateOrderCommand {
    private String userId;
    private List<OrderItem> items;
}

@CommandHandler
class OrderCommandHandler {
    void handle(CreateOrderCommand command) {
        Order order = new Order(command.getUserId());
        // Business logic
        orderRepository.save(order);
        eventBus.publish(new OrderCreatedEvent(order));
    }
}

// Query Side
class OrderQuery {
    private String orderId;
}

@QueryHandler
class OrderQueryHandler {
    OrderDTO handle(OrderQuery query) {
        return orderReadRepository.findById(query.getOrderId());
    }
}
```

---

## 5. Hexagonal Architecture (Ports & Adapters)

### Structure
```
        ┌────────────────────────────┐
        │    Primary Adapters        │
        │   (UI, REST API, CLI)      │
        └──────────┬─────────────────┘
                   │ Ports (Interfaces)
        ┌──────────┴─────────────────┐
        │                            │
        │    Application Core        │
        │   (Business Logic)         │
        │                            │
        └──────────┬─────────────────┘
                   │ Ports (Interfaces)
        ┌──────────┴─────────────────┐
        │   Secondary Adapters       │
        │  (DB, External APIs, MQ)   │
        └────────────────────────────┘

Key: Business logic isolated from infrastructure
```

### When to Use
✓ Domain-driven design
✓ Testing is priority
✓ Infrastructure may change
✓ Multiple interfaces to same logic

### Example
```java
// Core Domain
class OrderService {
    private OrderRepository repository; // Port
    private PaymentGateway gateway;     // Port
    
    void placeOrder(Order order) {
        // Business logic here
        repository.save(order);
        gateway.processPayment(order.getPayment());
    }
}

// Ports (Interfaces)
interface OrderRepository {
    void save(Order order);
}

interface PaymentGateway {
    void processPayment(Payment payment);
}

// Adapters (Implementations)
class MongoOrderRepository implements OrderRepository {
    void save(Order order) {
        // MongoDB specific code
    }
}

class StripePaymentGateway implements PaymentGateway {
    void processPayment(Payment payment) {
        // Stripe API calls
    }
}
```

---

## 6. Service-Oriented Architecture (SOA)

### Structure
```
        ┌─── Enterprise Service Bus (ESB) ───┐
        │                                    │
   ┌────┴─────┐  ┌──────┴──────┐  ┌────────┴───┐
   │ Customer │  │   Order     │  │  Inventory │
   │ Service  │  │   Service   │  │  Service   │
   └──────────┘  └─────────────┘  └────────────┘
        │             │                  │
   [Shared DB] or [Service-specific DBs]
```

### Characteristics
- Coarse-grained services
- Shared infrastructure (ESB)
- SOAP/XML common
- Enterprise integration

### SOA vs Microservices
```
┌─────────────────┬──────────────┬──────────────┐
│ Aspect          │ SOA          │ Microservices│
├─────────────────┼──────────────┼──────────────┤
│ Service Size    │ Larger       │ Smaller      │
│ Data Sharing    │ Often shared │ Per service  │
│ Communication   │ ESB          │ Direct/API GW│
│ Deployment      │ Together     │ Independent  │
│ Governance      │ Centralized  │ Decentralized│
└─────────────────┴──────────────┴──────────────┘
```

---

## 7. Serverless Architecture

### Structure
```
Client → API Gateway → Lambda Functions
                            ↓
                       AWS Services
                       (S3, DynamoDB, SQS)

Characteristics:
- No server management
- Auto-scaling
- Pay per execution
- Event-driven
```

### When to Use
✓ Irregular traffic patterns
✓ Short-running tasks
✓ Event-driven workloads
✓ Rapid development needed
✓ Minimal ops overhead

### Example Flow
```
User uploads image
    ↓
S3 bucket (trigger)
    ↓
Lambda (resize image)
    ↓
Save to S3
    ↓
Lambda (update database)
    ↓
DynamoDB
```

### Pros & Cons
```
Pros:
+ No infrastructure management
+ Auto-scaling
+ Cost-effective (pay per use)
+ Fast deployment

Cons:
- Cold start latency
- Vendor lock-in
- Limited execution time
- Debugging challenges
- Stateless constraints
```

---

## 8. Clean Architecture

### Structure (Concentric Circles)
```
    ┌─────────────────────────────┐
    │    Frameworks & Drivers     │  External
    │  ┌───────────────────────┐  │
    │  │  Interface Adapters   │  │  Controllers, Presenters
    │  │  ┌─────────────────┐  │  │
    │  │  │  Application    │  │  │  Use Cases
    │  │  │  Business Logic │  │  │
    │  │  │  ┌───────────┐  │  │  │
    │  │  │  │ Entities  │  │  │  │  Domain Models
    │  │  │  └───────────┘  │  │  │
    │  │  └─────────────────┘  │  │
    │  └───────────────────────┘  │
    └─────────────────────────────┘

Dependency Rule: Inner circles don't know about outer circles
```

### Layers

**1. Entities (Center)**
- Enterprise business rules
- Pure domain objects
- No dependencies

**2. Use Cases**
- Application business rules
- Orchestrate entities
- Depend on entities only

**3. Interface Adapters**
- Convert data between use cases and external
- Controllers, presenters, gateways

**4. Frameworks & Drivers**
- UI, DB, Web frameworks
- Most changeable layer

### Example
```java
// Entity (innermost)
class Order {
    private String id;
    private List<OrderItem> items;
    
    void addItem(OrderItem item) {
        // Business rule
    }
}

// Use Case
class PlaceOrderUseCase {
    private OrderRepository repository;
    
    void execute(PlaceOrderRequest request) {
        Order order = new Order(request.getUserId());
        // Use case logic
        repository.save(order);
    }
}

// Interface Adapter
@RestController
class OrderController {
    private PlaceOrderUseCase useCase;
    
    @PostMapping("/orders")
    void placeOrder(@RequestBody OrderRequest request) {
        useCase.execute(request.toUseCaseRequest());
    }
}
```

---

## 9. Event Sourcing

### Concept
> Store all changes as a sequence of events instead of current state

### Traditional vs Event Sourcing
```
Traditional:
Orders Table
┌────┬───────┬──────┬────────┐
│ ID │ User  │Total │ Status │
├────┼───────┼──────┼────────┤
│ 1  │ John  │ 100  │Shipped │
└────┴───────┴──────┴────────┘
Only current state stored

Event Sourcing:
Events Table
┌────┬──────────────┬─────────────┐
│ ID │ Event Type   │ Data        │
├────┼──────────────┼─────────────┤
│ 1  │OrderCreated  │{userId:...} │
│ 2  │ItemAdded     │{item:...}   │
│ 3  │OrderPaid     │{amount:...} │
│ 4  │OrderShipped  │{tracking:...}│
└────┴──────────────┴─────────────┘
Complete history stored
```

### Benefits
```
1. Complete Audit Trail
2. Time Travel (rebuild any past state)
3. Event Replay (fix bugs, new projections)
4. Natural fit for event-driven systems
```

### Challenges
```
1. Query complexity (need to replay)
2. Eventual consistency
3. Event versioning
4. Storage growth
```

### With CQRS
```
Write Side:                Read Side:
Commands → Events    →    Projections (optimized views)
  ↓                           ↓
Event Store              Read Database
```

---

## 10. Architecture Pattern Selection

### Decision Matrix

```
┌──────────────┬────────┬──────┬─────────┬───────┐
│ Pattern      │ Scale  │ Comp │ Coupling│ Use   │
├──────────────┼────────┼──────┼─────────┼───────┤
│ Layered      │ Low    │ Low  │ Medium  │ CRUD  │
│ Microservices│ High   │ High │ Low     │ Large │
│ Event-Driven │ High   │ Med  │ Very Low│ Async │
│ CQRS         │ High   │ High │ Low     │ Complex│
│ Hexagonal    │ Medium │ Med  │ Low     │ DDD   │
│ Serverless   │ High   │ Low  │ Low     │ Events│
│ SOA          │ High   │ High │ Medium  │ Legacy│
└──────────────┴────────┴──────┴─────────┴───────┘
```

### Pattern Combinations
**Common Combos:**
```
1. Microservices + Event-Driven + CQRS
   → Large-scale, complex systems

2. Hexagonal + DDD + Clean Architecture
   → Well-structured domain-centric apps

3. Layered + CQRS
   → Traditional apps with complex reads

4. Serverless + Event-Driven
   → Cloud-native, event-based systems
```

---

## 11. Real-World Example: E-Commerce

### Hybrid Architecture
```
┌──────────────────────────────────────────┐
│           API Gateway                    │
└───────┬────────────────────┬─────────────┘
        │                    │
   ┌────▼────┐         ┌────▼────────┐
   │ User    │         │ Product     │
   │ Service │         │ Service     │
   │(Layered)│         │ (Layered)   │
   └─────────┘         └─────────────┘
        
   ┌──────────────────────────────────┐
   │      Order Service               │
   │    (Microservice + CQRS)         │
   ├──────────┬───────────────────────┤
   │ Write    │      Read             │
   │ (Events) │   (Projections)       │
   └────┬─────┴───────────────────────┘
        │ publishes
   ┌────▼─────────────────┐
   │   Event Bus (Kafka)  │
   └────┬─────────────────┘
        │ subscribes
   ┌────▼────────┐  ┌──────▼──────┐
   │  Email      │  │  Analytics  │
   │  Service    │  │  Service    │
   │ (Serverless)│  │ (Serverless)│
   └─────────────┘  └─────────────┘

Rationale:
- User/Product: Simple CRUD → Layered
- Order: Complex logic → CQRS + Events
- Email/Analytics: Async → Serverless
```

---

## 12. Key Takeaways

### For Architects

1. **No Silver Bullet:** Each pattern solves specific problems
2. **Start Simple:** Can evolve architecture over time
3. **Mix Patterns:** Use different patterns for different parts
4. **Know Trade-offs:** Every pattern has costs

### Pattern Selection Criteria
```
Consider:
1. Team size and expertise
2. Scale requirements
3. Deployment frequency
4. Consistency needs
5. Budget/resources
6. Time to market
```

### Evolution Path
```
Monolith (Layered)
    ↓ as system grows
Modular Monolith
    ↓ when independence needed
Microservices
    ↓ when async needed
Event-Driven Microservices
```

---

## Visualization

```mermaid
graph TD
    A[Architecture Patterns] --> B[Layered]
    A --> C[Microservices]
    A --> D[Event-Driven]
    A --> E[CQRS]
    
    B --> F[Simple Apps]
    C --> G[Large Scale]
    D --> H[Async Processing]
    E --> I[Complex Reads]
    
    G --> J[Combine Patterns]
    H --> J
    I --> J
    
    style A fill:#FFD700
    style J fill:#90EE90
```

**Remember:** Architecture is about making informed trade-offs, not following dogma!
