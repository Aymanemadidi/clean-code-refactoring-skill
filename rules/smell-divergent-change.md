---
title: Divergent Change Code Smell
impact: MEDIUM
impactDescription: One class changed in different ways for different reasons
tags: smell, srp, single-responsibility, extract-class
---

## Divergent Change Code Smell

**Impact: MEDIUM**

Divergent Change occurs when one class is commonly changed in different ways for different reasons. This violates the Single Responsibility Principle.

**Symptoms:**
- "When we add a new feature X, we change these methods"
- "When we add a new feature Y, we change these other methods"
- Different reasons to change the same class
- Class changes frequently in unrelated ways

**Difference from Shotgun Surgery:**
- **Divergent Change**: ONE class changes for MANY reasons (class does too much)
- **Shotgun Surgery**: MANY classes change for ONE reason (feature spread across classes)

**Refactoring: Extract Class or Split Phase**

```typescript
// ❌ Divergent Change - ProductService changes for different reasons
class ProductService {
  // Reason 1: Database schema changes
  async saveProduct(product: Product) {
    await this.db.query('INSERT INTO products...');
  }

  async findProduct(id: number) {
    return await this.db.query('SELECT * FROM products WHERE id = ?', [id]);
  }

  // Reason 2: Business rules change
  calculateDiscount(product: Product, customer: Customer): number {
    if (customer.isPremium) return product.price * 0.2;
    if (product.isOnSale) return product.price * 0.1;
    return 0;
  }

  // Reason 3: External API changes
  async syncWithInventorySystem(product: Product) {
    await fetch('https://inventory.example.com/api/sync', {
      method: 'POST',
      body: JSON.stringify(product)
    });
  }

  // Reason 4: Tax calculation rules change
  calculateTax(product: Product): number {
    return product.price * 0.15;
  }
}

// When database changes → we touch ProductService
// When discount rules change → we touch ProductService
// When inventory API changes → we touch ProductService
// When tax rules change → we touch ProductService
// ❌ Too many reasons to change!

// ✅ Extract classes - each with ONE reason to change
class ProductRepository {
  // Only changes when database schema changes
  async save(product: Product) {
    await this.db.query('INSERT INTO products...');
  }

  async findById(id: number) {
    return await this.db.query('SELECT * FROM products WHERE id = ?', [id]);
  }
}

class DiscountCalculator {
  // Only changes when discount rules change
  calculate(product: Product, customer: Customer): number {
    if (customer.isPremium) return product.price * 0.2;
    if (product.isOnSale) return product.price * 0.1;
    return 0;
  }
}

class InventorySync {
  // Only changes when inventory API changes
  async sync(product: Product) {
    await fetch('https://inventory.example.com/api/sync', {
      method: 'POST',
      body: JSON.stringify(product)
    });
  }
}

class TaxCalculator {
  // Only changes when tax rules change
  calculate(product: Product): number {
    return product.price * 0.15;
  }
}

// Now each class has ONE reason to change
```

**Real-world example - User management:**

```typescript
// ❌ UserManager changes for many reasons
class UserManager {
  // Changes when: Authentication logic changes
  async authenticate(email: string, password: string) { }

  // Changes when: Email provider changes
  async sendWelcomeEmail(user: User) { }

  // Changes when: Database schema changes
  async saveToDatabase(user: User) { }

  // Changes when: Permission rules change
  hasPermission(user: User, resource: string) { }

  // Changes when: Logging format changes
  logUserActivity(user: User, action: string) { }
}

// ✅ Split into focused classes
class AuthenticationService {
  async authenticate(email: string, password: string) { }
}

class EmailService {
  async sendWelcomeEmail(user: User) { }
}

class UserRepository {
  async save(user: User) { }
}

class PermissionService {
  hasPermission(user: User, resource: string) { }
}

class ActivityLogger {
  logUserActivity(user: User, action: string) { }
}
```

**How to identify Divergent Change:**

Ask yourself: "If I need to add a new payment method, which methods do I change? If I need to change the database, which methods do I change?"

If the answers involve different methods in the same class, you have Divergent Change.

**Fowler's test:** "If you can't identify a single reason for a class to change, the class is likely suffering from Divergent Change."

Reference: [Refactoring - Divergent Change](https://refactoring.guru/smells/divergent-change)
