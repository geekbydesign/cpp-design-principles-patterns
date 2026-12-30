# Abstract Factory Design Pattern (C++17)

## 1. Introduction

**Abstract Factory** is a **Creational Design Pattern** that provides an interface for creating **families of related objects** without specifying their concrete classes.

The main purpose is to ensure that related products are created together and remain compatible.

### Example

Imagine an application supporting Windows and Linux UI themes.

Each platform provides a family of UI components:

- Button
- Checkbox

The application should create Windows components together or Linux components together. It should not accidentally mix products from different platforms.

### When to use it

Use Abstract Factory when:

- The application needs families of related products.
- Products from the same family must be compatible.
- The concrete product family is selected at runtime.
- Client code should not depend on concrete product classes.

---

## 2. Abstract Factory – Recommended C++17 Implementation

We will implement a cross-platform UI factory that creates Buttons and Checkboxes for Windows or Linux.

### Step 1: Define abstract product interfaces

Each type of product has its own interface.

```cpp
#include <iostream>
#include <memory>
#include <string>

class IButton
{
public:
    virtual ~IButton() = default;

    virtual void render() const = 0;
};

class ICheckbox
{
public:
    virtual ~ICheckbox() = default;

    virtual void render() const = 0;
};
```

These interfaces define what each product can do without specifying how it is implemented.

### Step 2: Implement concrete products

Create a Windows family:

```cpp
class WindowsButton : public IButton
{
public:
    void render() const override
    {
        std::cout << "Rendering Windows Button\n";
    }
};

class WindowsCheckbox : public ICheckbox
{
public:
    void render() const override
    {
        std::cout << "Rendering Windows Checkbox\n";
    }
};
```

Create a Linux family:

```cpp
class LinuxButton : public IButton
{
public:
    void render() const override
    {
        std::cout << "Rendering Linux Button\n";
    }
};

class LinuxCheckbox : public ICheckbox
{
public:
    void render() const override
    {
        std::cout << "Rendering Linux Checkbox\n";
    }
};
```

There are two product types (`IButton` and `ICheckbox`) and two concrete implementations for each platform.

### Step 3: Define the Abstract Factory interface

The Abstract Factory declares creation methods for every product in the family.

```cpp
class IUIFactory
{
public:
    virtual ~IUIFactory() = default;

    virtual std::unique_ptr<IButton> createButton() const = 0;

    virtual std::unique_ptr<ICheckbox> createCheckbox() const = 0;
};
```

The factory returns interface pointers, so client code does not need to know the concrete product classes.

### Step 4: Implement concrete factories

Each concrete factory creates products belonging to one family.

```cpp
class WindowsUIFactory : public IUIFactory
{
public:
    std::unique_ptr<IButton> createButton() const override
    {
        return std::make_unique<WindowsButton>();
    }

    std::unique_ptr<ICheckbox> createCheckbox() const override
    {
        return std::make_unique<WindowsCheckbox>();
    }
};

class LinuxUIFactory : public IUIFactory
{
public:
    std::unique_ptr<IButton> createButton() const override
    {
        return std::make_unique<LinuxButton>();
    }

    std::unique_ptr<ICheckbox> createCheckbox() const override
    {
        return std::make_unique<LinuxCheckbox>();
    }
};
```

### Step 5: Client code

The client receives an abstract factory and creates products through its interface.

```cpp
void renderUI(const IUIFactory& factory)
{
    auto button = factory.createButton();
    auto checkbox = factory.createCheckbox();

    button->render();
    checkbox->render();
}

int main()
{
    WindowsUIFactory windowsFactory;
    LinuxUIFactory linuxFactory;

    std::cout << "Windows UI:\n";
    renderUI(windowsFactory);

    std::cout << "\nLinux UI:\n";
    renderUI(linuxFactory);

    return 0;
}
```

### Output

```text
Windows UI:
Rendering Windows Button
Rendering Windows Checkbox

Linux UI:
Rendering Linux Button
Rendering Linux Checkbox
```

---

## 3. How does it work?

Abstract Factory has four main participants:

| Participant | Responsibility |
|---|---|
| Abstract Product | Defines the interface for a product type |
| Concrete Product | Implements a product for a particular family |
| Abstract Factory | Declares creation methods for related products |
| Concrete Factory | Creates products belonging to one family |

### Execution flow

1. The application selects a concrete factory, such as `WindowsUIFactory`.
2. Client code receives it through the `IUIFactory` interface.
3. Client calls `createButton()` and `createCheckbox()`.
4. The concrete factory creates Windows-specific products.
5. The products are returned through their abstract interfaces.
6. Client uses the products without knowing their concrete classes.
7. `std::unique_ptr` manages their lifetimes automatically.

