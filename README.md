# Microservices & Golang Interview Preparation

---

## 🔹 Design Patterns (Q8)

### 1. Singleton Pattern

👉 Ensures only one instance of a class/object exists.
**Where used?** Config manager, logging, DB connection pool.

**Example in Go:**

```go
package config

import "sync"

type Config struct {
    DBUrl string
}

var instance *Config
var once sync.Once

func GetConfig() *Config {
    once.Do(func() {
        instance = &Config{DBUrl: "postgres://localhost:5432"}
    })
    return instance
}
```

💡 **Interview line:** “We used Singleton to manage global configs and DB connections so only one instance exists across services.”

---

### 2. Factory Pattern

👉 Provides a way to create objects without exposing creation logic.
**Where used?** Creating DB connections or different message queue clients.

**Example:**

```go
type DB interface {
    Connect() string
}

type Postgres struct{}
func (p Postgres) Connect() string { return "Connected to Postgres" }

type Mongo struct{}
func (m Mongo) Connect() string { return "Connected to MongoDB" }

func DBFactory(dbType string) DB {
    if dbType == "postgres" {
        return Postgres{}
    }
    return Mongo{}
}
```

💡 **Interview line:** “We used Factory pattern to create DB clients dynamically based on environment (Postgres for prod, Mongo for analytics).”

---

### 3. Repository Pattern

👉 Separates business logic from database access.
**Where used?** In microservices → Service layer talks to Repository instead of raw queries.

**Example:**

```go
type User struct {
    ID   int
    Name string
}

type UserRepository interface {
    FindByID(id int) User
}

type PostgresRepo struct{}
func (p PostgresRepo) FindByID(id int) User {
    return User{ID: id, Name: "Alice"} // imagine DB query
}
```

💡 **Interview line:** “We used Repository pattern so business logic does not depend on DB details, making it easier to switch databases later.”

---

### 4. Observer Pattern

👉 One-to-many dependency → when one object changes, others are notified.
**Where used?** Event-driven systems, notifications, Kafka consumers.

**Example:**

```go
type Observer interface {
    Notify(event string)
}

type EmailService struct{}
func (e EmailService) Notify(event string) { println("Email sent:", event) }

type EventBus struct {
    observers []Observer
}
func (eb *EventBus) Register(obs Observer) {
    eb.observers = append(eb.observers, obs)
}
func (eb *EventBus) Publish(event string) {
    for _, obs := range eb.observers {
        obs.Notify(event)
    }
}
```

💡 **Interview line:** “We used Observer pattern for event notifications — e.g., when order is placed, EmailService & InventoryService both get notified.”

---

## 🔹 Clean Code & SOLID (Q16)

### ✅ Clean Code

👉 Code that is readable, maintainable, and tested.

* Meaningful names (`GetUserByID` > `doStuff`).
* Small, single-purpose functions.
* Avoid duplication.
* Unit tests for correctness.

💡 **Interview line:** “I follow clean code practices like meaningful naming, modular functions, and automated tests so others can maintain my code easily.”

---

### ✅ SOLID Principles

#### S – Single Responsibility Principle (SRP)

👉 A class/module should do only one thing.
**Example:**

* ✅ `UserService` only handles business logic.
* ❌ Same class also does DB queries + email sending.

#### O – Open/Closed Principle (OCP)

👉 Open for extension, closed for modification.
**Example:** Instead of editing code to add a new payment method, add a new class that implements the same interface.

#### L – Liskov Substitution Principle (LSP)

👉 Subtypes should replace parent types without breaking logic.
**Example:** If `Bird` has `fly()`, then `Penguin` should not extend `Bird` (since penguins can’t fly).

#### I – Interface Segregation Principle (ISP)

👉 Don’t force classes to implement methods they don’t use.
**Example:** Instead of one `Animal` interface with `fly()`, `swim()`, `walk()`,
make smaller interfaces → `Flyable`, `Swimmable`, `Walkable`.

#### D – Dependency Inversion Principle (DIP)

👉 Depend on abstractions, not concrete implementations.
**Example:** Service depends on `PaymentGateway` interface, not PayPal directly.
Makes swapping implementations easier.

💡 **Interview line:**
"I apply SOLID by keeping my services small (SRP), using interfaces for extensibility (OCP, DIP), and avoiding large interfaces (ISP). For example, our PaymentService depends on an interface, so we can easily switch between Stripe and PayPal without touching the core logic."
