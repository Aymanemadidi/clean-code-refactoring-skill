---
title: Long Method Code Smell
impact: HIGH
impactDescription: Methods > 30 lines likely do too much
tags: smell, refactoring, methods, extract-method
---

## Long Method Code Smell

**Impact: HIGH**

Long methods are one of the most common code smells. If a method is more than ~30 lines, it's probably doing too much.

**Symptoms:**
- Method > 30 lines
- Hard to name without "and"
- Multiple levels of indentation (> 2)
- Lots of comments explaining sections
- Hard to understand at a glance

**Refactoring: Extract Method**

Break long method into smaller, well-named methods.

```typescript
// ❌ 50-line method
async processOrder(orderId: number) {
  // Fetch order
  const order = await this.db...
  // Validate order
  if (!order) throw...
  // Calculate total
  let total = 0;
  for (const item of order.items) {
    total += item.price * item.quantity;
  }
  // Apply discounts
  // ... 20 more lines
}

// ✅ Extracted into focused methods
async processOrder(orderId: number) {
  const order = await this.fetchOrder(orderId);
  this.validateOrder(order);
  const total = this.calculateTotal(order);
  await this.applyDiscounts(order, total);
}
```

Reference: [Refactoring - Long Method](https://refactoring.guru/smells/long-method)
