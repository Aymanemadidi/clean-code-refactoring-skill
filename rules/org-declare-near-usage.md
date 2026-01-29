---
title: Declare Variables Close to Usage
impact: MEDIUM
impactDescription: Variables should be declared just before they're used
tags: organization, variables, scope, readability
---

## Declare Variables Close to Usage

**Impact: MEDIUM**

Variables should be declared as close as possible to where they're first used. Don't declare all variables at the top of a function.

**Why this matters:** When variables are declared far from where they're used, readers must remember what they are while reading unrelated code. Declaring close to usage reduces cognitive load.

**Incorrect (variables declared at top):**

```typescript
// ❌ C-style - all variables at top
public async processOrder(orderId: number): Promise<void> {
  let order: Order;          // ❌ Used 5 lines later
  let products: Product[];   // ❌ Used 10 lines later
  let total: number;         // ❌ Used 15 lines later
  let tax: number;           // ❌ Used 20 lines later
  let shipping: number;      // ❌ Used 25 lines later

  // ... lots of unrelated code ...

  order = await this.database.query.orders.findFirst({...});

  // ... more code ...

  products = order.products;

  // ... more code ...

  total = this.calculateTotal(products);

  // ... more code ...

  tax = this.calculateTax(total);

  // ... more code ...

  shipping = this.calculateShipping(order);
}
```

**Correct (variables declared near usage):**

```typescript
// ✅ Declare just before use
public async processOrder(orderId: number): Promise<void> {
  // ✅ Declare and initialize together
  const order = await this.database.query.orders.findFirst({...});

  // ... process order ...

  // ✅ Declare when needed
  const products = order.products;

  // ... validate products ...

  // ✅ Declare just before calculation
  const total = this.calculateTotal(products);
  const tax = this.calculateTax(total);
  const shipping = this.calculateShipping(order);

  // ✅ Declare just before use
  const finalTotal = total + tax + shipping;

  await this.saveOrder({ ...order, total: finalTotal });
}
```

**Loop variables:**

```typescript
// ❌ Declared outside loop
let i: number;
let product: Product;

for (i = 0; i < products.length; i++) {
  product = products[i];
  await this.process(product);
}

// ✅ Declared in loop
for (let i = 0; i < products.length; i++) {
  const product = products[i];
  await this.process(product);
}

// ✅ Even better - for...of
for (const product of products) {
  await this.process(product);
}
```

**Conditional variables:**

```typescript
// ❌ Declared outside conditional
let notification: Notification;

if (product.available === 0) {
  notification = this.createOutOfStockNotification(product);
  await this.send(notification);
}

// ✅ Declared inside conditional
if (product.available === 0) {
  const notification = this.createOutOfStockNotification(product);
  await this.send(notification);
}
```

**Block scope with const/let:**

```typescript
// ✅ Use const by default - declares intent
const productId = request.params.id;
const product = await this.getProduct(productId);

// ✅ Use let only when you need to reassign
let total = 0;
for (const item of items) {
  total += item.price;
}

// ❌ Avoid var - function scoped, not block scoped
var x = 10; // ❌ Don't use var
```

**Instance variables vs local variables:**

```typescript
export class ProductService {
  // ✅ Instance variables - used across multiple methods
  private readonly database: Database;
  private readonly notificationService: INotificationService;

  public async processProduct(product: Product): Promise<void> {
    // ✅ Local variable - used only in this method
    const currentDate = new Date();

    if (product.expiryDate && product.expiryDate < currentDate) {
      await this.markAsExpired(product);
    }
  }

  // ❌ Don't make local concerns into instance variables
  private currentDate: Date; // ❌ Only used in one method

  public async processProduct2(product: Product): Promise<void> {
    this.currentDate = new Date(); // ❌ Should be local
    // ...
  }
}
```

**Early returns reduce scope:**

```typescript
// ❌ Variables declared for entire function
public async processProduct(product: Product): Promise<void> {
  const currentDate = new Date();
  let estimatedDelivery: Date;
  let notification: Notification;

  if (product.type === 'SEASONAL') {
    estimatedDelivery = new Date(currentDate.getTime() + product.leadTime * DAY_MS);

    if (estimatedDelivery > product.seasonEndDate!) {
      notification = this.createNotification(product);
      await this.send(notification);
      return;
    }
  }
}

// ✅ Early return limits variable scope
public async processProduct(product: Product): Promise<void> {
  if (product.type !== 'SEASONAL') {
    return; // ✅ Early exit
  }

  // ✅ Variables only exist where needed
  const currentDate = new Date();
  const estimatedDelivery = new Date(currentDate.getTime() + product.leadTime * DAY_MS);

  if (estimatedDelivery <= product.seasonEndDate!) {
    return; // ✅ Early exit
  }

  // ✅ Final variables only needed here
  const notification = this.createNotification(product);
  await this.send(notification);
}
```

**Destructuring at point of use:**

```typescript
// ❌ Destructure at top
public async processOrder(orderId: number): Promise<void> {
  const { customerName, customerEmail, items, shippingAddress } = await this.getOrder(orderId);

  // ... 20 lines of code ...

  // Only use customerEmail here
  await this.sendConfirmation(customerEmail);
}

// ✅ Destructure when needed
public async processOrder(orderId: number): Promise<void> {
  const order = await this.getOrder(orderId);

  // ... process order ...

  // ✅ Destructure just before use
  const { customerEmail } = order;
  await this.sendConfirmation(customerEmail);
}
```

**Benefits:**
- **Reduced cognitive load** - Don't remember unused variables
- **Clearer intent** - Variable purpose is obvious
- **Smaller scope** - Variables live only where needed
- **Easier refactoring** - Extract method takes fewer parameters

Reference: [Clean Code - Variables](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
