---
title: 'Design Patterns: The Singleton Pattern in TypeScript'
description: 'Learn when and how to implement the Singleton design pattern in TypeScript, why it is often considered an anti-pattern, and how to use it correctly.'
pubDate: '2026-12-21'
categories: ['design-patterns', 'typescript', 'architecture']
language: en
---

# Design Patterns: The Singleton Pattern in TypeScript

The **Singleton pattern** is one of the most well-known creational design patterns. It ensures that a class has only **one instance** throughout the application lifecycle and provides a global access point to that instance.

---

## How It Works

To create a Singleton, you need:
1. A **private constructor** to prevent external code from using `new`.
2. A **private static property** to hold the single instance.
3. A **public static method** (`getInstance`) that checks if the instance exists, creates it if it doesn't, and returns it.

### TypeScript Implementation

```ts
class ConfigurationManager {
  private static instance: ConfigurationManager;
  private settings: Record<string, string> = {};

  // Private constructor prevents direct `new ConfigurationManager()` calls
  private constructor() {
    // Load default settings
    this.settings = { theme: 'dark', env: 'production' };
  }

  public static getInstance(): ConfigurationManager {
    if (!ConfigurationManager.instance) {
      ConfigurationManager.instance = new ConfigurationManager();
    }
    return ConfigurationManager.instance;
  }

  public get(key: string): string {
    return this.settings[key];
  }

  public set(key: string, value: string): void {
    this.settings[key] = value;
  }
}

// Usage
const config1 = ConfigurationManager.getInstance();
const config2 = ConfigurationManager.getInstance();

console.log(config1 === config2); // true (same instance)
console.log(config1.get('theme')); // 'dark'
```

---

## When to Use It
- **Shared Resource Management:** Managing connections to a database pool, logging services, or hardware device access where concurrent conflicting access must be controlled.
- **Global Configuration:** Storing application-wide settings loaded at startup.

---

## The Catch: Why Singleton Can Be an Anti-Pattern

While simple, Singletons come with trade-offs:
1. **Global State:** They introduce global state into your application, making debugging harder because any part of the codebase can mutate the shared state.
2. **Tight Coupling:** Code that directly calls `Singleton.getInstance()` is tightly coupled to that concrete implementation, making unit testing difficult (mocking static methods is notoriously tricky).

### Rule of Thumb
Use Singletons sparingly. Often, dependency injection containers or simple module-scoped variables in modern JavaScript/TypeScript modules achieve the same singleton behavior with better testability.

---

