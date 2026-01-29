---
title: Keep Related Code Vertically Dense
impact: MEDIUM
impactDescription: Related code should appear close together vertically
tags: organization, readability, vertical-density, code-structure
---

## Keep Related Code Vertically Dense

**Impact: MEDIUM**

Concepts that are closely related should be kept vertically close to each other. Separate different concepts with blank lines, but keep related code together.

**Why this matters:** When related code is scattered throughout a file, readers must jump around to understand the logic. Vertical density keeps related concepts together so they can be understood at a glance.

**Incorrect (related code scattered):**

```typescript
export class ProductService {
  private readonly database: Database;
  private readonly notificationService: INotificationService;

  // ❌ Constructor far from property declarations

  public async processNormalProduct(product: Product): Promise<void> {
    if (product.available > 0) {
      await this.decrementStock(product);
    }
  }

  // ❌ Unrelated method in between
  public async generateReport(): Promise<Report> {
    // ...
  }

  // ❌ Related to processNormalProduct but far away
  public async processSeasonalProduct(product: Product): Promise<void> {
    // ...
  }

  // ❌ Constructor at bottom, far from properties
  public constructor(database: Database, ns: INotificationService) {
    this.database = database;
    this.notificationService = ns;
  }

  // ❌ Helper method far from where it's used
  private async decrementStock(product: Product): Promise<void> {
    product.available -= 1;
    await this.updateProduct(product);
  }
}
```

**Correct (related code together):**

```typescript
export class ProductService {
  // ✅ Properties at top
  private readonly database: Database;
  private readonly notificationService: INotificationService;

  // ✅ Constructor immediately after properties
  public constructor(database: Database, ns: INotificationService) {
    this.database = database;
    this.notificationService = ns;
  }

  // ✅ Public API methods grouped together
  public async processOrder(orderId: number): Promise<void> {
    const order = await this.fetchOrder(orderId);
    await this.processProducts(order.products);
  }

  // ✅ Related product processing methods together
  public async processNormalProduct(product: Product): Promise<void> {
    if (product.available > 0) {
      await this.decrementStock(product);
    }
  }

  public async processSeasonalProduct(product: Product): Promise<void> {
    if (this.isInSeason(product)) {
      await this.decrementStock(product);
    }
  }

  public async processExpirableProduct(product: Product): Promise<void> {
    if (this.isNotExpired(product)) {
      await this.decrementStock(product);
    }
  }

  // ✅ Helper methods grouped after public methods
  private async decrementStock(product: Product): Promise<void> {
    product.available -= 1;
    await this.updateProduct(product);
  }

  private async updateProduct(product: Product): Promise<void> {
    await this.database.update(products).set(product).where(eq(products.id, product.id));
  }

  // ✅ Reporting methods in separate group
  public async generateReport(): Promise<Report> {
    // ...
  }
}
```

**Vertical ordering guidelines:**

```typescript
// ✅ Standard ordering
class MyClass {
  // 1. Static members
  private static readonly CONSTANT = 'value';

  // 2. Instance properties
  private readonly dependency: Dependency;
  private state: State;

  // 3. Constructor
  constructor(dependency: Dependency) {
    this.dependency = dependency;
  }

  // 4. Public methods (API)
  public doSomething(): void { }
  public doSomethingElse(): void { }

  // 5. Protected methods
  protected helperMethod(): void { }

  // 6. Private methods (helpers)
  private privateHelper(): void { }
}
```

**Blank lines for separation:**

```typescript
export class ProductService {
  private readonly database: Database;
  // ✅ Blank line separates property group from constructor

  public constructor(database: Database) {
    this.database = database;
  }
  // ✅ Blank line separates constructor from methods

  public async processOrder(orderId: number): Promise<void> {
    const order = await this.fetchOrder(orderId);
    await this.processProducts(order.products);
  }
  // ✅ Blank line between public methods

  public async processProduct(product: Product): Promise<void> {
    // ...
  }
  // ✅ Blank line before private methods

  private async fetchOrder(id: number): Promise<Order> {
    return this.database.query.orders.findFirst({...});
  }

  private async processProducts(products: Product[]): Promise<void> {
    for (const product of products) {
      await this.processProduct(product);
    }
  }
}
```

**Group by concept, not alphabetically:**

```typescript
// ❌ Alphabetical - unrelated methods together
class ProductService {
  async calculatePrice() { }
  async createProduct() { }
  async deleteProduct() { }
  async sendNotification() { }
  async updateProduct() { }
  async validateProduct() { }
}

// ✅ Grouped by concept - related methods together
class ProductService {
  // CRUD operations group
  async createProduct() { }
  async updateProduct() { }
  async deleteProduct() { }

  // Validation group
  async validateProduct() { }

  // Pricing group
  async calculatePrice() { }

  // Notification group
  async sendNotification() { }
}
```

**File-level organization:**

```typescript
// ✅ Top to bottom flow
// 1. Imports
import { Database } from '@/db/type';
import { Product } from '@/db/schema';

// 2. Constants
const DAY_IN_MS = 1000 * 60 * 60 * 24;

// 3. Types/Interfaces
interface ProcessOptions {
  notify: boolean;
}

// 4. Main class
export class ProductService {
  // ...
}

// 5. Helper functions (if any)
function calculateEstimatedDelivery(leadTime: number): Date {
  return new Date(Date.now() + leadTime * DAY_IN_MS);
}
```

**Benefits:**
- **Easy scanning** - Related code at a glance
- **Less scrolling** - Don't jump around file
- **Clear structure** - Consistent organization
- **Quick understanding** - Flow is predictable

Reference: [Clean Code - Vertical Formatting](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
