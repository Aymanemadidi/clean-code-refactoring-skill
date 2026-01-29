---
title: Eliminate Duplicate Code
impact: CRITICAL
impactDescription: Duplication is the root of all evil in software
tags: smell, duplication, dry, refactoring, maintainability
---

## Eliminate Duplicate Code

**Impact: CRITICAL**

Duplicate code is the root of all evil in software. When the same code appears in more than one place, it means every change must be made in multiple locations. Miss one spot, and you have a bug.

**Why this matters:** Duplication multiplies maintenance cost and creates bugs. When you fix a bug or add a feature, you must remember to update every copy. Duplication violates the DRY principle (Don't Repeat Yourself).

**Incorrect (obvious duplication):**

```typescript
// ❌ Same logic repeated three times
export class ProductService {
  public async processNormalProduct(product: Product): Promise<void> {
    if (product.available > 0) {
      product.available -= 1;
      await this.database.update(products)
        .set(product)
        .where(eq(products.id, product.id)); // ❌ Duplicated
    }
  }

  public async processSeasonalProduct(product: Product): Promise<void> {
    const currentDate = new Date();
    if (currentDate > product.seasonStartDate! &&
        currentDate < product.seasonEndDate! &&
        product.available > 0) {
      product.available -= 1;
      await this.database.update(products)
        .set(product)
        .where(eq(products.id, product.id)); // ❌ Duplicated
    }
  }

  public async processExpirableProduct(product: Product): Promise<void> {
    const currentDate = new Date();
    if (product.available > 0 && product.expiryDate! > currentDate) {
      product.available -= 1;
      await this.database.update(products)
        .set(product)
        .where(eq(products.id, product.id)); // ❌ Duplicated
    }
  }
}
```

**Correct (extract duplicate code):**

```typescript
// ✅ Extract duplicated code into method
export class ProductService {
  public async processNormalProduct(product: Product): Promise<void> {
    if (product.available > 0) {
      await this.decrementStockAndSave(product); // ✅ Reused
    }
  }

  public async processSeasonalProduct(product: Product): Promise<void> {
    if (this.isInSeasonAndAvailable(product)) {
      await this.decrementStockAndSave(product); // ✅ Reused
    }
  }

  public async processExpirableProduct(product: Product): Promise<void> {
    if (this.isAvailableAndNotExpired(product)) {
      await this.decrementStockAndSave(product); // ✅ Reused
    }
  }

  private async decrementStockAndSave(product: Product): Promise<void> {
    product.available -= 1;
    await this.database.update(products)
      .set(product)
      .where(eq(products.id, product.id));
  }
}
```

**Subtle duplication (similar structure, different details):**

```typescript
// ❌ Similar code with slight variations
public async handleSeasonalProduct(product: Product): Promise<void> {
  const currentDate = new Date();

  if (new Date(currentDate.getTime() + (product.leadTime * DAY_IN_MS)) > product.seasonEndDate!) {
    this.notificationService.sendOutOfStockNotification(product.name);
    product.available = 0;
    await this.database.update(products).set(product).where(eq(products.id, product.id));
  } else if (product.seasonStartDate! > currentDate) {
    this.notificationService.sendOutOfStockNotification(product.name);
    product.available = 0; // ❌ Duplicated logic
    await this.database.update(products).set(product).where(eq(products.id, product.id)); // ❌ Duplicated
  } else {
    await this.notifyDelay(product.leadTime, product);
  }
}

// ✅ Extract common behavior
public async handleSeasonalProduct(product: Product): Promise<void> {
  if (this.shouldMarkAsOutOfStock(product)) {
    await this.markAsOutOfStock(product);
  } else {
    await this.notifyDelay(product.leadTime, product);
  }
}

private shouldMarkAsOutOfStock(product: Product): boolean {
  const currentDate = new Date();
  return this.wouldDeliverAfterSeasonEnds(product, currentDate) ||
         this.isBeforeSeasonStart(product, currentDate);
}

private async markAsOutOfStock(product: Product): Promise<void> {
  this.notificationService.sendOutOfStockNotification(product.name);
  product.available = 0;
  await this.database.update(products).set(product).where(eq(products.id, product.id));
}
```

**Duplication across files:**

```typescript
// ❌ Same constant defined in multiple files
// product.service.ts
const DAY_IN_MS = 1000 * 60 * 60 * 24;

// order.service.ts
const DAY_MS = 1000 * 60 * 60 * 24; // ❌ Duplicated

// shipping.service.ts
const MILLISECONDS_PER_DAY = 1000 * 60 * 60 * 24; // ❌ Duplicated

// ✅ Define once in shared constants file
// src/constants/time.ts
export const TIME = {
  DAY_MS: 1000 * 60 * 60 * 24,
  HOUR_MS: 1000 * 60 * 60,
  MINUTE_MS: 1000 * 60,
} as const;

// Import everywhere
import { TIME } from '@/constants/time';
```

**Algorithmic duplication:**

```typescript
// ❌ Same algorithm, different data
function findOldestUser(users: User[]): User {
  let oldest = users[0];
  for (const user of users) {
    if (user.age > oldest.age) {
      oldest = user;
    }
  }
  return oldest;
}

function findMostExpensiveProduct(products: Product[]): Product {
  let mostExpensive = products[0];
  for (const product of products) {
    if (product.price > mostExpensive.price) {
      mostExpensive = product;
    }
  }
  return mostExpensive;
}

// ✅ Extract algorithm into generic function
function findMaxBy<T>(
  items: T[],
  selector: (item: T) => number
): T {
  let max = items[0];
  for (const item of items) {
    if (selector(item) > selector(max)) {
      max = item;
    }
  }
  return max;
}

// Usage
const oldest = findMaxBy(users, user => user.age);
const mostExpensive = findMaxBy(products, product => product.price);
```

**Copy-paste duplication:**

```typescript
// ❌ Copy-pasted validation logic
function validateProduct(product: Product): void {
  if (!product.name || product.name.trim() === '') {
    throw new Error('Product name is required');
  }
  if (product.price < 0) {
    throw new Error('Product price must be non-negative');
  }
  // ... more validation
}

function validateOrder(order: Order): void {
  if (!order.customerName || order.customerName.trim() === '') {
    throw new Error('Customer name is required');
  }
  if (order.total < 0) {
    throw new Error('Order total must be non-negative');
  }
  // ... similar validation pattern
}

// ✅ Extract validation pattern
function validateRequired(value: string, fieldName: string): void {
  if (!value || value.trim() === '') {
    throw new Error(`${fieldName} is required`);
  }
}

function validateNonNegative(value: number, fieldName: string): void {
  if (value < 0) {
    throw new Error(`${fieldName} must be non-negative`);
  }
}

function validateProduct(product: Product): void {
  validateRequired(product.name, 'Product name');
  validateNonNegative(product.price, 'Product price');
}

function validateOrder(order: Order): void {
  validateRequired(order.customerName, 'Customer name');
  validateNonNegative(order.total, 'Order total');
}
```

**When duplication is acceptable:**

```typescript
// ✅ Accidental duplication - code looks similar but conceptually different
function calculateShippingCost(weight: number): number {
  return weight * 0.5; // Cost per kg
}

function calculateTax(price: number): number {
  return price * 0.15; // Tax rate
}

// Both multiply, but conceptually different - don't combine
```

**Refactoring techniques for duplication:**

1. **Extract Method** - Most common
2. **Pull Up Method** - Move to superclass
3. **Form Template Method** - Extract template
4. **Substitute Algorithm** - Replace with better algorithm
5. **Extract Class** - Create new class for duplicated functionality

**Fowler's guideline:** "Duplicated code is the primary source of structural decay in software. The key to removing duplication is to understand its essence, and then extract that essence into a well-named function or class."

**Rule of Three:** If you see the same code three times, refactor it.

Reference: [Refactoring - Duplicated Code](https://refactoring.guru/smells/duplicate-code)
