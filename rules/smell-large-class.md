---
title: Large Class Code Smell
impact: HIGH
impactDescription: Classes with too many responsibilities
tags: smell, srp, classes, refactoring
---

## Large Class Code Smell

**Impact: HIGH**

When a class tries to do too much, it becomes a Large Class. Measured by responsibilities, not lines.

**Symptoms:**
- Too many instance variables (> 10)
- Too many methods (> 15)
- Hard to name without "Manager" or "Handler"
- Low cohesion - methods don't use same variables

**Refactoring: Extract Class**

Split into focused classes with single responsibilities.

```typescript
// ❌ Large class doing everything
class ProductManager {
  // CRUD + Inventory + Orders + Pricing + Notifications
}

// ✅ Split into focused classes
class ProductRepository { /* CRUD */ }
class InventoryService { /* Stock management */ }
class OrderProcessor { /* Order handling */ }
class PricingService { /* Price calculation */ }
class NotificationService { /* Alerts */ }
```

Reference: [Refactoring - Large Class](https://refactoring.guru/smells/large-class)
