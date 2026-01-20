# Software Design Principles

## Overview
Universal principles that guide good software design. These transcend languages and frameworks.

---

## 1. SOLID Principles (Detailed)

### Complete SOLID Overview
```
S - Single Responsibility Principle
O - Open/Closed Principle
L - Liskov Substitution Principle
I - Interface Segregation Principle
D - Dependency Inversion Principle

Impact: Maintainable, Flexible, Testable Code
```

### Real-World Example: E-Commerce System

**Bad Design (Violates Multiple SOLID):**
```java
class Order {
    void calculateTotal() { }
    void saveToDatabase() { }
    void sendEmail() { }
    void generateInvoicePDF() { }
    void applyDiscountCode() { }
    void processPayment() { }
}
// Too many responsibilities, hard to test, tightly coupled
```

**Good Design (Follows SOLID):**
```java
// Single Responsibility
class Order {
    private List<OrderItem> items;
    private OrderStatus status;
}

class OrderRepository {
    void save(Order order) { }
}

class EmailService {
    void sendOrderConfirmation(Order order) { }
}

class InvoiceGenerator {
    PDF generate(Order order) { }
}

// Open/Closed
interface DiscountStrategy {
    double apply(double amount);
}

class PercentageDiscount implements DiscountStrategy { }
class FixedAmountDiscount implements DiscountStrategy { }

// Dependency Inversion
class OrderService {
    private OrderRepository repository;
    private EmailService emailService;
    
    OrderService(OrderRepository repo, EmailService email) {
        this.repository = repo;
        this.emailService = email;
    }
}
```

---

## 2. Separation of Concerns

### Concept
> Different aspects of software functionality should be separated into distinct sections

### Layer Separation
```
┌─────────────────────────────────┐
│   Presentation Layer            │ UI, Controllers, Views
├─────────────────────────────────┤
│   Business Logic Layer          │ Services, Domain Models
├─────────────────────────────────┤
│   Data Access Layer             │ Repositories, ORM
├─────────────────────────────────┤
│   Database                      │ PostgreSQL, MongoDB
└─────────────────────────────────┘

Each layer has ONE responsibility
Changes in UI don't affect business logic
```

### Example: User Registration

**Bad (Mixed Concerns):**
```java
@PostMapping("/register")
public String register(HttpServletRequest request) {
    String username = request.getParameter("username");
    String password = request.getParameter("password");
    
    // Validation mixed with business logic
    if (username == null || username.length() < 3) {
        return "error";
    }
    
    // Business logic mixed with data access
    Connection conn = DriverManager.getConnection("jdbc:...");
    PreparedStatement stmt = conn.prepareStatement(
        "INSERT INTO users VALUES (?, ?)"
    );
    stmt.setString(1, username);
    stmt.setString(2, password); // Even storing plain password!
    stmt.execute();
    
    return "success";
}
```

**Good (Separated Concerns):**
```java
// Presentation Layer
@PostMapping("/register")
public ResponseEntity<UserDTO> register(@Valid @RequestBody RegistrationRequest request) {
    User user = userService.register(request);
    return ResponseEntity.ok(userMapper.toDTO(user));
}

// Business Logic Layer
class UserService {
    public User register(RegistrationRequest request) {
        validateRegistration(request);
        String hashedPassword = passwordEncoder.encode(request.getPassword());
        User user = new User(request.getUsername(), hashedPassword);
        return userRepository.save(user);
    }
}

// Data Access Layer
interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
}
```

---

## 3. Encapsulation & Abstraction

### Encapsulation
> Hide internal state and require interaction through methods

```java
// Bad
class BankAccount {
    public double balance; // Direct access
}
// Anyone can: account.balance = -1000;

// Good
class BankAccount {
    private double balance; // Hidden
    
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }
    
    public boolean withdraw(double amount) {
        if (amount > 0 && balance >= amount) {
            balance -= amount;
            return true;
        }
        return false;
    }
    
    public double getBalance() {
        return balance;
    }
}
```

**Benefits:**
- Control how data is modified
- Validate inputs
- Can change internal implementation
- Hide complexity

### Abstraction
> Show only essential features, hide implementation details

```java
// User sees simple interface
interface PaymentProcessor {
    PaymentResult process(Payment payment);
}

// Complex implementation hidden
class StripePaymentProcessor implements PaymentProcessor {
    public PaymentResult process(Payment payment) {
        // Complex Stripe API calls
        // Token generation
        // 3D Secure handling
        // Webhook setup
        // All hidden from user
    }
}
```

---

## 4. Composition Over Inheritance

### The Problem with Inheritance
```
        Vehicle
         /  \
      Car    Boat
       |       |
    FlyingCar ?
    
What if we need a flying car?
What if we need an amphibious vehicle?
Inheritance creates rigid hierarchies
```

