---
title: 'TypeScript: When to Use unknown vs any (And Why It Matters)'
description: 'Understand the critical differences between any and unknown in TypeScript, why any is dangerous, and how unknown enforces type safety through narrowing.'
pubDate: '2026-12-21'
categories: ['typescript', 'types', 'best-practices']
language: en
---

# TypeScript: When to Use `unknown` vs `any` (And Why It Matters)

When dealing with values whose types aren't known ahead of time—such as API responses, JSON parsing, or dynamic event handlers—TypeScript developers often reach for `any`. However, using `any` completely disables the type checker. 

Enter **`unknown`**: TypeScript’s type-safe alternative.

---

## 1. `any`: The Type-System Escape Hatch

`any` tells TypeScript to completely turn off type checking for that value.

- **Behavior:** You can assign anything to `any`, and you can perform *any* operation on it without raising a compiler error.
- **Risk:** It silences the compiler, masking potential bugs that will crash your app at runtime.

```ts
let data: any = "hello";
data.nonExistentMethod(); // Compiles fine, crashes at runtime!
```

---

## 2. `unknown`: The Type-Safe Counterpart

`unknown` represents any value, but it forces you to prove what the type is before you can do anything with it.

- **Behavior:** You can assign *anything* to `unknown`, but you **cannot** access properties, call methods, or assign it to a typed variable without first narrowing its type.
- **Benefit:** It guarantees type safety at compile time.

```ts
let data: unknown = JSON.parse(responseString);

// ❌ Error: Object is of type 'unknown'.
// console.log(data.name);

// ✅ Correct: Narrowing the type first
if (typeof data === "object" && data !== null && "name" in data) {
  console.log((data as { name: string }).name); // Safe!
}
```

---

## Summary: Quick Comparison

| Feature | `any` | `unknown` |
| :--- | :--- | :--- |
| **Type Safety** | Opts out completely (`YOLO` mode) | Enforces type checking & narrowing |
| **Operations** | Anything allowed | Nothing allowed until narrowed |
| **Assignment** | Can be assigned to any type | Cannot be assigned to specific types without checks |

### Rule of Thumb
- Avoid `any` whenever possible. It defeats the purpose of TypeScript.
- Use `unknown` for dynamic data (API payloads, JSON, third-party inputs) and validate or narrow the shape before using it.

---
