---
title: Feature Envy Code Smell
impact: MEDIUM
impactDescription: Method more interested in another class than its own
tags: smell, refactoring, move-method, encapsulation
---

## Feature Envy Code Smell

**Impact: MEDIUM**

A method accesses data from another object more than its own. It "envies" the features of another class.

**Symptoms:**
- Method calls many getters on another object
- Method uses more of another class's data
- Logic belongs with the data it operates on

**Refactoring: Move Method**

Move the method to the class it's most interested in.

```typescript
// ❌ Feature envy
class OrderProcessor {
  calculateShipping(order: Order): number {
    // ❌ Envies Order class - uses order's data heavily
    let cost = 0;
    if (order.getItems().length > 10) cost += 5;
    if (order.getTotalWeight() > 50) cost += 10;
    if (order.getShippingAddress().isInternational()) cost += 20;
    return cost;
  }
}

// ✅ Move to where data lives
class Order {
  calculateShipping(): number {
    // ✅ Directly access own data
    let cost = 0;
    if (this.items.length > 10) cost += 5;
    if (this.totalWeight > 50) cost += 10;
    if (this.shippingAddress.isInternational()) cost += 20;
    return cost;
  }
}
```

Reference: [Refactoring - Feature Envy](https://refactoring.guru/smells/feature-envy)
