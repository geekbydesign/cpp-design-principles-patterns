# Singleton Design Pattern

## 1. Introduction

Singleton is a **Creational Design Pattern** that ensures:

- A class has only one instance within its intended scope.
- A global access point is provided to that instance.
- Object creation is controlled.

### Common use cases

- Logger
- Configuration Manager
- Diagnostic Manager
- Application-wide Resource Registry
- Centralized Event Manager

**Example:** Multiple application modules access the same Logger instance instead of creating separate Logger objects.

---

## 2. Meyers Singleton – Recommended C++17 Implementation

Meyers Singleton uses a **static local variable inside a static member function**.

It is the preferred implementation in modern C++ because it provides lazy initialization and thread-safe initialization without manually implementing mutex locking.

```cpp
#include <iostream>
#include <thread>
#include <vector>

class Singleton
{
private:
    Singleton()
    {
        std::cout << "Singleton created\n";
    }

public:
    ~Singleton() = default;

    // Prevent copying
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    // Prevent moving
    Singleton(Singleton&&) = delete;
    Singleton& operator=(Singleton&&) = delete;

    static Singleton& getInstance()
    {
        static Singleton instance;
        return instance;
    }

    void display() const
    {
        std::cout << "Instance address: " << this << '\n';
    }
};

int main()
{
    std::vector<std::thread> threads;

    for (int i = 0; i < 5; ++i)
    {
        threads.emplace_back([]()
        {
            Singleton& obj = Singleton::getInstance();
            obj.display();
        });
    }

    for (auto& thread : threads)
    {
        thread.join();
    }

    return 0;
}
```

### 2.1 How does it work?

The key statement is:

```cpp
static Singleton instance;
```

A local static variable has static storage duration.

Its properties:

1. It is initialized only when execution first reaches its declaration.
2. It is initialized only once.
3. It remains alive until program termination, subject to the lifetime of its module.
4. Subsequent calls return the same object.

### 2.2 Execution flow

**First call:**

1. `getInstance()` executes.
2. The local static instance has not yet been initialized.
3. The constructor executes.
4. The instance is created.
5. A reference to the instance is returned.

**Subsequent calls:**

1. The instance already exists.
2. The constructor is not executed again.
3. The same object reference is returned.

### 2.3 Why is it thread-safe?

Since C++11, initialization of block-scope static variables is guaranteed to be thread-safe.

If multiple threads call `getInstance()` simultaneously:

- One thread performs initialization.
- Other threads wait for initialization to complete.
- All threads receive the same instance.

No explicit mutex is required for instance initialization.

**Important:** Thread-safe initialization does not make the object's member functions or mutable data automatically thread-safe. Use a mutex or atomics when concurrent access to shared mutable state requires synchronization.

---

## 3. Why delete copy and move operations?

A Singleton must prevent independent duplicate objects.

### Copy constructor

```cpp
Singleton(const Singleton&) = delete;
```

Prevents copy construction:

```cpp
Singleton obj2 = obj1; // Compilation error
```

### Copy assignment

```cpp
Singleton& operator=(const Singleton&) = delete;
```

Prevents copying one instance's state into another.

### Move constructor

```cpp
Singleton(Singleton&&) = delete;
```

Prevents move construction of another object.

### Move assignment

```cpp
Singleton& operator=(Singleton&&) = delete;
```

Prevents move assignment.

**Interview point:** Explicitly delete all four copy/move operations to prevent copying and moving.

---

## 4. Advantages

1. **Single instance:** Controls object creation and provides one shared instance within its intended scope.
2. **Lazy initialization:** The object is created only when first accessed.
3. **Thread-safe initialization:** Guaranteed by C++11 onwards for block-scope static variables.
4. **Global accessibility:** Multiple modules can access the same instance.
5. **Resource coordination:** Useful for centralized application services.

---

## 5. Disadvantages

### 5.1 Global state

Singleton behaves like global state. Multiple modules can access and modify its internal data, making state management difficult.

