---
title: Keep Business Logic in Services, Not Controllers
impact: CRITICAL
impactDescription: Controllers handle HTTP, services handle business logic
tags: architecture, layers, business-logic, separation
---

## Keep Business Logic in Services, Not Controllers

**Impact: CRITICAL**

Controllers should ONLY handle HTTP concerns (parsing requests, formatting responses). ALL business logic belongs in services.

**What is business logic:**
- Validation rules
- Calculations
- Workflows and orchestration
- Decision making
- Data transformations

**What belongs in controller:**
- Parse request parameters
- Call service method
- Format response
- Handle HTTP errors

**Incorrect:**

```typescript
// ❌ Business logic in controller
server.post('/orders/:orderId/process', async (request, reply) => {
  const productService = server.diContainer.resolve('ps');
  const order = await database.query.orders.findFirst({...});

  // ❌ Business logic: looping, orchestration
  if (order.products) {
    for (const {product} of order.products) {
      await productService.processProductOrder(product);
    }
  }

  await reply.send({orderId: order.id});
});
```

**Correct:**

```typescript
// ✅ Controller delegates everything
server.post('/orders/:orderId/process', async (request, reply) => {
  const productService = server.diContainer.resolve('ps');
  await productService.processOrder(request.params.orderId); // ✅ One line
  await reply.send({orderId: request.params.orderId});
});

// ✅ Business logic in service
class ProductService {
  async processOrder(orderId: number): Promise<void> {
    const order = await this.fetchOrder(orderId);
    if (!order?.products) return;

    for (const {product} of order.products) {
      await this.processProductOrder(product);
    }
  }
}
```

Reference: [Martin Fowler - Presentation Domain Data Layering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)
