---
title: Shotgun Surgery Code Smell
impact: HIGH
impactDescription: Every change requires small edits in many different classes
tags: smell, refactoring, move-method, inline-class, coupling
---

## Shotgun Surgery Code Smell

**Impact: HIGH**

Shotgun Surgery occurs when making any modification requires small changes in many different classes. This is the opposite of Divergent Change.

**Symptoms:**
- Adding one feature touches 5+ files
- Similar changes scattered across codebase
- Hard to find all places that need changing
- Easy to miss a spot and introduce bugs
- High coupling between classes

**Difference from Divergent Change:**
- **Divergent Change**: ONE class changes for MANY reasons (class does too much)
- **Shotgun Surgery**: MANY classes change for ONE reason (feature scattered everywhere)

**Refactoring: Move Method, Move Field, Inline Class**

```typescript
// ❌ Shotgun Surgery - Adding tax calculation touches many files

// file: Order.ts
class Order {
  getTotal(): number {
    const subtotal = this.items.reduce((sum, item) => sum + item.price, 0);
    // ❌ Tax calculation scattered here
    return subtotal * 1.15; // 15% tax
  }
}

// file: Invoice.ts
class Invoice {
  calculateAmount(order: Order): number {
    const amount = order.items.reduce((sum, item) => sum + item.price, 0);
    // ❌ Same tax calculation duplicated
    return amount * 1.15; // 15% tax
  }
}

// file: Receipt.ts
class Receipt {
  print(order: Order): string {
    const subtotal = order.items.reduce((sum, item) => sum + item.price, 0);
    // ❌ Same tax calculation again
    const total = subtotal * 1.15; // 15% tax
    return `Total: $${total}`;
  }
}

// file: Report.ts
class Report {
  generateSalesReport(orders: Order[]): number {
    const subtotal = orders.reduce((sum, order) =>
      sum + order.items.reduce((s, item) => s + item.price, 0), 0
    );
    // ❌ Same tax calculation yet again
    return subtotal * 1.15; // 15% tax
  }
}

// When tax rate changes to 18%, you must change 4 files!
// Miss one → bug in production

// ✅ Move to one place - now ONE change point
class TaxCalculator {
  private static readonly TAX_RATE = 0.15;

  static calculate(amount: number): number {
    return amount * (1 + this.TAX_RATE);
  }

  static getTaxAmount(amount: number): number {
    return amount * this.TAX_RATE;
  }
}

// file: Order.ts
class Order {
  getTotal(): number {
    const subtotal = this.items.reduce((sum, item) => sum + item.price, 0);
    return TaxCalculator.calculate(subtotal); // ✅ One place
  }
}

// file: Invoice.ts
class Invoice {
  calculateAmount(order: Order): number {
    const amount = order.items.reduce((sum, item) => sum + item.price, 0);
    return TaxCalculator.calculate(amount); // ✅ One place
  }
}

// file: Receipt.ts
class Receipt {
  print(order: Order): string {
    const subtotal = order.items.reduce((sum, item) => sum + item.price, 0);
    const total = TaxCalculator.calculate(subtotal); // ✅ One place
    return `Total: $${total}`;
  }
}

// file: Report.ts
class Report {
  generateSalesReport(orders: Order[]): number {
    const subtotal = orders.reduce((sum, order) =>
      sum + order.items.reduce((s, item) => s + item.price, 0), 0
    );
    return TaxCalculator.calculate(subtotal); // ✅ One place
  }
}

// Now tax rate change = ONE file change!
```

**Another example - Logging scattered everywhere:**

```typescript
// ❌ Shotgun Surgery - logging format scattered
// file: UserService.ts
class UserService {
  createUser(user: User) {
    console.log(`[${new Date().toISOString()}] Creating user: ${user.email}`);
    // ...
  }
}

// file: OrderService.ts
class OrderService {
  createOrder(order: Order) {
    console.log(`[${new Date().toISOString()}] Creating order: ${order.id}`);
    // ...
  }
}

// file: PaymentService.ts
class PaymentService {
  processPayment(payment: Payment) {
    console.log(`[${new Date().toISOString()}] Processing payment: ${payment.id}`);
    // ...
  }
}

// Changing log format (add user ID, change timestamp) = touching 20+ files!

// ✅ Centralize logging
class Logger {
  static info(message: string, context?: Record<string, any>) {
    const timestamp = new Date().toISOString();
    const userId = getCurrentUser()?.id || 'anonymous';
    console.log(JSON.stringify({ timestamp, userId, message, ...context }));
  }
}

// file: UserService.ts
class UserService {
  createUser(user: User) {
    Logger.info('Creating user', { email: user.email });
    // ...
  }
}

// file: OrderService.ts
class OrderService {
  createOrder(order: Order) {
    Logger.info('Creating order', { orderId: order.id });
    // ...
  }
}

// file: PaymentService.ts
class PaymentService {
  processPayment(payment: Payment) {
    Logger.info('Processing payment', { paymentId: payment.id });
    // ...
  }
}

// Now log format change = ONE place!
```

**How to identify Shotgun Surgery:**

When you need to make a change, count how many files you must touch. If it's more than 3-4 files for a single conceptual change, you likely have Shotgun Surgery.

**Warning signs:**
- "I need to update the validation in 10 different forms"
- "Every time we add a field, we touch 8 files"
- "I keep forgetting to update all the places"

**Fowler's insight:** "Shotgun Surgery is the smell you get when you have poor separation of concerns. The solution is to gather the scattered functionality into one place."

Reference: [Refactoring - Shotgun Surgery](https://refactoring.guru/smells/shotgun-surgery)
