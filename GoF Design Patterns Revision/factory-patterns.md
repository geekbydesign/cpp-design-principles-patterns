# Factory Patterns – Simple Factory and Factory Method (C++17)

## 1. Introduction

Factory patterns are **Creational Design Patterns**. They separate object creation from the code that uses the objects.

This note covers:

1. **Simple Factory** – a single factory creates different concrete products based on input.
2. **Factory Method** – concrete creator classes override a factory method to decide which product to create.

> Simple Factory is a commonly used design idiom, but it is not one of the original GoF 23 design patterns. Factory Method is a GoF design pattern.

### When are they useful?

- The concrete object type is selected at runtime.
- Object creation logic is repeated or becoming complex.
- Client code should work with an interface rather than concrete classes.
- New product implementations may be introduced.

Example: An application supports Email, SMS and Push notifications.

---

# Part 1 – Simple Factory

## 2. What is Simple Factory?

Simple Factory centralizes object creation in one factory class or function.

The client provides a type or parameter, and the factory decides which concrete object to create.

### 2.1 C++17 implementation

#### Step 1: Define the Product interface

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <string>

class INotification
{
public:
    virtual ~INotification() = default;

    virtual void send(const std::string& message) = 0;
};
```

#### Step 2: Implement concrete products

```cpp
class EmailNotification : public INotification
{
public:
    void send(const std::string& message) override
    {
        std::cout << "Email: " << message << '\n';
    }
};

class SMSNotification : public INotification
{
public:
    void send(const std::string& message) override
    {
        std::cout << "SMS: " << message << '\n';
    }
};

class PushNotification : public INotification
{
public:
    void send(const std::string& message) override
    {
        std::cout << "Push: " << message << '\n';
    }
};
```

#### Step 3: Implement the Simple Factory

```cpp
class NotificationFactory
{
public:
    static std::unique_ptr<INotification>
    createNotification(const std::string& type)
    {
        if (type == "EMAIL")
        {
            return std::make_unique<EmailNotification>();
        }

        if (type == "SMS")
        {
            return std::make_unique<SMSNotification>();
        }

        if (type == "PUSH")
        {
            return std::make_unique<PushNotification>();
        }

        throw std::invalid_argument("Unknown notification type");
    }
};
```

#### Step 4: Client code

```cpp
void sendNotification(const std::string& type,
                      const std::string& message)
{
    auto notification =
        NotificationFactory::createNotification(type);

    notification->send(message);
}

int main()
{
    sendNotification("EMAIL", "Order confirmed");
    sendNotification("SMS", "Payment received");
    sendNotification("PUSH", "Delivery dispatched");

    return 0;
}
```

### Output

```text
Email: Order confirmed
SMS: Payment received
Push: Delivery dispatched
```

### 2.2 How does it work?

1. Client calls `NotificationFactory::createNotification()` with a type.
2. Factory checks the requested type.
3. Factory creates the corresponding concrete product.
4. Factory returns it as `std::unique_ptr<INotification>`.
5. Client uses the object through the `INotification` interface.
6. The object is automatically destroyed when the owning `unique_ptr` goes out of scope.

### 2.3 Advantages

- Centralizes object creation.
- Keeps concrete product construction out of client code.
- Simple to understand and implement.
- Useful when the number of product types is small and stable.

### 2.4 Disadvantages

- The factory contains conditional logic.
- Adding a new product requires modifying the factory.
- The factory can become large as product types increase.
- It can violate the Open/Closed Principle when frequent changes to product selection are required.

---

# Part 2 – Factory Method

## 3. What is Factory Method?

Factory Method is a **GoF Creational Design Pattern** that defines a method for creating a product, while allowing concrete creator subclasses to decide which product to instantiate.

Instead of one factory containing all product-selection logic, each concrete factory is responsible for creating a particular product.

## 4. Factory Method – C++17 implementation

The following example uses the same notification domain.

### Step 1: Define the Product interface

```cpp
#include <iostream>
#include <memory>
#include <string>

class INotification
{
public:
    virtual ~INotification() = default;

    virtual void send(const std::string& message) = 0;
};
```

### Step 2: Implement concrete products

```cpp
class EmailNotification : public INotification
{
public:
    void send(const std::string& message) override
    {
        std::cout << "Email: " << message << '\n';
    }
};

class SMSNotification : public INotification
{
public:
    void send(const std::string& message) override
    {
        std::cout << "SMS: " << message << '\n';
    }
};
```

### Step 3: Define the Creator interface

The Creator declares the factory method.

```cpp
class NotificationFactory
{
public:
    virtual ~NotificationFactory() = default;

    virtual std::unique_ptr<INotification>
    createNotification() const = 0;
};
```

### Step 4: Implement concrete creators

Each concrete creator overrides the factory method and decides which product to create.

```cpp
class EmailNotificationFactory : public NotificationFactory
{
public:
    std::unique_ptr<INotification>
    createNotification() const override
    {
        return std::make_unique<EmailNotification>();
    }
};

class SMSNotificationFactory : public NotificationFactory
{
public:
    std::unique_ptr<INotification>
    createNotification() const override
    {
        return std::make_unique<SMSNotification>();
    }
};
```

### Step 5: Client code

```cpp
void sendNotification(const NotificationFactory& factory,
                      const std::string& message)
{
    auto notification = factory.createNotification();

    notification->send(message);
}

