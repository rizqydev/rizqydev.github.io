---
title: 'Mastering TypeScript: Conditional and Mapped Types Demystified'
description: 'Learn how to master advanced TypeScript metaprogramming with conditional types, distributive types, mapped types, key remapping, and modifiers.'
pubDate: '2026-12-21'
categories: ['typescript', 'types', 'advanced']
language: en
---

# Mastering TypeScript: Conditional and Mapped Types Demystified

TypeScript’s type system is essentially a programming language executed at compile-time. Two of its most powerful metaprogramming features are **Conditional Types** and **Mapped Types**. Together, they let you transform, filter, and adapt types dynamically.

---

## 1. Conditional Types: Type-Level `if` Statements

A conditional type selects one of two possible types based on a condition, using the familiar ternary syntax:

```ts
T extends U ? X : Y
```

### Example: Checking Subtypes
```ts
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false
```

### The Magic: Distributive Conditional Types
When a conditional type operates on a generic type parameter that is a union, TypeScript automatically distributes over that union.

```ts
type ToArray<T> = T extends any ? T[] : never;

// Evaluates to: string[] | number[] | boolean[]
type StrNumBoolArrays = ToArray<string | number | boolean>;
```

---

## 2. Mapped Types: Transforming Object Shapes

Mapped types let you iterate over the keys of an existing object type to create a new one, using `keyof` and `in`.

### Example: Building Custom Utility Types
```ts
// Recreates Partial<T>
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

// Convert all property values to booleans
type Flags<T> = {
  [K in keyof T]: boolean;
};
```

### Modifiers: Adding and Removing
You can prefix modifiers with `+` (default) or `-` to add or strip `readonly` and optional (`?`) flags:

```ts
// Strip readonly from all properties
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};

// Make all properties required
type Strict<T> = {
  [K in keyof T]-?: T[K];
};
```

---

## 3. Combining Both: Key Remapping & Filtering

Real-world TypeScript power comes when you combine conditional types inside mapped types using key remapping (`as` clause).

Here is how you can filter an object type to keep only properties whose values are strings:

```ts
type OnlyStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

type User = {
  id: number;
  name: string;
  email: string;
  isActive: boolean;
};

type UserStringsOnly = OnlyStrings<User>;
// Result: { name: string; email: string; }
```

---

## Summary
- **Conditional Types** (`T extends U ? X : Y`) decide types dynamically and distribute over unions.
- **Mapped Types** (`{ [K in keyof T]: ... }`) iterate over keys to reshape object structures.
- **Combined** with key remapping, they allow you to build precise types tailored to your application's exact domain rules.
