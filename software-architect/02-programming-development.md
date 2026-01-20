# Programming & Development

## Overview
Core programming skills, best practices, and development methodologies essential for software architects.

---

## 1. Programming Languages

### Language Selection Matrix

```
Backend Languages:
┌──────────┬────────────┬─────────────┬──────────────────┐
│ Language │ Use Case   │ Strength    │ When to Choose   │
├──────────┼────────────┼─────────────┼──────────────────┤
│ Java     │ Enterprise │ Ecosystem   │ Large systems    │
│ C#       │ Microsoft  │ .NET power  │ Windows/Azure    │
│ Python   │ AI/Data    │ Simplicity  │ Rapid dev/ML     │
│ Go       │ Cloud      │ Performance │ Microservices    │
│ Node.js  │ Realtime   │ JavaScript  │ I/O intensive    │
└──────────┴────────────┴─────────────┴──────────────────┘
```

### Master Multiple Languages
**Why 2-3 Languages?**
- Different paradigms (OOP, functional, concurrent)
- Right tool for the job
- Read existing codebases
- Make informed technology choices

**Recommended Combinations:**
1. Java + Python + JavaScript
2. C# + Go + TypeScript
3. Java + Go + React

---

## 2. SOLID Principles

### S - Single Responsibility Principle
> A class should have one, and only one, reason to change

**Bad Example:**
```java
class User {
    void saveToDatabase() { }
    void sendEmail() { }
    void generateReport() { }
}
```

**Good Example:**
```java
class User { }
class UserRepository { void save(User user) { } }
class EmailService { void sendEmail(User user) { } }
class ReportGenerator { void generate(User user) { } }
```

**Why:** Changes in email logic don't affect database code

---

### O - Open/Closed Principle
> Open for extension, closed for modification

**Bad Example:**
```java
class PaymentProcessor {
    void process(String type) {
        if (type.equals("credit")) { /* credit logic */ }
        else if (type.equals("paypal")) { /* paypal logic */ }
        // Adding new payment requires modifying this class
    }
}
```

**Good Example:**
```java
interface Payment { void process(); }
class CreditCardPayment implements Payment { }
class PayPalPayment implements Payment { }
class PaymentProcessor {
    void process(Payment payment) {
        payment.process(); // No modification needed for new types
    }
}
```

---

### L - Liskov Substitution Principle
> Subtypes must be substitutable for their base types

**Bad Example:**
```java
class Rectangle {
    void setWidth(int w) { }
    void setHeight(int h) { }
}
class Square extends Rectangle {
    void setWidth(int w) { 
        super.setWidth(w);
        super.setHeight(w); // Breaks expectation
    }
}
```

**Good Example:**
```java
interface Shape { int area(); }
class Rectangle implements Shape { }
class Square implements Shape { }
```

---

### I - Interface Segregation Principle
> Many specific interfaces are better than one general-purpose interface

**Bad Example:**
```java
interface Worker {
    void work();
    void eat();
    void sleep();
}
// Robot implements Worker but doesn't eat/sleep
```

**Good Example:**
```java
interface Workable { void work(); }
interface Eatable { void eat(); }
interface Sleepable { void sleep(); }
```

---

### D - Dependency Inversion Principle
> Depend on abstractions, not concretions

**Bad Example:**
```java
class UserService {
    private MySQLDatabase database = new MySQLDatabase();
}
```

**Good Example:**
```java
interface Database { }
class UserService {
    private Database database;
    UserService(Database db) { this.database = db; }
}
```

**Architecture View:**
```
High-Level Module (UserService)
        ↓ depends on ↓
    Interface (Database)
        ↑ implements ↑
Low-Level Module (MySQLDatabase)
```

---

## 3. Clean Code Principles

### DRY (Don't Repeat Yourself)
```java
// Bad
double calculateTaxForUS(double price) { return price * 0.07; }
double calculateTaxForEU(double price) { return price * 0.20; }

// Good
double calculateTax(double price, double taxRate) { 
    return price * taxRate; 
}
```

### KISS (Keep It Simple, Stupid)
```java
// Bad
boolean isValid = ((status == 1 || status == 2) && 
    (role.equals("admin") || role.equals("moderator"))) ? true : false;

// Good
boolean isActive = status == 1 || status == 2;
boolean hasPermission = role.equals("admin") || role.equals("moderator");
boolean isValid = isActive && hasPermission;
```

### YAGNI (You Aren't Gonna Need It)
**Don't build features "just in case"**
- Build what's needed now
- Refactor when requirements change
- Avoid premature optimization

### Meaningful Names
```java
// Bad
int d; // days
String s1, s2;

// Good
int daysSinceCreation;
String username, emailAddress;
```

### Small Functions
```
Function Guidelines:
- Do one thing
- Max 20-30 lines
- Max 3 parameters (consider object if more)
- No side effects
- Descriptive names
```

---

## 4. Design Patterns (Quick Reference)

### Creational Patterns

#### Singleton
```java
public class Database {
    private static Database instance;
    
    private Database() { }
    
    public static synchronized Database getInstance() {
        if (instance == null) {
            instance = new Database();
        }
        return instance;
    }
}
```
**Use:** Single instance needed (configs, connection pools)

#### Factory
```java
interface Shape { }
class Circle implements Shape { }
class Square implements Shape { }

class ShapeFactory {
    Shape createShape(String type) {
        return switch(type) {
            case "circle" -> new Circle();
            case "square" -> new Square();
        };
    }
}
```
**Use:** Object creation based on conditions

#### Builder
```java
User user = new User.Builder()
    .setName("John")
    .setEmail("john@example.com")
    .setAge(30)
    .build();
```
**Use:** Complex object construction, many optional parameters

