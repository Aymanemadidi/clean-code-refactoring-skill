---
title: Functions Should Read Top-to-Bottom (Stepdown Rule)
impact: MEDIUM
impactDescription: Code should read like a narrative from top to bottom
tags: organization, readability, flow, stepdown-rule
---

## Functions Should Read Top-to-Bottom (Stepdown Rule)

**Impact: MEDIUM**

Code should read like a newspaper article - most important information at the top, details below. Functions should flow from high-level to low-level abstractions as you read down the file.

**Why this matters:** When code flows top-to-bottom, readers can understand the high-level logic first, then drill into details if needed. This is called the "Stepdown Rule" - each function should be followed by those at the next level of abstraction.

**Incorrect (functions in random order):**

```typescript
export class ProductService {
  // ❌ Low-level detail at top
  private async updateProductInDatabase(product: Product): Promise<void> {
    await this.database.update(products).set(product).where(eq(products.id, product.id));
  }

  // ❌ High-level API in middle
  public async processOrder(orderId: number): Promise<void> {
    const order = await this.fetchOrder(orderId);
    await this.processProducts(order.products);
  }

  // ❌ Helper used by updateProduct at bottom
  private isProductValid(product: Product): boolean {
    return product.available >= 0;
  }

  // ❌ Medium-level function at bottom
  private async processProducts(products: Product[]): Promise<void> {
    for (const product of products) {
      await this.processProduct(product);
    }
  }

  // ❌ Called by processProducts but defined after it
  private async processProduct(product: Product): Promise<void> {
    if (this.isProductValid(product)) {
      await this.updateProductInDatabase(product);
    }
  }

  // ❌ Helper at very bottom
  private async fetchOrder(id: number): Promise<Order> {
    return this.database.query.orders.findFirst({...});
  }
}
```

**Correct (top-to-bottom flow):**

```typescript
export class ProductService {
  // ✅ Level 1: Highest-level API (what)
  public async processOrder(orderId: number): Promise<void> {
    const order = await this.fetchOrder(orderId);
    await this.processProducts(order.products);
  }

  // ✅ Level 2: Functions called by processOrder (how)
  private async fetchOrder(id: number): Promise<Order> {
    return this.database.query.orders.findFirst({...});
  }

  private async processProducts(products: Product[]): Promise<void> {
    for (const product of products) {
      await this.processProduct(product);
    }
  }

  // ✅ Level 3: Functions called by processProducts (details)
  private async processProduct(product: Product): Promise<void> {
    if (this.isProductValid(product)) {
      await this.updateProductInDatabase(product);
    }
  }

  // ✅ Level 4: Lowest-level helpers (implementation details)
  private isProductValid(product: Product): boolean {
    return product.available >= 0;
  }

  private async updateProductInDatabase(product: Product): Promise<void> {
    await this.database.update(products).set(product).where(eq(products.id, product.id));
  }
}
```

**Reading top-to-bottom:**

```typescript
// ✅ Reader can follow the story naturally:

// 1. Start here - "What does this class do?"
public async processOrder(orderId: number): Promise<void> {
  // "It fetches an order and processes its products"
  const order = await this.fetchOrder(orderId);
  await this.processProducts(order.products);
}

// 2. Read down - "How does it fetch an order?"
private async fetchOrder(id: number): Promise<Order> {
  // "It queries the database"
  return this.database.query.orders.findFirst({...});
}

// 3. Read down - "How does it process products?"
private async processProducts(products: Product[]): Promise<void> {
  // "It processes each product"
  for (const product of products) {
    await this.processProduct(product);
  }
}

// 4. Read down - "How does it process a product?"
private async processProduct(product: Product): Promise<void> {
  // "It validates then updates"
  if (this.isProductValid(product)) {
    await this.updateProductInDatabase(product);
  }
}

// 5. Details last
private isProductValid(product: Product): boolean { }
private async updateProductInDatabase(product: Product): Promise<void> { }
```

**Levels of abstraction:**

```typescript
// ✅ Each level clearly defined
export class OrderProcessor {
  // LEVEL 1: Public API - Business operations
  public async processOrder(order: Order): Promise<void> {
    await this.validateOrder(order);
    await this.calculateTotal(order);
    await this.chargeCustomer(order);
    await this.fulfillOrder(order);
  }

  // LEVEL 2: Business steps - Domain logic
  private async validateOrder(order: Order): Promise<void> {
    this.checkInventory(order);
    this.validateShippingAddress(order);
  }

  private async calculateTotal(order: Order): Promise<void> {
    const subtotal = this.calculateSubtotal(order.items);
    const tax = this.calculateTax(subtotal);
    order.total = subtotal + tax;
  }

  // LEVEL 3: Implementation details
  private checkInventory(order: Order): void {
    for (const item of order.items) {
      if (item.product.available < item.quantity) {
        throw new Error(`Insufficient stock for ${item.product.name}`);
      }
    }
  }

  private calculateSubtotal(items: OrderItem[]): number {
    return items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  }
}
```

**Newspaper metaphor:**

```typescript
// ✅ Like a newspaper article:
// - Headline (class name)
// - Summary (public methods)
// - Supporting details (private methods)
// - Full details (lowest-level helpers)

export class ProductService {
  // HEADLINE: What this service does
  public async processOrder(orderId: number): Promise<void> { }

  // SUMMARY: Key operations
  private async fetchOrder(id: number): Promise<Order> { }
  private async processProducts(products: Product[]): Promise<void> { }

  // SUPPORTING DETAILS: How operations work
  private async processProduct(product: Product): Promise<void> { }
  private async decrementStock(product: Product): Promise<void> { }

  // FULL DETAILS: Low-level implementation
  private async updateDatabase(product: Product): Promise<void> { }
  private isValid(product: Product): boolean { }
}
```

**Don't skip levels:**

```typescript
// ❌ Skips abstraction levels
public async processOrder(orderId: number): Promise<void> {
  const order = await this.database.query.orders.findFirst({...}); // ❌ Too low-level
  // Mixed high and low levels
}

// ✅ Consistent abstraction levels
public async processOrder(orderId: number): Promise<void> {
  const order = await this.fetchOrder(orderId); // ✅ Same level
  await this.processProducts(order.products);   // ✅ Same level
}
```

**Benefits:**
- **Easy to skim** - Read high-level, skip details
- **Natural flow** - Like reading a story
- **Easy to navigate** - Know where to find things
- **Clear structure** - Abstraction levels obvious

**Bob Martin's guideline:** "We want the code to read like a top-down narrative. We want every function to be followed by those at the next level of abstraction so that we can read the program, descending one level of abstraction at a time as we read down the list of functions."

Reference: [Clean Code - The Stepdown Rule](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
