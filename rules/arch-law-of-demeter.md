---
title: Follow the Law of Demeter
impact: CRITICAL
impactDescription: Reduces coupling - classes should only talk to friends
tags: architecture, coupling, dependencies, law-of-demeter, encapsulation
---

## Follow the Law of Demeter

**Impact: CRITICAL**

A class should only talk to its immediate friends, not reach through them to distant objects. This is also known as the "Principle of Least Knowledge" or "Don't talk to strangers."

**Why this matters:** When code reaches through multiple layers (controller → service → database), it creates tight coupling. Changes ripple through all layers. The Law of Demeter says: "Only talk to your immediate friends."

**The Rule:** An object should only call methods on:
1. Itself
2. Objects passed as parameters
3. Objects it creates
4. Its direct dependencies (injected)

**Incorrect (violating Law of Demeter):**

```typescript
// ❌ Controller reaches through service to database
export const myController = fastifyPlugin(async server => {
  server.post('/orders/:orderId/processOrder', async (request, reply) => {
    const database = server.diContainer.resolve('db'); // ❌ Talking to db (not a friend)
    const productService = server.diContainer.resolve('ps');

    // ❌ Controller knows database schema
    const order = await database.query.orders.findFirst({
      where: eq(orders.id, request.params.orderId),
      with: {products: {with: {product: true}}},
    });

    // ❌ Controller reaches into order structure
    for (const {product} of order.products) {
      await productService.processProductOrder(product); // ❌ Partial delegation
    }

    await reply.send({orderId: order.id});
  });
});
```

**Why this violates Law of Demeter:**
- Controller talks to `database` (not its friend - should only know `productService`)
- Controller knows about `order.products` structure (stranger's internals)
- Controller knows database query API (`database.query.orders.findFirst`)
- Changes to database schema affect controller

**Correct (respecting Law of Demeter):**

```typescript
// ✅ Controller only talks to its friend (productService)
export const myController = fastifyPlugin(async server => {
  server.post('/orders/:orderId/processOrder', async (request, reply) => {
    const productService = server.diContainer.resolve('ps'); // ✅ Only one dependency

    // ✅ Tell productService what to do, don't ask it for data
    await productService.processOrder(request.params.orderId);

    await reply.send({orderId: request.params.orderId});
  });
});

// ✅ Service encapsulates all implementation details
export class ProductService {
  private readonly notificationService: INotificationService;
  private readonly database: Database;

  public constructor({ns, db}: Pick<Cradle, 'ns' | 'db'>) {
    this.notificationService = ns;
    this.database = db;
  }

  public async processOrder(orderId: number): Promise<void> {
    const order = await this.database.query.orders.findFirst({
      where: eq(orders.id, orderId),
      with: {products: {with: {product: true}}},
    });

    if (!order?.products) return;

    for (const {product} of order.products) {
      await this.processProductOrder(product);
    }
  }
}
```

**Benefits:**
- **Low coupling:** Controller only knows about `productService`
- **Encapsulation:** Service hides database implementation
- **Flexibility:** Can swap database without touching controller
- **Testability:** Mock one dependency instead of two

**Common violations:**
```typescript
// ❌ Chain of calls - "train wreck"
user.getAddress().getCity().getZipCode()

// ✅ Tell, don't ask
user.getZipCode() // User encapsulates the logic

// ❌ Reaching through layers
controller → database (skipping service)
controller → service → database details (controller shouldn't know)

// ✅ Talk to immediate friends only
controller → service (service handles rest)
```

**"Tell, Don't Ask" principle:**
Instead of asking for data and acting on it, tell the object what to do:

```typescript
// ❌ Asking and acting
if (product.available > 0) {
  product.available -= 1;
  await database.update(products).set(product)...
}

// ✅ Telling
await productService.decrementStock(product);
```

Reference: [Law of Demeter](https://en.wikipedia.org/wiki/Law_of_Demeter)
