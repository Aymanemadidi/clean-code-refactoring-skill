---
title: Extract Method to Give Intent a Name
impact: CRITICAL
impactDescription: Long methods hide intent - extracted methods reveal it
tags: srp, refactoring, extract-method, readability, intent
---

## Extract Method to Give Intent a Name

**Impact: CRITICAL**

When you see a long method or a chunk of code that needs a comment to explain it, extract it into a well-named method. The method name becomes the comment.

**Why this matters:** Long methods that do multiple things are hard to understand, test, and reuse. Extracting methods gives each piece of logic a descriptive name, making the code self-documenting.

**Incorrect (long method, comments needed):**

```typescript
public async processProductOrder(product: Product): Promise<void> {
  const currentDate = new Date();

  switch (product.type) {
    case 'NORMAL': {
      // Check if product is available
      if (product.available > 0) {
        product.available -= 1;
        await this.database.update(products).set(product).where(eq(products.id, product.id));
      } else if (product.leadTime > 0) {
        // Notify customer of delay
        product.leadTime = leadTime;
        await this.database.update(products).set(product).where(eq(products.id, product.id));
        this.notificationService.sendDelayNotification(product.leadTime, product.name);
      }
      break;
    }

    case 'SEASONAL': {
      // Check if product is in season and available
      if (currentDate > product.seasonStartDate! &&
          currentDate < product.seasonEndDate! &&
          product.available > 0) {
        product.available -= 1;
        await this.database.update(products).set(product).where(eq(products.id, product.id));
      } else {
        // Handle out of season scenarios
        if (new Date(currentDate.getTime() + (product.leadTime * DAY_IN_MS)) > product.seasonEndDate!) {
          this.notificationService.sendOutOfStockNotification(product.name);
          product.available = 0;
          await this.database.update(products).set(product).where(eq(products.id, product.id));
        } else if (product.seasonStartDate! > currentDate) {
          this.notificationService.sendOutOfStockNotification(product.name);
          await this.database.update(products).set(product).where(eq(products.id, product.id));
        } else {
          await this.notifyDelay(product.leadTime, product);
        }
      }
      break;
    }
  }
}
```

**Correct (extracted methods with descriptive names):**

```typescript
public async processProductOrder(product: Product): Promise<void> {
  switch (product.type) {
    case 'NORMAL':
      await this.processNormalProduct(product);
      break;
    case 'SEASONAL':
      await this.processSeasonalProduct(product);
      break;
    case 'EXPIRABLE':
      await this.processExpirableProduct(product);
      break;
  }
}

private async processNormalProduct(product: Product): Promise<void> {
  if (this.isAvailable(product)) {
    await this.decrementStock(product);
  } else if (this.hasLeadTime(product)) {
    await this.notifyDelay(product.leadTime, product);
  }
}

private async processSeasonalProduct(product: Product): Promise<void> {
  if (this.isInSeasonAndAvailable(product)) {
    await this.decrementStock(product);
  } else {
    await this.handleOutOfSeason(product);
  }
}

private isAvailable(product: Product): boolean {
  return product.available > 0;
}

private hasLeadTime(product: Product): boolean {
  return product.leadTime > 0;
}

private isInSeasonAndAvailable(product: Product): boolean {
  const currentDate = new Date();
  return currentDate > product.seasonStartDate! &&
         currentDate < product.seasonEndDate! &&
         product.available > 0;
}

private async decrementStock(product: Product): Promise<void> {
  product.available -= 1;
  await this.database.update(products).set(product).where(eq(products.id, product.id));
}
```

**Benefits of extraction:**
- **Readability:** Method names explain what code does - no comments needed
- **Reusability:** `isAvailable()` can be used elsewhere
- **Testability:** Can test `isInSeasonAndAvailable()` independently
- **Single Responsibility:** Each method does one thing
- **Abstraction levels:** High-level methods read like prose

**When to extract:**
- Code block has a comment explaining what it does
- Method is longer than ~20 lines
- You can name the extracted method meaningfully
- Code block has a different level of abstraction
- You need to reuse the logic elsewhere

**Fowler's guideline:** "If you need to spend effort looking at a fragment of code to figure out what it's doing, then you should extract it into a function and name it after what it does."

Reference: [Refactoring - Extract Function](https://refactoring.guru/extract-method)