---

### Structural Patterns

#### Adapter
```
LegacySystem → [Adapter] → ModernInterface
```
**Use:** Make incompatible interfaces work together

#### Decorator
```java
Coffee coffee = new SimpleCoffee();
coffee = new MilkDecorator(coffee);
coffee = new SugarDecorator(coffee);
```
**Use:** Add behavior dynamically

#### Facade
```java
class HomeTheaterFacade {
    void watchMovie() {
        projector.on();
        soundSystem.setVolume(50);
        dvdPlayer.play();
    }
}
```
**Use:** Simplify complex subsystem

---

### Behavioral Patterns

#### Observer
```
Subject: When state changes
    ↓ notifies
Observers: [EmailService, Logger, Analytics]
```
**Use:** Event-driven systems, pub-sub

#### Strategy
```java
interface PaymentStrategy { void pay(int amount); }
class CreditCard implements PaymentStrategy { }
class PayPal implements PaymentStrategy { }

class ShoppingCart {
    void checkout(PaymentStrategy strategy) {
        strategy.pay(total);
    }
}
```
**Use:** Interchangeable algorithms

---

## 5. Development Practices

### Test-Driven Development (TDD)

```
Cycle:
1. Write failing test (Red)
   ↓
2. Write minimal code to pass (Green)
   ↓
3. Refactor (Clean)
   ↓
   Repeat
```

**Benefits:**
- Forces design thinking
- Built-in regression tests
- Confidence to refactor
- Living documentation

**Example:**
```java
// 1. Test first
@Test
void shouldCalculateTotal() {
    Calculator calc = new Calculator();
    assertEquals(15, calc.add(10, 5));
}

// 2. Implement
class Calculator {
    int add(int a, int b) { return a + b; }
}

// 3. Refactor as needed
```

---

### Code Reviews

**Checklist:**
```
✓ Does it follow SOLID principles?
✓ Are names meaningful?
✓ Is it testable?
✓ Are edge cases handled?
✓ Is error handling appropriate?
✓ Performance considerations?
✓ Security vulnerabilities?
✓ Documentation needed?
```

**Best Practices:**
- Review small chunks (< 400 lines)
- Be respectful and constructive
- Explain the "why" behind suggestions
- Use automated tools first (linters)

---

### Refactoring

**When to Refactor:**
- Before adding new feature (make room)
- During bug fixes (clean as you go)
- Code smells detected

**Common Code Smells:**
```
1. Long Methods → Extract smaller methods
2. Large Classes → Split responsibilities
3. Duplicate Code → Extract to function
4. Long Parameter List → Use object
5. Feature Envy → Move method to correct class
6. Primitive Obsession → Create value objects
```

**Safe Refactoring:**
1. Have tests in place
2. Make small changes
3. Run tests after each change
4. Commit frequently

---

## 6. Version Control (Git)

### Essential Commands
```bash
# Basic workflow
git status
git add <file>
git commit -m "message"
git push

# Branching
git branch feature/new-feature
git checkout feature/new-feature
git checkout -b feature/quick-fix  # create + checkout

# Merging
git checkout main
git merge feature/new-feature

# Rebasing (cleaner history)
git rebase main  # rebase current branch onto main
```

### Branching Strategies

#### Git Flow
```
main (production)
  ↓
develop (integration)
  ↓
feature/* (new features)
hotfix/* (urgent fixes)
release/* (release prep)
```

#### Trunk-Based Development
```
main (always deployable)
  ↓
short-lived feature branches (1-2 days)
  ↓
merge frequently to main
```

### Commit Messages
```
Good Commit:
feat: add user authentication endpoint

- Implement JWT token generation
- Add password hashing with bcrypt
- Include integration tests

Bad Commit:
"fixed stuff"
```

**Convention:**
```
type(scope): subject

type: feat, fix, docs, style, refactor, test, chore
scope: module/component affected
subject: brief description
```

---

## 7. Key Takeaways for Architects

### Language Proficiency
1. **Master the paradigm** (OOP, functional) not just syntax
2. **Understand memory model** of your chosen language
3. **Know standard libraries** deeply
4. **Stay updated** with language versions

### Code Quality
```
Quality Code = 
    Clean Code Principles +
    SOLID Design +
    Design Patterns +
    Test Coverage +
    Peer Review
```

### Architecture Impact
- Poor code practices scale to system problems
- Technical debt accumulates exponentially
- Good practices enable maintainability
- Tests enable confident refactoring

### Continuous Improvement
```
Weekly: Read code from other projects
Monthly: Learn a new design pattern
Quarterly: Explore a new language/framework
Yearly: Deep dive into new paradigm
```

---

## Practice Exercises

1. **Refactor Legacy Code:** Find open-source project, identify code smells, submit PR
2. **Implement Patterns:** Build a small app using 5 design patterns
3. **TDD Kata:** Practice TDD with coding katas (bowling game, roman numerals)
4. **Code Review:** Review PRs in open-source projects
5. **Multi-Language:** Build same API in Java, Python, and Go

---

## Visualization

```mermaid
graph TB
    A[Clean Code] --> B[Readable]
    A --> C[Maintainable]
    A --> D[Testable]
    
    E[SOLID] --> F[Flexible Design]
    E --> G[Easier Changes]
    
    H[Patterns] --> I[Proven Solutions]
    H --> J[Common Vocabulary]
    
    B --> K[Better Architecture]
    C --> K
    D --> K
    F --> K
    G --> K
    I --> K
    J --> K
    
    style K fill:#90EE90
```

**Remember:** Great architecture starts with great code. Master the craft before designing the cathedral!
