---
title: Functions Should Be Small
impact: HIGH
impactDescription: Small functions are easier to understand, test, and maintain
tags: functions, srp, readability, testability, size
---

## Functions Should Be Small

**Impact: HIGH**

Functions should be small - ideally less than 20 lines, and rarely longer than one screen. If a function is too long, it's doing too many things.

**Why this matters:** Small functions are easier to understand at a glance, easier to test, easier to reuse, and easier to name. Long functions are always doing multiple things, violating the Single Responsibility Principle.

**Incorrect (long function - 50+ lines):**

```typescript
public async handleSeasonalProduct(product: Product): Promise<void> {
  const currentDate = new Date();
  const DAY_IN_MS = 1000 * 60 * 60 * 24;

  // Check if delivery would be after season ends
  const estimatedDelivery = new Date(currentDate.getTime() + (product.leadTime * DAY_IN_MS));
  if (estimatedDelivery > product.seasonEndDate!) {
    // Send notification
    this.notificationService.sendOutOfStockNotification(product.name);

    // Update database
    product.available = 0;
    await this.database.update(products).set(product).where(eq(products.id, product.id));

    // Log the event
    console.log(`Product ${product.name} marked unavailable - season ends before delivery`);

    return;
  }

  // Check if season hasn't started yet
  if (product.seasonStartDate! > currentDate) {
    // Send notification
    this.notificationService.sendOutOfStockNotification(product.name);

    // Update database
    await this.database.update(products).set(product).where(eq(products.id, product.id));

    // Log the event
    console.log(`Product ${product.name} out of stock - season hasn't started`);

    return;
  }

  // Product is in season but not available - notify of delay
  product.leadTime = leadTime;
  await this.database.update(products).set(product).where(eq(products.id, product.id));
  this.notificationService.sendDelayNotification(product.leadTime, product.name);
  console.log(`Delay notification sent for ${product.name}`);
}
```

**Correct (small, focused functions):**

```typescript
public async handleSeasonalProduct(product: Product): Promise<void> {
  if (this.wouldDeliverAfterSeasonEnds(product)) {
    await this.markAsUnavailable(product, 'season ends before delivery');
    return;
  }

  if (this.isBeforeSeasonStart(product)) {
    await this.markAsUnavailable(product, 'season has not started');
    return;
  }

  await this.notifyDelay(product.leadTime, product);
}

private wouldDeliverAfterSeasonEnds(product: Product): boolean {
  const estimatedDelivery = this.calculateEstimatedDelivery(product);
  return estimatedDelivery > product.seasonEndDate!;
}

private calculateEstimatedDelivery(product: Product): Date {
  const currentDate = new Date();
  return new Date(currentDate.getTime() + (product.leadTime * DAY_IN_MS));
}

private isBeforeSeasonStart(product: Product): boolean {
  return product.seasonStartDate! > new Date();
}

private async markAsUnavailable(product: Product, reason: string): Promise<void> {
  this.notificationService.sendOutOfStockNotification(product.name);
  product.available = 0;
  await this.updateProduct(product);
  this.logEvent(`Product ${product.name} marked unavailable - ${reason}`);
}

private async updateProduct(product: Product): Promise<void> {
  await this.database.update(products).set(product).where(eq(products.id, product.id));
}

private logEvent(message: string): void {
  console.log(message);
}
```

**Benefits of small functions:**
- **Understandability:** Can grasp entire function at once
- **Testability:** Easy to write focused unit tests
- **Reusability:** Small functions are easier to reuse
- **Naming:** Easier to find a good name for one thing
- **Debugging:** Smaller search space for bugs
- **Abstraction:** Each function at consistent level

**Guidelines:**
- **Ideal:** < 10 lines
- **Good:** < 20 lines
- **Max:** < 30 lines (rarely)
- **If > 30 lines:** Almost certainly needs extraction

**Indent levels:**
- Ideally 1-2 levels max
- If > 2 levels of indentation, extract the inner block

**Bob Martin's rule:** "Functions should do one thing. They should do it well. They should do it only."

Reference: [Clean Code - Functions](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
