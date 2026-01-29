---
title: Functions Should Do One Thing
impact: CRITICAL
impactDescription: Functions doing multiple things are impossible to name, test, and reuse
tags: srp, single-responsibility, functions, cohesion, focus
---

## Functions Should Do One Thing

**Impact: CRITICAL**

Functions should do one thing, do it well, and do it only. If you can extract another function from a function with a name that is not merely a restatement of its implementation, then that function is doing more than one thing.

**Why this matters:** Functions that do multiple things are hard to name (you end up with "and" in the name), hard to test (must test multiple scenarios), hard to reuse, and violate the Single Responsibility Principle. They also tend to grow over time as developers add "just one more thing."

**Incorrect (function doing multiple things):**

```typescript
// ❌ This function does THREE things: validates, processes, and logs
public async processProductOrderAndValidateAndLog(product: Product): Promise<void> {
  // Thing 1: Validation
  if (!product) {
    throw new Error('Product is required');
  }
  if (!product.type) {
    throw new Error('Product type is required');
  }

  // Thing 2: Processing
  const currentDate = new Date();
  switch (product.type) {
    case 'NORMAL':
      if (product.available > 0) {
        product.available -= 1;
        await this.database.update(products).set(product).where(eq(products.id, product.id));
      }
      break;
    case 'SEASONAL':
      if (currentDate > product.seasonStartDate! && currentDate < product.seasonEndDate!) {
        product.available -= 1;
        await this.database.update(products).set(product).where(eq(products.id, product.id));
      }
      break;
  }

  // Thing 3: Logging
  console.log(`Processed product ${product.id} of type ${product.type}`);
  await this.auditLog.log('PRODUCT_PROCESSED', { productId: product.id });
}
```

**Signs function does multiple things:**
- Name contains "and" (processAndValidate)
- Function has multiple levels of abstraction
- You can extract a function that's not just a restatement
- Function has multiple reasons to change
- Hard to write a single, focused test

**Correct (functions doing one thing each):**

```typescript
// ✅ Each function does ONE thing
public async processProductOrder(product: Product): Promise<void> {
  this.validateProduct(product);
  await this.processOrder(product);
  await this.logProcessing(product);
}

private validateProduct(product: Product): void {
  if (!product) {
    throw new Error('Product is required');
  }
  if (!product.type) {
    throw new Error('Product type is required');
  }
}

private async processOrder(product: Product): Promise<void> {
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

private async logProcessing(product: Product): Promise<void> {
  console.log(`Processed product ${product.id} of type ${product.type}`);
  await this.auditLog.log('PRODUCT_PROCESSED', { productId: product.id });
}
```

**How to tell if function does one thing:**

Bob Martin's test: "Can you extract another function from it with a name that is not merely a restatement of its implementation?"

```typescript
// ❌ Does multiple things (can extract validation, processing, logging)
async processProduct(product) {
  if (!product) throw new Error();
  product.available -= 1;
  await this.save(product);
  console.log('done');
}

// ✅ Does one thing (can't extract anything meaningful)
async decrementStock(product: Product): Promise<void> {
  product.available -= 1;
  await this.updateProduct(product);
}
```

**One level of abstraction:**

All statements in function should be at same level of abstraction:

```typescript
// ❌ Mixed abstraction levels
async processOrder(orderId: number) {
  // High level
  const order = await this.fetchOrder(orderId);

  // Low level - mixing abstractions
  if (order.products && order.products.length > 0) {
    for (let i = 0; i < order.products.length; i++) {
      const p = order.products[i].product;
      if (p.available > 0) {
        p.available = p.available - 1;
        await this.database.update(products).set(p).where(eq(products.id, p.id));
      }
    }
  }
}

// ✅ Same level of abstraction throughout
async processOrder(orderId: number): Promise<void> {
  const order = await this.fetchOrder(orderId);
  await this.processProducts(order.products);
}

private async processProducts(orderProducts: OrderProduct[]): Promise<void> {
  if (!this.hasProducts(orderProducts)) return;

  for (const {product} of orderProducts) {
    await this.processProductOrder(product);
  }
}
```

**Benefits of doing one thing:**
- **Easy to name** - Clear single purpose
- **Easy to test** - One focused test
- **Easy to reuse** - Specific, not coupled to context
- **Easy to understand** - No mental juggling
- **Easy to change** - Single reason to change

**Uncle Bob's guideline:** "Functions should do one thing. They should do it well. They should do it only."

Reference: [Clean Code - Functions](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
