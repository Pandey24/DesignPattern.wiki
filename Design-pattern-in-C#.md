## Which design pattern have you used in your project

### 3-tier

3-tier is not a GoF design pattern (like Singleton, Factory, etc.).
It’s a software architecture pattern (or style).
It follows the Layered Architecture pattern where each layer has a specific responsibility:
Presentation Layer → Handles UI (MVC Controllers, Views).
Business Logic Layer (BLL) → Core rules, services.
Data Access Layer (DAL) → Database interaction.

+--------------------+
| Presentation Layer |
+--------------------+
| Business Layer     |
+--------------------+
| Data Layer         |
+--------------------+

### 🔹 N-Tier Architecture

Extension of 3-Tier (Layered Architecture).

Splits application into N logical/physical layers.

Common layers: Presentation, API, Business, Data Access, Logging, Security, etc.

Dependencies flow downward → each layer depends on the one below it.

Primary goal → Separation of concerns + easier deployment (e.g., web server separate from DB server).

Example Flow in ASP.NET Core:
Controller (Presentation) → Service (BLL) → Repository (DAL) → Database

MyEnterpriseApp/
│
├── MyEnterpriseApp.Web          → MVC / Razor Pages (UI Layer)
│   ├── Controllers
│   ├── Views
│   ├── wwwroot
│   └── Program.cs
│
├── MyEnterpriseApp.API          → Web API Layer
│   ├── Controllers
│   └── DTOs
│
├── MyEnterpriseApp.Business     → Business Logic Layer
│   ├── Interfaces
│   ├── Services
│   └── DTOs
│
├── MyEnterpriseApp.Data         → Data Access Layer
│   ├── Entities
│   ├── Repositories
│   └── MyAppDbContext.cs
│
├── MyEnterpriseApp.Logging      → Cross-cutting Concerns
│   └── Logger.cs
│
├── MyEnterpriseApp.Security     → Authentication & Authorization
│   └── JwtAuthService.cs
│
├── MyEnterpriseApp.Common       → Shared Utilities, Helpers
│   └── Extensions.cs
│
└── MyEnterpriseApp.Tests        → Unit & Integration Tests


***

Clean Architecture

Proposed by Robert C. Martin (Uncle Bob).

Inspired by Onion Architecture and Hexagonal Architecture.

Organizes the system into concentric circles:

Core (Entities) → Business rules.

Application (Use Cases) → Orchestrates business logic.

Interface Adapters → Converts between domain and external models (e.g., DTOs, Repositories).

Infrastructure (Frameworks/DB/UI) → EF Core, Web, APIs, external services.

Dependencies flow inward → Outer layers depend on inner layers, never the opposite.

Primary goal → Maintainability, testability, independence from frameworks/DB/UI.

Example Flow in ASP.NET Core:
Controller (Web) → Application Use Case → Domain Entities → Repository Interface → Repository Implementation (EF Core)

   [ Infrastructure (EF, Web, APIs) ]
             ↓
   [ Interface Adapters (Repos, DTOs) ]
             ↓
   [ Application (Use Cases) ]
             ↓
   [ Domain (Entities, Core Rules) ]

***


### What is a design pattern:-
A design pattern is a general, reusable solution to a common problem that occurs during software design and development. It is a template for how to solve a problem that can be used in many different situations.
### Types of design pattern
Design Patterns are categorized mainly into three categories: 
* Creational Design Pattern
* Structural Design Pattern
* Behavioral Design Pattern. 

## Creational Design Pattern
**These patterns focus on object creation and instantiation**. They provide ways to create objects while hiding the creation logic or making the system independent of the object creation process. 
Certainly, here's a list of commonly used design patterns categorized by their purposes, along with simple explanations and real-world examples:

