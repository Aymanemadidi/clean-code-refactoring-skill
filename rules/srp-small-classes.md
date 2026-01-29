---
title: Classes Should Be Small and Focused
impact: CRITICAL
impactDescription: Large classes are hard to understand, test, and maintain
tags: srp, classes, size, cohesion, single-responsibility
---

## Classes Should Be Small and Focused

**Impact: CRITICAL**

Classes should be small. Not measured by lines of code, but by responsibilities. A class should have one reason to change.

**Why this matters:** Large classes that do many things are the root cause of most maintenance nightmares. They're impossible to understand, test, or change without breaking something unexpected. The Single Responsibility Principle (SRP) is the most important principle in object-oriented design.

**How to measure class size:**

Not by lines, but by **responsibilities**. Ask: "How many reasons does this class have to change?"

**Incorrect (class with multiple responsibilities):**

```typescript
// ❌ ProductManager does EVERYTHING - violates SRP
export class ProductManager {
  private readonly database: Database;
  private readonly notificationService: INotificationService;
  private readonly emailService: EmailService;
  private readonly inventoryAPI: InventoryAPI;
  private readonly pricingEngine: PricingEngine;
  private readonly taxCalculator: TaxCalculator;

  // Responsibility 1: Product CRUD
  async createProduct(data: ProductData): Promise<Product> { }
  async updateProduct(id: number, data: ProductData): Promise<Product> { }
  async deleteProduct(id: number): Promise<void> { }
  async getProduct(id: number): Promise<Product> { }

  // Responsibility 2: Inventory management
  async checkStock(productId: number): Promise<number> { }
  async updateStock(productId: number, quantity: number): Promise<void> { }
  async reorderProduct(productId: number): Promise<void> { }

  // Responsibility 3: Order processing
  async processOrder(orderId: number): Promise<void> { }
  async cancelOrder(orderId: number): Promise<void> { }
  async refundOrder(orderId: number): Promise<void> { }

  // Responsibility 4: Pricing
  async calculatePrice(productId: number, quantity: number): Promise<number> { }
  async applyDiscount(productId: number, discountCode: string): Promise<number> { }

  // Responsibility 5: Notifications
  async notifyLowStock(productId: number): Promise<void> { }
  async notifyPriceChange(productId: number): Promise<void> { }
  async sendReorderEmail(productId: number): Promise<void> { }

  // Responsibility 6: Reporting
  async generateSalesReport(): Promise<Report> { }
  async generateInventoryReport(): Promise<Report> { }
}

// ❌ This class has 6 reasons to change:
// 1. Product schema changes
// 2. Inventory logic changes
// 3. Order processing rules change
// 4. Pricing algorithm changes
// 5. Notification requirements change
// 6. Report format changes
```

**Correct (split into focused classes):**

```typescript
// ✅ ProductService - ONE responsibility: Product business logic
export class ProductService {
  private readonly database: Database;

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

  // ... other product processing methods
}

// ✅ ProductRepository - ONE responsibility: Data access
export class ProductRepository {
  private readonly database: Database;

  public async findById(id: number): Promise<Product | null> { }
  public async save(product: Product): Promise<void> { }
  public async update(product: Product): Promise<void> { }
  public async delete(id: number): Promise<void> { }
}

// ✅ InventoryService - ONE responsibility: Inventory management
export class InventoryService {
  private readonly database: Database;
  private readonly notificationService: NotificationService;

  public async checkStock(productId: number): Promise<number> { }
  public async updateStock(productId: number, quantity: number): Promise<void> { }
  public async handleLowStock(productId: number): Promise<void> { }
}

// ✅ PricingService - ONE responsibility: Price calculation
export class PricingService {
  private readonly taxCalculator: TaxCalculator;

  public async calculatePrice(product: Product, quantity: number): Promise<number> { }
  public async applyDiscount(price: number, discountCode: string): Promise<number> { }
}

// ✅ NotificationService - ONE responsibility: Sending notifications
export class NotificationService {
  private readonly emailService: EmailService;

  public sendLowStockAlert(product: Product): void { }
  public sendPriceChangeAlert(product: Product, oldPrice: number): void { }
  public sendDelayNotification(leadTime: number, productName: string): void { }
}
```

**The Single Responsibility Principle:**

> "A class should have only one reason to change." - Robert C. Martin

**How to identify violations:**

1. **"And" in class name:** `ProductAndOrderManager` - splits into two classes
2. **Many dependencies:** > 5 injected dependencies suggests doing too much
3. **Hard to name:** If you can't name it without "Manager", "Handler", "Util", it's probably doing too much
4. **Many public methods:** > 10-15 public methods suggests multiple responsibilities
5. **Unrelated methods:** If methods don't use same instance variables, different responsibilities

**Cohesion:**

Classes should have high cohesion - methods should use the instance variables. If they don't, they might belong in a different class.

```typescript
// ❌ Low cohesion - methods don't share instance variables
class ProductHandler {
  private database: Database;
  private emailService: EmailService;
  private pricingEngine: PricingEngine;

  // Uses only database
  async saveProduct(product: Product) {
    await this.database.save(product);
  }

  // Uses only emailService
  async sendEmail(to: string, subject: string) {
    await this.emailService.send(to, subject);
  }

  // Uses only pricingEngine
  calculatePrice(product: Product) {
    return this.pricingEngine.calculate(product);
  }
}

// ✅ High cohesion - split into three classes
class ProductRepository {
  private database: Database;
  async save(product: Product) { }
}

class EmailNotifier {
  private emailService: EmailService;
  async send(to: string, subject: string) { }
}

class PriceCalculator {
  private pricingEngine: PricingEngine;
  calculate(product: Product) { }
}
```

**Benefits of small, focused classes:**
- **Easy to understand** - Clear purpose
- **Easy to test** - Fewer scenarios
- **Easy to reuse** - Not coupled to unrelated concerns
- **Easy to change** - Single reason to change
- **Easy to compose** - Build complex behavior from simple pieces

Reference: [Clean Code - Classes](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
