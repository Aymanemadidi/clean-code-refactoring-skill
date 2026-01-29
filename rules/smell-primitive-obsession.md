---
title: Primitive Obsession Code Smell
impact: MEDIUM
impactDescription: Using primitives instead of small domain objects
tags: smell, domain-modeling, value-objects, types
---

## Primitive Obsession Code Smell

**Impact: MEDIUM**

Using primitive data types (string, number) instead of small objects for domain concepts.

**Symptoms:**
- Strings for email, phone, zip code
- Numbers for money, temperature
- Validation scattered everywhere
- No domain meaning in type system

**Refactoring: Replace Primitive with Object**

```typescript
// ❌ Primitive obsession
let email: string = "user@example.com";
let price: number = 19.99;

// Validation scattered
function validateEmail(email: string) { }
function formatEmail(email: string) { }

// ✅ Domain objects
class Email {
  constructor(private value: string) {
    if (!this.isValid(value)) throw new Error('Invalid email');
  }

  private isValid(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  toString(): string { return this.value; }
}

class Money {
  constructor(
    private amount: number,
    private currency: string = 'USD'
  ) {}

  add(other: Money): Money {
    if (this.currency !== other.currency) throw new Error('Currency mismatch');
    return new Money(this.amount + other.amount, this.currency);
  }
}

// Usage
const customerEmail = new Email("user@example.com"); // ✅ Validated
const productPrice = new Money(19.99, 'USD'); // ✅ Type-safe
```

Reference: [Refactoring - Primitive Obsession](https://refactoring.guru/smells/primitive-obsession)
