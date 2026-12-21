---
title: 'Design Patterns: The Factory Method Pattern in TypeScript'
description: 'Learn how to decouple object creation from your core business logic using the Factory Method design pattern in TypeScript.'
pubDate: '2026-12-21'
categories: ['design-patterns', 'typescript', 'architecture']
language: en
---

# Design Patterns: The Factory Method Pattern in TypeScript

The **Factory Method pattern** is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses or factory functions to alter the exact type of objects that will be created.

---

## The Problem It Solves

Imagine you are building a logistics application that currently handles trucks. Your code is tightly coupled to `Truck` classes:

```ts
// Tightly coupled to concrete classes
class LogisticsApp {
  public planDelivery() {
    const transport = new Truck();
    transport.deliver();
  }
}
```

Now, your business expands to include ships and drones. Suddenly, your core logic (`planDelivery`) has to know about every single transport type and use massive `if/else` statements. This violates the **Open/Closed Principle**.

---

## How Factory Method Works

The Factory Method pattern delegates object creation to a specialized method (the "factory method") inside an abstract creator class. Subclasses override this method to return specific products.

### TypeScript Implementation

```ts
// 1. The Product Interface
interface Transport {
  deliver(): void;
}

// 2. Concrete Products
class Truck implements Transport {
  deliver() { console.log("Delivering by land in a truck 🚚"); }
}

class Ship implements Transport {
  deliver() { console.log("Delivering by sea in a ship 🚢"); }
}

// 3. The Creator (Abstract Class)
abstract class Logistics {
  // This is the Factory Method!
  abstract createTransport(): Transport;

  public planDelivery(): void {
    const transport = this.createTransport();
    transport.deliver();
  }
}

// 4. Concrete Creators
class RoadLogistics extends Logistics {
  createTransport(): Transport {
    return new Truck();
  }
}

class SeaLogistics extends Logistics {
  createTransport(): Transport {
    return new Ship();
  }
}

// Usage
function runApp(logistics: Logistics) {
  logistics.planDelivery();
}

console.log("App: Launched with Road Logistics.");
runApp(new RoadLogistics()); 
// Output: Delivering by land in a truck 🚚

console.log("App: Launched with Sea Logistics.");
runApp(new SeaLogistics()); 
// Output: Delivering by sea in a ship 🚢
```

---

## When to Use It
- **Unknown Product Types:** When you don't know beforehand the exact types and dependencies of the objects your code should work with.
- **Library/Framework Extensibility:** When you want to allow users of your framework or library to extend its internal components.
- **Code Decoupling:** To centralize object creation logic in one place rather than scattering `new` statements across your codebase.

---