### Solution: Composition
```java
// Bad: Inheritance
class FlyingCar extends Car {
    void fly() { }
}

// Good: Composition
class Vehicle {
    private Engine engine;
    private List<Capability> capabilities;
    
    void addCapability(Capability capability) {
        capabilities.add(capability);
    }
}

interface Capability {
    void execute();
}

class FlyingCapability implements Capability {
    void execute() { /* flying logic */ }
}

class FloatingCapability implements Capability {
    void execute() { /* floating logic */ }
}

// Now any vehicle can have any capability
Vehicle flyingCar = new Vehicle();
flyingCar.addCapability(new DrivingCapability());
flyingCar.addCapability(new FlyingCapability());
```

**When to Use Each:**
- **Inheritance:** "is-a" relationship (Dog **is a** Animal)
- **Composition:** "has-a" relationship (Car **has an** Engine)

---

## 5. Law of Demeter (Principle of Least Knowledge)

### The Rule
> An object should only talk to its immediate friends

**Bad (Train Wreck):**
```java
// Reaching through multiple objects
customer.getWallet().getCard().getNumber();

// Too much knowledge about internal structure
```

**Good:**
```java
// Customer handles its own wallet
customer.getPaymentMethod();

// Or even better
customer.makePayment(amount);
```

### Real Impact
```
Before:
UI → Customer → Wallet → Card → Number
Changes to Wallet or Card structure breaks UI

After:
UI → Customer (getPaymentMethod)
Changes to internal structure don't affect UI
```

---

## 6. DRY vs WET

### DRY (Don't Repeat Yourself)
```java
// WET (Write Everything Twice)
void calculateEmployeeSalary() {
    double baseSalary = employee.getBaseSalary();
    double bonus = baseSalary * 0.1;
    double tax = (baseSalary + bonus) * 0.3;
    double netSalary = baseSalary + bonus - tax;
}

void calculateContractorSalary() {
    double baseSalary = contractor.getBaseSalary();
    double bonus = baseSalary * 0.1;
    double tax = (baseSalary + bonus) * 0.3;
    double netSalary = baseSalary + bonus - tax;
}

// DRY
double calculateNetSalary(double baseSalary) {
    double bonus = baseSalary * 0.1;
    double tax = (baseSalary + bonus) * 0.3;
    return baseSalary + bonus - tax;
}
```

### When NOT to DRY
**Accidental Duplication vs Essential Duplication:**
```java
// These look similar but represent different concepts
class OrderValidator {
    boolean isValid(Order order) {
        return order.getItems().size() > 0 && 
               order.getTotal() > 0;
    }
}

class ShipmentValidator {
    boolean isValid(Shipment shipment) {
        return shipment.getItems().size() > 0 && 
               shipment.getWeight() > 0;
    }
}

// Don't combine these! They validate different things
// and may evolve independently
```

---

## 7. YAGNI (You Aren't Gonna Need It)

### Principle
> Don't add functionality until it's necessary

**Bad Example:**
```java
class User {
    private String username;
    private String email;
    private String phoneNumber;
    private String fax; // "We might need fax someday"
    private String pager; // "Just in case"
    private String telegraphAddress; // Absurd but you get the point
    
    // Methods for features that don't exist yet
    void sendFax() { }
    void scheduleCallBack() { }
    void sendTelegraph() { }
}
```

**Good Example:**
```java
class User {
    private String username;
    private String email;
    // Add fields when you need them
}
```

### Balance with Architecture
```
YAGNI ≠ No forward thinking

Do:
✓ Design for extensibility
✓ Use interfaces for flexibility
✓ Keep coupling loose

Don't:
✗ Build features "just in case"
✗ Add complexity for hypothetical scenarios
✗ Over-engineer current requirements
```

---

## 8. KISS (Keep It Simple, Stupid)

### Principle
> Simplicity should be a key goal; unnecessary complexity should be avoided

**Complex (Bad):**
```java
public boolean checkUserAuthorization(User user, Resource resource) {
    return ((user.getRoles().stream()
        .anyMatch(role -> role.getPermissions().stream()
            .anyMatch(permission -> permission.getResource()
                .equals(resource.getName()) && 
                (permission.getAccess().equals("READ") || 
                 permission.getAccess().equals("WRITE")))))
        || user.getType().equals(UserType.ADMIN))
        && resource.getStatus().equals(Status.ACTIVE)
        ? true : false;
}
```

**Simple (Good):**
```java
public boolean canAccess(User user, Resource resource) {
    if (!resource.isActive()) {
        return false;
    }
    
    if (user.isAdmin()) {
        return true;
    }
    
    return user.hasPermissionFor(resource);
}

// Move complexity to well-named methods
class User {
    boolean hasPermissionFor(Resource resource) {
        return roles.stream()
            .anyMatch(role -> role.canAccess(resource));
    }
}
```

---

## 9. Dependency Injection