**Important:** The concrete factory ensures that the products belong to the same family.

---

## 4. Why use Abstract Factory?

Without Abstract Factory, client code may directly create concrete products:

```cpp
auto button = std::make_unique<WindowsButton>();
auto checkbox = std::make_unique<LinuxCheckbox>();
```

This can accidentally mix incompatible product families.

The client also becomes tightly coupled to concrete classes.

With Abstract Factory:

```cpp
renderUI(windowsFactory);
```

The factory creates a consistent family of products. The client works only with abstract interfaces.

---

## 5. Advantages

1. **Product consistency:** Ensures related products are created from the same family.
2. **Loose coupling:** Client code depends on abstract interfaces rather than concrete products.
3. **Easy family replacement:** The application can switch from one product family to another by supplying a different factory.
4. **Centralized creation:** Product creation is grouped within concrete factories.
5. **Testability:** Mock factories and products can be supplied to client code.

---

## 6. Disadvantages

1. **More classes and interfaces:** Each product type and family requires additional abstractions and implementations.
2. **Adding a new product type is expensive:** Adding another product, such as a TextBox, requires changing the abstract factory and every concrete factory.
3. **Additional complexity:** The pattern can be excessive for applications with only a few unrelated objects.
4. **Factory selection still required:** The application must decide which concrete factory to use.

**Important trade-off:** Abstract Factory makes adding a new product family relatively easy, but adding a new product type to every family requires modifying the factory interface and its implementations.

---

## 7. Where to use Abstract Factory?

### 7.1 Cross-platform UI frameworks

Create platform-specific Buttons, Checkboxes, TextBoxes and other UI components.

### 7.2 Database systems

Create compatible families of database connections, commands and transaction objects for different database providers.

### 7.3 Embedded and automotive software

Create compatible families of hardware-specific communication, sensor and platform services for different hardware variants.

### 7.4 Medical device software

Create platform-specific families of sensor interfaces, communication components and hardware abstraction implementations.

### 7.5 Cloud provider integrations

Create related storage, messaging and authentication components for different cloud providers.

---

## 8. Abstract Factory vs Factory Method vs Simple Factory

| Concept | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| Main purpose | Create one of several product types | Delegate product creation to subclasses | Create families of related products |
| Creation mechanism | Conditional logic | Overridden factory method | Multiple factory methods |
| Factory structure | Usually one factory | Creator and concrete creators | Abstract factory and concrete factories |
| Product focus | Usually one product hierarchy | Usually one product hierarchy per method | Multiple related product hierarchies |
| Adding a product family | Usually modify factory logic | Add a suitable concrete creator | Add a concrete factory |
| Adding a product type | Modify factory logic | Depends on the design | Modify abstract factory and all concrete factories |

### Simple examples

- **Simple Factory:** Create an Email or SMS notification based on an input string.
- **Factory Method:** An Email factory creates Email notifications; an SMS factory creates SMS notifications.
- **Abstract Factory:** A Windows factory creates Windows Button and Windows Checkbox; a Linux factory creates Linux Button and Linux Checkbox.

---

## 9. Interview Questions

1. What is Abstract Factory design pattern?
2. Why is Abstract Factory a Creational Pattern?
3. What is a product family?
4. What are Abstract Product and Concrete Product?
5. What are Abstract Factory and Concrete Factory?
6. How does Abstract Factory ensure product consistency?
7. Why does the factory return interface pointers?
8. Why use `std::unique_ptr` for created products?
9. What happens when a new product family is introduced?
10. What happens when a new product type is introduced?
11. What is the difference between Factory Method and Abstract Factory?
12. What is the difference between Simple Factory and Abstract Factory?
13. What are the advantages and disadvantages of Abstract Factory?
14. How would you unit test a client that uses Abstract Factory?

---

## 10. Quick Revision

| Concept | Key point |
|---|---|
| Pattern type | Creational |
| Main objective | Create families of related objects |
| Abstract Product | Product interface |
| Concrete Product | Product implementation |
| Abstract Factory | Declares product creation methods |
| Concrete Factory | Creates one related product family |
| Client dependency | Abstract factory and product interfaces |
| Ownership | `std::unique_ptr` |
| Main advantage | Consistent product families and loose coupling |
| Main disadvantage | Adding a new product type requires changing all factories |

### Most important concept to remember

**Abstract Factory provides an interface for creating families of related objects without exposing their concrete classes to the client.**

The client selects a concrete factory, and that factory creates a consistent family of products.
