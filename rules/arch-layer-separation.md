---
title: Separate Controller, Service, and Data Layers
impact: CRITICAL
impactDescription: Violating layer separation makes code untestable and unmaintainable
tags: architecture, layers, separation-of-concerns, testability, coupling
---

## Separate Controller, Service, and Data Layers

**Impact: CRITICAL**

Controllers should ONLY handle HTTP concerns (request parsing, response formatting). They should delegate ALL business logic and data access to services. The controller should not know that a database exists.

**Why this matters:** When controllers directly access the database, you create tight coupling that makes the code impossible to test, reuse, or change. The controller becomes responsible for HTTP AND data access AND business logic - violating the Single Responsibility Principle.

**Incorrect (controller accesses database directly):**

```typescript
// ❌ Controller knows about database - ARCHITECTURAL VIOLATION
export const myController = fastifyPlugin(async server => {
  server.post('/orders/:orderId/processOrder', async (request, reply) => {
    const dbse = server.diContainer.resolve('db'); // ❌ Controller resolving database
    const ps = server.diContainer.resolve('ps');

    const order = await dbse.query.orders.findFirst({ // ❌ Controller fetching from DB
      where: eq(orders.id, request.params.orderId),
      with: { products: { with: { product: true } } },
    });

    const {products: productList} = order;

    if (productList) { // ❌ Controller contains business logic (loop, orchestration)
      for (const {product: p} of productList) {
        await ps.processProductOrder(p);
      }
    }

    await reply.send({orderId: order.id});
  });
});
```

**Why this is wrong:**
- Controller resolves TWO dependencies: `db` and `ps`
- Controller knows about database schema (`orders`, `products`, query structure)
- Controller contains orchestration logic (looping through products)
- Impossible to unit test controller without database
- Changes to database schema require changing controller
- Violates Law of Demeter (controller reaches through service to database)

**Correct (proper layer separation):**

```typescript
// ✅ Controller only knows about HTTP and ProductService
export const myController = fastifyPlugin(async server => {
  server.post('/orders/:orderId/processOrder', async (request, reply) => {
    const productService = server.diContainer.resolve('ps');

    // Controller delegates EVERYTHING to service - one line
    await productService.processOrder(request.params.orderId);

    await reply.send({orderId: request.params.orderId});
  });
});

// ✅ Service handles ALL business logic and data access
export class ProductService {
  private readonly ns: INotificationService;
  private readonly db: Database;

  public constructor({ns, db}: Pick<Cradle, 'ns' | 'db'>) {
    this.ns = ns;
    this.db = db;
  }

  public async processOrder(orderId: number): Promise<void> {
    // Service owns data fetching
    const order = await this.db.query.orders.findFirst({
      where: eq(orders.id, orderId),
      with: {
        products: {
          columns: {},
          with: {product: true},
        },
      },
    });

    if (!order?.products) return;

    // Service owns orchestration
    for (const {product} of order.products) {
      await this.processProductOrder(product);
    }
  }

  public async processProductOrder(product: Product): Promise<void> {
    // ... existing product processing logic
  }
}
```

**Benefits of correct approach:**
- Controller is now 3 lines - trivially simple
- Controller has ZERO knowledge of database
- Controller is easily unit tested (just mock `productService`)
- Service can be reused from CLI, jobs, other endpoints
- Database changes don't affect controller
- Clear responsibility: Controller = HTTP, Service = Business + Data

**Layer responsibilities:**
- **Controller:** Parse request → Delegate to service → Format response
- **Service:** Business logic + Data access + Orchestration
- **Database/Repository:** Data access implementation

Reference: [Martin Fowler - Presentation Domain Data Layering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)