### Concept
> Don't create dependencies, inject them

### Benefits
```
1. Loose Coupling
2. Easy Testing (mock dependencies)
3. Flexible Configuration
4. Reusability
```

### Examples

**Without DI (Bad):**
```java
class UserService {
    private UserRepository repository = new MySQLUserRepository();
    // Tightly coupled to MySQL implementation
    // Can't test without database
}
```

**Constructor Injection (Good):**
```java
class UserService {
    private final UserRepository repository;
    
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}

// Usage
UserRepository repo = new MySQLUserRepository();
UserService service = new UserService(repo);

// Testing
UserRepository mockRepo = mock(UserRepository.class);
UserService service = new UserService(mockRepo);
```

**Framework DI (Spring Example):**
```java
@Service
class UserService {
    private final UserRepository repository;
    
    @Autowired
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

---

## 10. Tell, Don't Ask

### Principle
> Tell objects what to do, don't ask for their state and make decisions

**Ask (Bad):**
```java
// Asking for state and making decisions
if (account.getBalance() > 100) {
    account.setBalance(account.getBalance() - 100);
}
```

**Tell (Good):**
```java
// Telling object what to do
account.withdraw(100);

// Internal implementation
class Account {
    void withdraw(double amount) {
        if (balance >= amount) {
            balance -= amount;
        } else {
            throw new InsufficientFundsException();
        }
    }
}
```

**Real-World Example:**
```java
// Bad
if (user.getAge() >= 18 && 
    user.getCountry().equals("US") && 
    user.hasVerifiedEmail()) {
    processOrder(order);
}

// Good
if (user.canPlaceOrder()) {
    processOrder(order);
}
```

---

## 11. Design Principles Summary

```
┌─────────────────────────────────────────────────────┐
│  Principle         │  Impact                        │
├─────────────────────────────────────────────────────┤
│  SOLID             │  Maintainable, Flexible        │
│  Separation        │  Organized, Clear              │
│  Encapsulation     │  Safe, Controlled              │
│  Composition       │  Flexible, Reusable            │
│  Law of Demeter    │  Loosely Coupled               │
│  DRY               │  Less Duplication              │
│  YAGNI             │  Simpler, Focused              │
│  KISS              │  Understandable                │
│  Dependency Inject │  Testable, Flexible            │
│  Tell, Don't Ask   │  Better Encapsulation          │
└─────────────────────────────────────────────────────┘
```

---

## 12. Applying Principles: Real Example

### Scenario: Notification System

**Version 1: Poor Design**
```java
class NotificationService {
    void sendNotification(User user, String message) {
        if (user.getPreference().equals("email")) {
            // Email sending code here
            SmtpClient client = new SmtpClient();
            client.send(user.getEmail(), message);
        } else if (user.getPreference().equals("sms")) {
            // SMS code here
            TwilioClient client = new TwilioClient();
            client.send(user.getPhone(), message);
        }
    }
}
```

**Version 2: Applying Principles**
```java
// Open/Closed + Strategy Pattern
interface NotificationChannel {
    void send(User user, String message);
}

class EmailChannel implements NotificationChannel {
    private EmailService emailService;
    
    public void send(User user, String message) {
        emailService.send(user.getEmail(), message);
    }
}

class SmsChannel implements NotificationChannel {
    private SmsService smsService;
    
    public void send(User user, String message) {
        smsService.send(user.getPhone(), message);
    }
}

// Dependency Inversion
class NotificationService {
    private Map<String, NotificationChannel> channels;
    
    public NotificationService(List<NotificationChannel> channels) {
        // Dependency Injection
    }
    
    public void send(User user, String message) {
        NotificationChannel channel = channels.get(user.getPreference());
        channel.send(user, message); // Tell, Don't Ask
    }
}
```

---

## Key Takeaways

### For Architects

1. **Principles > Patterns:** Master principles first
2. **Balance:** Don't over-engineer, don't under-engineer
3. **Context Matters:** Rules have exceptions
4. **Evolution:** Code evolves, apply principles during refactoring
5. **Team Agreement:** Establish team standards

### Practical Application

```
When Designing:
1. Identify responsibilities → SRP
2. Plan for change → Open/Closed
3. Define interfaces → ISP, DIP
4. Minimize dependencies → Law of Demeter
5. Keep it simple → KISS, YAGNI
```

### Remember
> "The purpose of software design principles is to reduce the cost of change over time."

---

## Visualization

```mermaid
graph TD
    A[Good Design] --> B[SOLID]
    A --> C[Low Coupling]
    A --> D[High Cohesion]
    
    B --> E[Easy to Change]
    C --> E
    D --> E
    
    E --> F[Maintainable]
    E --> G[Testable]
    E --> H[Scalable]
    
    style A fill:#FFD700
    style E fill:#90EE90
```

**Practice these principles in every code review and design discussion!**
