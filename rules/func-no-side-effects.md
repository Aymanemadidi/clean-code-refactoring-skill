---
title: Functions Should Have No Hidden Side Effects
impact: HIGH
impactDescription: Side effects create temporal coupling and unexpected behavior
tags: functions, side-effects, purity, temporal-coupling, bugs
---

## Functions Should Have No Hidden Side Effects

**Impact: HIGH**

A function should do what its name says it does, and nothing more. Side effects are lies. The function promises to do one thing, but it also does other hidden things.

**Why this matters:** Side effects create temporal coupling (order dependencies), make functions impossible to test in isolation, and cause bugs when callers don't expect the hidden behavior. They violate the principle of least surprise.

**What are side effects?**
- Modifying global state
- Modifying arguments
- Performing I/O (logging, database, network)
- Calling other functions with side effects
- Changing instance variables unexpectedly

**Incorrect (hidden side effects):**

```typescript
// ❌ Name says "check" but it also MODIFIES
public checkPassword(userName: string, password: string): boolean {
  const user = this.database.findUser(userName);

  if (user && user.passwordHash === this.hash(password)) {
    // ❌ SIDE EFFECT: Modifies session state!
    this.session.initialize(user); // Hidden side effect
    return true;
  }

  return false;
}

// Caller thinks they're just checking
if (this.checkPassword('alice', 'secret123')) {
  // They don't know session was initialized
  // This creates temporal coupling - must call in specific order
}

// ❌ Function modifies its argument
public async processProduct(product: Product): Promise<void> {
  if (product.available > 0) {
    product.available -= 1; // ❌ Modifying argument
    await this.database.update(products).set(product).where(eq(products.id, product.id));
  }
}

// Caller is surprised - their object changed!
const product = await this.getProduct(123);
await this.processProduct(product);
console.log(product.available); // ❌ Changed! Not obvious from function name

// ❌ Function name doesn't reveal all it does
public async notifyDelay(leadTime: number, product: Product): Promise<void> {
  product.leadTime = leadTime; // ❌ Side effect: modifies product
  await this.database.update(products).set(product)... // ❌ Side effect: saves to DB
  this.notificationService.sendDelayNotification(leadTime, product.name); // Expected
}

// Name says "notify" but it also modifies and saves the product!
```

**Correct (no hidden side effects):**

```typescript
// ✅ Split into two functions with honest names
public checkPassword(userName: string, password: string): boolean {
  const user = this.database.findUser(userName);
  return user && user.passwordHash === this.hash(password);
}

public checkPasswordAndInitializeSession(userName: string, password: string): boolean {
  if (this.checkPassword(userName, password)) {
    this.session.initialize(userName); // Name promises this!
    return true;
  }
  return false;
}

// ✅ Return new value instead of modifying argument
public decrementStock(product: Product): Product {
  return {
    ...product,
    available: product.available - 1,
  };
}

// Usage is clear
const updatedProduct = this.decrementStock(product);
await this.saveProduct(updatedProduct);

// ✅ Or make it explicit in the name
public async decrementStockAndSave(product: Product): Promise<Product> {
  const updated = this.decrementStock(product);
  await this.saveProduct(updated);
  return updated;
}

// ✅ Honest name that reveals all behavior
public async updateProductLeadTimeAndNotify(
  leadTime: number,
  product: Product
): Promise<void> {
  product.leadTime = leadTime;
  await this.database.update(products).set(product)...
  this.notificationService.sendDelayNotification(leadTime, product.name);
}

// Or better - split into separate calls
await this.updateLeadTime(product, leadTime);
await this.notifyDelayToCustomer(product);
```

**Command-Query Separation:**

Functions should either **do something** (command) or **answer something** (query), but not both.

```typescript
// ❌ Violates CQS - both queries and modifies
public setAndReturnOldValue(attribute: string, value: any): any {
  const old = this.getAttribute(attribute); // Query
  this.setAttribute(attribute, value); // Command
  return old;
}

// Confusing usage
if (user.setAndReturnOldValue('admin', true)) {
  // Did we check if user is admin, or set admin status?
}

// ✅ Separate query and command
public getAttribute(attribute: string): any {
  return this.attributes[attribute];
}

public setAttribute(attribute: string, value: any): void {
  this.attributes[attribute] = value;
}

// Clear usage
const wasAdmin = user.getAttribute('admin');
user.setAttribute('admin', true);
```

**Pure functions (ideal):**

```typescript
// ✅ Pure function - no side effects, same input = same output
function calculateTax(price: number, rate: number): number {
  return price * rate;
}

// ✅ Pure function - no mutation
function addProduct(cart: Product[], product: Product): Product[] {
  return [...cart, product]; // New array, doesn't modify input
}

// ❌ Impure - side effects
function addProductImpure(cart: Product[], product: Product): void {
  cart.push(product); // Modifies input
}
```

**Logging side effects:**

```typescript
// ❌ Hidden logging side effect
public calculateTotal(items: Item[]): number {
  const total = items.reduce((sum, item) => sum + item.price, 0);
  console.log(`Total calculated: ${total}`); // ❌ Side effect
  return total;
}

// ✅ Make logging explicit or extract it
public calculateTotal(items: Item[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}

public calculateAndLogTotal(items: Item[]): number {
  const total = this.calculateTotal(items);
  console.log(`Total calculated: ${total}`);
  return total;
}
```

**Temporal coupling:**

Side effects often create temporal coupling - functions must be called in a specific order:

```typescript
// ❌ Temporal coupling - must call in order
class PaymentProcessor {
  private token: string;

  public authenticate(): void {
    this.token = this.fetchToken(); // Side effect
  }

  public processPayment(amount: number): void {
    // Assumes authenticate() was called first!
    this.api.charge(this.token, amount);
  }
}

// ❌ Bug waiting to happen
processor.processPayment(100); // ❌ Forgot to authenticate first!

// ✅ Remove temporal coupling
class PaymentProcessor {
  public processPayment(amount: number): void {
    const token = this.fetchToken(); // Get token when needed
    this.api.charge(token, amount);
  }
}

// ✅ Or make dependency explicit
public processPayment(token: string, amount: number): void {
  this.api.charge(token, amount);
}
```

**Benefits of no side effects:**
- **Testable:** Easy to test in isolation
- **Understandable:** Function does what name says
- **Reusable:** No hidden dependencies
- **Debuggable:** No spooky action at a distance
- **Thread-safe:** No shared mutable state

**Bob Martin's guideline:** "Functions should either do something or answer something, but not both. Either your function should change the state of an object, or it should return some information about that object. Doing both often leads to confusion."

Reference: [Clean Code - Have No Side Effects](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
