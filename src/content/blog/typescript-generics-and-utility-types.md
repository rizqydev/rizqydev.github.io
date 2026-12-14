---
title: 'Mastering TypeScript Generics and Utility Types'
description: 'Learn how to write reusable, flexible, and type-safe code using TypeScript Generics and built-in utility types like Partial, Pick, Omit, and Record.'
pubDate: '2026-12-14'
categories: ['typescript', 'generics', 'types']
language: en
---

# Mastering TypeScript Generics and Utility Types

TypeScript is powerful because of its static type system, but rigid types can sometimes slow you down if you want to write reusable code. That's where **Generics** and **Utility Types** come in. They allow you to write flexible, DRY (Don't Repeat Yourself) code without sacrificing type safety.

---

## 1. Generics: Reusable Type-Safe Components

Generics allow you to pass types as parameters to functions, interfaces, and classes. Think of a generic as a **variable for types**.

### Why Generics?
If you use `any`, you lose type safety and IDE autocomplete. If you hardcode specific types, you duplicate code. Generics let you capture the type passed in and enforce it throughout your code.

### Generic Functions

```typescript
// Without generics (uses 'any', losing type safety)
function identity(arg: any): any {
  return arg;
}

// With generics (<T> acts as a placeholder for the type)
function identity<T>(arg: T): T {
  return arg;
}

const num = identity<number>(42); // Explicitly typed as number
const str = identity('hello');     // Inferred as string
```

### Generic Interfaces

```typescript
interface ApiResponse<T> {
  data: T;
  status: number;
  message?: string;
}

interface User {
  id: number;
  name: string;
}

// Using the generic interface with User
const response: ApiResponse<User> = {
  data: { id: 1, name: 'Alice' },
  status: 200,
};
```

---

## 2. Built-in Utility Types

TypeScript provides several built-in utility types to transform existing types without rewriting them. Here are the most commonly used ones:

### 1. `Partial<T>`
Makes all properties in `T` optional (`?`).
```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

// { id?: number; name?: string; email?: string }
type UpdateUserDto = Partial<User>;
```

### 2. `Required<T>`
Makes all properties in `T` required (the opposite of `Partial`).
```typescript
interface Config {
  host?: string;
  port?: number;
}

type StrictConfig = Required<Config>; // { host: string; port: number }
```

### 3. `Readonly<T>`
Makes all properties in `T` immutable.
```typescript
interface Todo {
  title: string;
}

const todo: Readonly<Todo> = { title: 'Learn TS' };
// todo.title = 'New Title'; // Error: Cannot assign to 'title' because it is read-only.
```

### 4. `Pick<T, K>`
Constructs a type by picking a set of properties `K` from `T`.
```typescript
interface User {
  id: number;
  name: string;
  email: string;
  passwordHash: string;
}

// Only keeps id and name
type UserProfile = Pick<User, 'id' | 'name'>;
```

### 5. `Omit<T, K>`
Constructs a type by picking all properties from `T` and removing `K`.
```typescript
// Keeps everything except passwordHash
type PublicUser = Omit<User, 'passwordHash'>;
```

### 6. `Record<K, T>`
Constructs an object type whose property keys are `K` and whose property values are `T`.
```typescript
type Role = 'admin' | 'editor' | 'viewer';

type RolePermissions = Record<Role, string[]>;

const permissions: RolePermissions = {
  admin: ['read', 'write', 'delete'],
  editor: ['read', 'write'],
  viewer: ['read'],
};
```

---

## Summary

- **Generics (`<T>`)** let you write flexible, reusable functions, interfaces, and classes while maintaining strict type safety.
- **Utility Types** (`Partial`, `Pick`, `Omit`, `Record`, etc.) save you from writing repetitive type definitions by transforming existing types cleanly.
