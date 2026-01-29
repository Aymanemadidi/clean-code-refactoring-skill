---
title: Use Descriptive Names That Reveal Intent
impact: HIGH
impactDescription: Names should answer why it exists, what it does, and how it's used
tags: naming, intent, clarity, self-documenting
---

## Use Descriptive Names That Reveal Intent

**Impact: HIGH**

Choose names that reveal intent. The name should tell you why it exists, what it does, and how it's used. If a name requires a comment, the name doesn't reveal its intent.

**Incorrect:**

```typescript
const d: number; // elapsed time in days ❌ Needs comment

function getData(): any[] { } // ❌ What data?

let temp: Product; // ❌ temp what?
```

**Correct:**

```typescript
const elapsedTimeInDays: number; // ✅ Self-explanatory

function getActiveProducts(): Product[] { } // ✅ Clear

let selectedProduct: Product; // ✅ Reveals purpose
```

Reference: [Clean Code - Meaningful Names](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
