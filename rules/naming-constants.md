---
title: Replace Magic Numbers with Named Constants
impact: MEDIUM
impactDescription: Named constants make code self-documenting and prevent errors
tags: naming, constants, magic-numbers, readability, maintainability
---

## Replace Magic Numbers with Named Constants

**Impact: MEDIUM**

Replace literal numbers with named constants that explain their meaning. Magic numbers force readers to guess what they represent.

**Why this matters:** When you see `1000 * 60 * 60 * 24`, you have to calculate that it's milliseconds in a day. When you see `DAY_IN_MS`, you know immediately. Constants also prevent typos - if you use the literal in 10 places and mistype it once, you have a bug.

**Incorrect (magic numbers):**

```typescript
public async handleSeasonalProduct(product: Product): Promise<void> {
  const currentDate = new Date();

  // ❌ What does this calculation mean? Reader must decode it
  if (new Date(currentDate.getTime() + (product.leadTime * 1000 * 60 * 60 * 24)) > product.seasonEndDate!) {
    this.notificationService.sendOutOfStockNotification(product.name);
    product.available = 0;
    await this.database.update(products).set(product).where(eq(products.id, product.id));
  }

  // ❌ Same magic number repeated elsewhere - DRY violation
  const estimatedDelivery = new Date(currentDate.getTime() + (product.leadTime * 1000 * 60 * 60 * 24));
}

// ❌ Test file has same magic number - if value changes, must update everywhere
describe('handleSeasonalProduct', () => {
  const product: Product = {
    seasonEndDate: new Date(now.getTime() + (20 * 1000 * 60 * 60 * 24)), // ❌
    seasonStartDate: new Date(now.getTime() - (10 * 1000 * 60 * 60 * 24)), // ❌
  };
});
```

**Correct (named constants):**

```typescript
// ✅ Module-level constant with clear name
const DAY_IN_MS = 1000 * 60 * 60 * 24;

export class ProductService {
  public async handleSeasonalProduct(product: Product): Promise<void> {
    const currentDate = new Date();

    // ✅ Calculation is now self-documenting
    const estimatedDelivery = new Date(currentDate.getTime() + (product.leadTime * DAY_IN_MS));

    if (estimatedDelivery > product.seasonEndDate!) {
      await this.markAsOutOfStock(product);
    }
  }
}

// ✅ Test file uses same constant - single source of truth
describe('handleSeasonalProduct', () => {
  const DAY_MS = 1000 * 60 * 60 * 24;

  const product: Product = {
    seasonEndDate: new Date(now.getTime() + (20 * DAY_MS)), // ✅ Clear intent
    seasonStartDate: new Date(now.getTime() - (10 * DAY_MS)), // ✅ Clear intent
  };
});
```

**Better: Define constants at module level:**

```typescript
// ✅ Constants at top of file
const DAY_IN_MS = 1000 * 60 * 60 * 24;
const HOUR_IN_MS = 1000 * 60 * 60;
const MINUTE_IN_MS = 1000 * 60;

// ✅ Or even better - create a time utilities module
// src/utils/time-constants.ts
export const TIME = {
  SECOND_MS: 1000,
  MINUTE_MS: 1000 * 60,
  HOUR_MS: 1000 * 60 * 60,
  DAY_MS: 1000 * 60 * 60 * 24,
  WEEK_MS: 1000 * 60 * 60 * 24 * 7,
} as const;

// Usage:
const estimatedDelivery = new Date(currentDate.getTime() + (product.leadTime * TIME.DAY_MS));
```

**Common magic numbers to replace:**

```typescript
// ❌ HTTP status codes
if (response.status === 404) { ... }
// ✅
const HTTP_STATUS = { NOT_FOUND: 404, OK: 200, UNAUTHORIZED: 401 };
if (response.status === HTTP_STATUS.NOT_FOUND) { ... }

// ❌ Array indices
if (parts[0] && parts[1]) { ... }
// ✅
const [firstName, lastName] = parts;
if (firstName && lastName) { ... }

// ❌ Percentages
const tax = price * 0.15;
// ✅
const TAX_RATE = 0.15;
const tax = price * TAX_RATE;

// ❌ Buffer sizes
const buffer = new Array(256);
// ✅
const DEFAULT_BUFFER_SIZE = 256;
const buffer = new Array(DEFAULT_BUFFER_SIZE);
```

**When NOT to use constants:**
- Numbers that are obviously 0 or 1: `array.length > 0`
- Mathematical constants already named: `Math.PI`
- Loop indices: `for (let i = 0; i < n; i++)`

**Benefits:**
- **Readability:** Intent is clear from name
- **Maintainability:** Change value in one place
- **Type safety:** Can export and reuse
- **No typos:** Misspell constant name → compiler error

Reference: [Clean Code - Meaningful Names](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