### 5.2 Tight coupling

Classes directly calling `Singleton::getInstance()` become dependent on the concrete Singleton implementation.

### 5.3 Difficult unit testing

Singleton itself can be unit tested. The difficulty occurs when other classes directly access it:

- Dependencies cannot easily be replaced with mocks.
- The real Singleton implementation may execute during testing.
- Shared state can persist between test cases.

### 5.4 Lifetime management

Static objects can introduce initialization and destruction-order problems, especially when different translation units depend on each other.

### 5.5 Scalability

A Singleton restricts the design to one instance within its intended scope, making multiple independent instances difficult.

---

## 6. Singleton and Dependency Injection

A better approach is to inject dependencies instead of directly accessing Singleton objects inside business logic.

### Without Dependency Injection

```cpp
class OrderService
{
public:
    void createOrder()
    {
        Database::getInstance().saveOrder();
    }
};
```

Problems:

- Hardcoded dependency.
- Difficult to replace Database with a mock.
- Tight coupling.

### With Dependency Injection

```cpp
class IDatabase
{
public:
    virtual ~IDatabase() = default;

    virtual bool saveOrder() = 0;
};

class OrderService
{
private:
    IDatabase& database;

public:
    explicit OrderService(IDatabase& db)
        : database(db)
    {
    }

    void createOrder()
    {
        database.saveOrder();
    }
};
```

### Production code

The application composition root selects the real Singleton implementation and injects it:

```cpp
int main()
{
    IDatabase& db = Database::getInstance();

    OrderService service(db);

    service.createOrder();
}
```

### Unit test code

The test injects a mock implementation:

```cpp
class MockDatabase : public IDatabase
{
public:
    bool saveOrder() override
    {
        return true;
    }
};

void testCreateOrder()
{
    MockDatabase mockDb;

    OrderService service(mockDb);

    service.createOrder();
}
```

**Key takeaway:**

- Production injects the real Singleton instance.
- Unit tests inject a mock implementation.
- Business logic does not directly depend on Singleton.

---

## 7. When to use Singleton?

Use Singleton when:

- The application genuinely requires one shared instance.
- Centralized resource coordination is necessary.
- Instance creation must be controlled.
- The object's lifetime is application-wide.

Avoid Singleton when:

- Multiple independent instances may be required.
- You need easy dependency replacement.
- The class maintains frequently modified shared state.
- Dependency Injection provides a cleaner solution.

---

## 8. Important Interview Questions

1. What is the Singleton design pattern?
2. Why is Singleton classified as a Creational Pattern?
3. What is Meyers Singleton?
4. Why is the constructor private?
5. Why is `getInstance()` static?
6. Why use a static local variable?
7. Is Meyers Singleton thread-safe in C++11?
8. Does thread-safe initialization guarantee thread-safe member functions?
9. Why delete copy and move constructors?
10. What is the static initialization order problem?
11. Why can Singleton make unit testing difficult?
12. How does Dependency Injection solve Singleton coupling?
13. Can Singleton be shared across multiple processes?
14. What are the disadvantages of Singleton?

---

## 9. Quick Revision

| Concept | Key point |
|---|---|
| Pattern type | Creational |
| Recommended implementation | Meyers Singleton |
| Constructor | Private |
| Instance | Static local variable |
| Accessor | Public static function |
| Initialization | Lazy |
| Thread safety | Initialization guaranteed since C++11 |
| Copy operations | Deleted |
| Move operations | Deleted |
| Main advantage | Controlled single instance |
| Main disadvantage | Global state and tight coupling |
| Testing solution | Dependency Injection |

### Most important code to remember

```cpp
static Singleton& getInstance()
{
    static Singleton instance;
    return instance;
}
```

**Interview takeaway:** Meyers Singleton is the preferred modern C++ implementation because it provides lazy initialization and thread-safe construction with minimal code. However, use Singleton carefully because global state and hidden dependencies can negatively affect maintainability and testability.