int main()
{
    EmailNotificationFactory emailFactory;
    SMSNotificationFactory smsFactory;

    sendNotification(emailFactory, "Order confirmed");
    sendNotification(smsFactory, "Payment received");

    return 0;
}
```

### Output

```text
Email: Order confirmed
SMS: Payment received
```

## 5. How does Factory Method work?

Factory Method has four main participants:

| Participant | Responsibility |
|---|---|
| Product | Common interface for created objects |
| Concrete Product | Actual product implementation |
| Creator | Declares the factory method |
| Concrete Creator | Overrides the factory method to create a specific product |

### Execution flow

1. Client receives or selects a concrete factory.
2. Client calls `createNotification()`.
3. The concrete factory creates its specific product.
4. Factory returns the product through `std::unique_ptr<INotification>`.
5. Client uses the product through the common interface.
6. The product is automatically destroyed when its owning `unique_ptr` goes out of scope.

**Important:** Client code does not need to know which concrete product was created.

## 6. Advantages

- **Loose coupling:** Client code depends on abstractions rather than concrete product classes.
- **Extensibility:** New product types can be added with new concrete creators.
- **Separation of responsibilities:** Product creation is separated from business logic.
- **Testability:** Factories and products can be substituted with test implementations.
- **Maintainability:** Creation logic is distributed among concrete creators.

## 7. Disadvantages

- **More classes:** Each product type may require a corresponding concrete creator.
- **Additional complexity:** The pattern introduces interfaces and inheritance.
- **Overengineering:** It may be unnecessary when object creation is simple and unlikely to change.
- **Factory selection:** The application still needs a mechanism to select the appropriate concrete creator.

---

# Part 3 – Comparison and Interview Notes

## 8. Simple Factory vs Factory Method

| Simple Factory | Factory Method |
|---|---|
| Usually one factory class or function | Creator interface with concrete creators |
| Often uses `if-else` or `switch` to select products | Subclasses override the factory method |
| Not generally considered a GoF pattern by itself | GoF Creational Design Pattern |
| Adding a product usually modifies the factory | A new product can be introduced with a new concrete creator |
| Simpler and requires fewer classes | More extensible, but introduces more classes |
| Good for a small, stable set of product types | Useful when creation needs to vary through creator subclasses |

### Key distinction

**Simple Factory:** The factory itself decides which concrete object to create based on input.

**Factory Method:** The concrete creator subclass decides which concrete object to create by overriding the factory method.

## 9. Factory Method vs Abstract Factory

| Factory Method | Abstract Factory |
|---|---|
| Creates a product through a factory method | Creates families of related products |
| Usually focuses on one product hierarchy | Usually coordinates multiple related product hierarchies |
| Uses creator inheritance and method overriding | Uses an abstract factory interface with multiple creation methods |
| Focuses on delegating creation to subclasses | Focuses on creating compatible product families |

Example:

- Factory Method: Create an Email or SMS notification.
- Abstract Factory: Create a family of UI components such as Button, Checkbox and TextBox for different platforms.

## 10. Where are factory patterns used?

### 10.1 Notification systems

Create Email, SMS or Push notification objects based on the selected provider.

### 10.2 Database drivers

Create different database connection implementations through a common interface.

### 10.3 File processing

Create CSV, JSON or XML file processors through a common product interface.

### 10.4 Platform-specific components

Create Windows, Linux or embedded-platform implementations without exposing concrete classes to client logic.

### 10.5 Medical device software

Create different sensor communication or hardware-interface implementations while allowing higher-level modules to work with a common interface.

---

## 11. Interview Questions

1. What is Simple Factory?
2. Is Simple Factory one of the original GoF design patterns?
3. What is Factory Method?
4. Why is Factory Method a Creational Pattern?
5. What problem does Factory Method solve?
6. What are Product, Concrete Product, Creator and Concrete Creator?
7. Why does a factory method return an interface or base-class smart pointer?
8. Why use `std::unique_ptr` for factory-created objects?
9. How does Factory Method support the Open/Closed Principle?
10. What is the difference between Simple Factory and Factory Method?
11. What is the difference between Factory Method and Abstract Factory?
12. When should Factory Method be avoided?
13. How would you unit test a class that uses a factory?
14. Can Factory Method be implemented without inheritance?

---

## 12. Quick Revision

| Concept | Simple Factory | Factory Method |
|---|---|---|
| Pattern category | Factory idiom | Creational GoF pattern |
| Creation decision | Central factory | Concrete creator |
| Selection mechanism | Input and conditional logic | Method overriding |
| Number of factory classes | Usually one | Creator plus concrete creators |
| Extensibility | Modify existing factory | Add concrete creator |
| Complexity | Lower | Higher |
| Best suited for | Small, stable product sets | Varying creation behavior |

### Most important concepts to remember

**Simple Factory:** Centralizes object creation in one factory that selects the concrete product based on input.

**Factory Method:** Delegates object creation to concrete creator subclasses, allowing client code to work with product abstractions rather than depending directly on concrete product classes.
