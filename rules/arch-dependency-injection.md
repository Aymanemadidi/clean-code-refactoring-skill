---
title: Use Dependency Injection
impact: CRITICAL
impactDescription: DI enables testability, flexibility, and loose coupling
tags: architecture, dependency-injection, testing, coupling, ioc
---

## Use Dependency Injection

**Impact: CRITICAL**

Don't create dependencies inside classes - inject them from outside. This inverts control and makes code testable, flexible, and loosely coupled.

**Why this matters:** When classes create their own dependencies (`new Database()`, `new EmailService()`), they become tightly coupled to those concrete implementations. You can't test them in isolation, can't swap implementations, and can't control their lifecycle.

**Incorrect (creating dependencies inside):**

```typescript
// ❌ Class creates its own dependencies - tightly coupled
export class ProductService {
  private readonly database: Database;
  private readonly notificationService: NotificationService;

  public constructor() {
    // ❌ Hard-coded dependencies created inside
    this.database = new PostgresDatabase('localhost', 5432);
    this.notificationService = new EmailNotificationService('smtp.gmail.com');
  }

  public async processOrder(orderId: number): Promise<void> {
    const order = await this.database.query.orders.findFirst({...});
    // ...
  }
}

// ❌ Impossible to test - always uses real database and email
// ❌ Can't swap PostgreSQL for MySQL
// ❌ Can't use different notification service
// ❌ Can't control configuration
```

**Correct (inject dependencies):**

```typescript
// ✅ Dependencies injected from outside
export class ProductService {
  private readonly database: Database;
  private readonly notificationService: INotificationService;

  // ✅ Constructor receives dependencies
  public constructor(
    database: Database,
    notificationService: INotificationService
  ) {
    this.database = database;
    this.notificationService = notificationService;
  }

  public async processOrder(orderId: number): Promise<void> {
    const order = await this.database.query.orders.findFirst({...});
    // ...
  }
}

// ✅ Easy to test - inject mocks
const mockDb = createMockDatabase();
const mockNotifier = createMockNotifier();
const service = new ProductService(mockDb, mockNotifier);

// ✅ Easy to swap implementations
const prodService = new ProductService(
  new PostgresDatabase(config),
  new EmailNotificationService(config)
);

const testService = new ProductService(
  new InMemoryDatabase(),
  new ConsoleNotificationService()
);
```

**Using DI container (like Awilix):**

```typescript
// ✅ Register dependencies in container
import { createContainer, asClass, asValue } from 'awilix';

const container = createContainer();

container.register({
  database: asClass(PostgresDatabase).singleton(),
  notificationService: asClass(EmailNotificationService).scoped(),
  productService: asClass(ProductService).scoped(),
});

// ✅ Container auto-resolves dependencies
const productService = container.resolve('productService');
// ProductService receives database and notificationService automatically

// ✅ With Fastify + Awilix
import fastifyPlugin from 'fastify-plugin';
import { diContainer } from '@fastify/awilix';

export const myController = fastifyPlugin(async server => {
  server.post('/orders/:orderId/process', async (request, reply) => {
    // ✅ Resolve from container
    const productService = server.diContainer.resolve('productService');
    await productService.processOrder(request.params.orderId);
    await reply.send({ success: true });
  });
});
```

**Dependency Inversion Principle:**

Depend on abstractions (interfaces), not concretions (classes):

```typescript
// ❌ Depends on concrete class
export class ProductService {
  private readonly emailService: EmailNotificationService; // ❌ Concrete

  public constructor(emailService: EmailNotificationService) {
    this.emailService = emailService;
  }
}

// ✅ Depends on interface (abstraction)
export interface INotificationService {
  sendNotification(message: string): Promise<void>;
  sendDelayNotification(leadTime: number, productName: string): void;
}

export class ProductService {
  private readonly notificationService: INotificationService; // ✅ Interface

  public constructor(notificationService: INotificationService) {
    this.notificationService = notificationService;
  }
}

// ✅ Can inject any implementation
class EmailNotificationService implements INotificationService {
  sendNotification(message: string): Promise<void> { }
  sendDelayNotification(leadTime: number, productName: string): void { }
}

class SMSNotificationService implements INotificationService {
  sendNotification(message: string): Promise<void> { }
  sendDelayNotification(leadTime: number, productName: string): void { }
}

// Both work!
const service1 = new ProductService(new EmailNotificationService());
const service2 = new ProductService(new SMSNotificationService());
```

**Constructor injection vs property injection:**

```typescript
// ✅ Constructor injection (preferred)
export class ProductService {
  public constructor(
    private readonly database: Database,
    private readonly notificationService: INotificationService
  ) {}
  // Dependencies are immutable and guaranteed to exist
}

// ❌ Property injection (avoid - allows incomplete state)
export class ProductService {
  public database: Database;
  public notificationService: INotificationService;

  // ❌ Object can exist in invalid state
  public async processOrder() {
    // What if database wasn't set?
    await this.database.query...
  }
}
```

**Service locator (anti-pattern - avoid):**

```typescript
// ❌ Service locator - hides dependencies
export class ProductService {
  public async processOrder(orderId: number): Promise<void> {
    // ❌ Hidden dependency - not visible in constructor
    const database = ServiceLocator.get('database');
    const notifier = ServiceLocator.get('notifier');
    // ...
  }
}

// ❌ Can't see what dependencies class needs
// ❌ Hard to test - must set up global locator
// ❌ Runtime errors if dependency not registered

// ✅ Constructor injection makes dependencies explicit
export class ProductService {
  public constructor(
    private readonly database: Database,
    private readonly notifier: INotificationService
  ) {}
  // ✅ Can see all dependencies at a glance
  // ✅ Easy to test - just pass mocks
}
```

**Testing with DI:**

```typescript
// ✅ Easy to test with dependency injection
import { describe, it, expect } from 'vitest';
import { mockDeep } from 'vitest-mock-extended';

describe('ProductService', () => {
  it('should process order', async () => {
    // ✅ Create mocks
    const mockDatabase = mockDeep<Database>();
    const mockNotifier = mockDeep<INotificationService>();

    // ✅ Inject mocks
    const service = new ProductService(mockDatabase, mockNotifier);

    // ✅ Set up mock behavior
    mockDatabase.query.orders.findFirst.mockResolvedValue({
      id: 1,
      products: [],
    });

    // ✅ Test
    await service.processOrder(1);

    // ✅ Verify interactions
    expect(mockDatabase.query.orders.findFirst).toHaveBeenCalledWith({
      where: expect.anything(),
    });
  });
});
```

**Benefits of DI:**
- **Testability:** Inject mocks in tests
- **Flexibility:** Swap implementations easily
- **Loose coupling:** Classes don't know about concrete dependencies
- **Configuration:** Inject different config for dev/test/prod
- **Lifecycle control:** Container manages singleton/scoped/transient
- **Clear dependencies:** Constructor shows what class needs

**Bob Martin's guideline:** "High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions."

Reference: [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection)