###  Factory Method Pattern:
   - **Why:** Defines an interface for creating objects but lets subclasses decide which class to instantiate.in simple words, it is used when all the 
     object creation and business logic we need to keep at one place.
   - **When:** When you want to create objects with similar behaviors but different implementations.
   - **Problem:** Allows for flexibility in creating objects without specifying the exact class.
   -Example: [Factory Pattern Example of shape](https://github.com/Pandey24/DesignPattern/blob/main/FactoryPattern.cs)
   -Example: [Factory Pattern Example of Animal](https://github.com/Pandey24/DesignPattern/blob/main/FactoryPatternAnimalExample.cs)

### Abstract Factory Pattern:
   - **Why:** Provides an interface for creating families of related or dependent objects.
   - **When:** When you need to create multiple objects that work together, like GUI components.
   - **Problem:** Ensures that related objects are created consistently and are compatible with each other.
   - Example : [Abstract factory Example of Car](https://github.com/Pandey24/DesignPattern/blob/main/AbstractFactoryPattern.cs)
   - Example : [Abstract factory Example of Animal](https://github.com/Pandey24/DesignPattern/blob/main/AbstractFactoryPatternAnimalExample.cs)
### Builder Pattern:
   - **Why:** Separates the construction of a complex object from its representation.
   - **When:** When you need to create complex objects step by step or with various options.
   - **Problem:** Simplifies the object creation process and allows for variations in the object's construction.
   - Example : [Builder factory Example of Computer](https://github.com/Pandey24/DesignPattern/blob/main/BuilderPattern.cs)
### Singleton Pattern:
   - **Why:** Ensures a class has only one instance and provides global access to it.
   - **When:** When you want to restrict an object to a single instance, like a printer queue.
   - **Problem:** Prevents multiple instances of a class from being created, which is helpful for managing shared resources.
  -Example: [Singleton Pattern Example of creating object](https://github.com/Pandey24/DesignPattern/blob/main/SingletonPattern.cs)

### Prototype
**Why:** The Prototype Pattern creates new objects by copying an existing object, known as the prototype, rather than using a constructor.
**Problem:** We need to create multiple similar object with only same object (created oneces)
  -Example: [Prototype Pattern Example of creating multiple similar meals object](https://github.com/Pandey24/DesignPattern/blob/main/PrototypePattern.cs)

## Structural Patterns:
These patterns deal with class and object composition, making it easier to build complex structures from simpler components while keeping the system flexible and efficient.

### Repository pattern 
The Repository Pattern is a design pattern commonly used in software development,  to handle data access and interaction with a data store (e.g., a database). It is part of the architectural design patterns and can be categorized under the Structural Design Patterns.

**Purpose of the Repository Pattern:**
The main purpose of the Repository Pattern is to provide a centralized and abstracted interface to interact with data. It helps decouple the business logic and application from the details of data storage, making the code more maintainable and testable. The Repository Pattern provides a level of abstraction that shields the client code from the underlying data storage implementation, such as a relational database, NoSQL database, or web service.
  -Example: [Repository Pattern Example ](https://github.com/Pandey24/DesignPattern/blob/main/RepositoryPattern.cs)

5. **Adapter Pattern:**
   - **Why:** Allows incompatible interfaces to work together.
   - **When:** When you need to use an existing class with a different interface.
   - **Problem:** Solves the issue of making two different classes work together, like using a European plug with a US socket.

6. **Decorator Pattern:**
   - **Why:** Attaches additional responsibilities to an object dynamically.
   - **When:** When you want to add features to an object without modifying its class.
   - **Problem:** Enhances the behavior of an object without altering its structure.
* Bridge
* Composite
* Façade
* Flyweight
* Proxy

## Behavioral Patterns:
These patterns focus on the communication and interaction between objects, helping them work together in a flexible manner.

7. **Observer Pattern:**
   - **Why:** Defines a one-to-many dependency between objects, so when one object changes, its dependents are notified.
   - **When:** When one object needs to notify others about its state changes, like stock price updates.
   - **Problem:** Keeps objects in sync without them needing to know about each other.

8. **Strategy Pattern:**
   - **Why:** Defines a family of algorithms, encapsulates each one, and makes them interchangeable.
   - **When:** When you want to switch between different algorithms at runtime, like sorting algorithms.
   - **Problem:** Allows flexibility in choosing the right algorithm for a specific task.

9. **Command Pattern:**
   - **Why:** Encapsulates a request as an object, allowing parameterization of clients with queuing, requests, and operations.
   - **When:** When you need to represent requests as objects, like in a remote control.
   - **Problem:** Separates the sender of a request from its receiver, enabling command execution tracking.

10. **State Pattern:**
    - **Why:** Allows an object to alter its behavior when its internal state changes.
    - **When:** When an object can have multiple states, and behavior changes with each state, like a vending machine.
    - **Problem:** Simplifies complex conditional statements by encapsulating state-specific behavior.

* Chain of Responsibility
* Interpreter
* Iterator
* Mediator
* Memento
* Visitor
* Template Method

 









