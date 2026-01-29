---
title: No Flag Arguments - Split Methods Instead
impact: CRITICAL
impactDescription: Flag arguments mean function does multiple things
tags: srp, arguments, flags, boolean-parameters, split-method
---

## No Flag Arguments - Split Methods Instead

**Impact: CRITICAL**

Flag arguments (boolean parameters) are a clear sign that a function does more than one thing. Instead of a flag, split the function into two separate methods.

**Why this matters:** A boolean flag immediately tells you the function does at least two things - one when the flag is true, another when false. This violates the Single Responsibility Principle and makes the function harder to understand and test.

**Incorrect (flag argument):**

```typescript
// ❌ Flag argument - does two different things
public async processProduct(product: Product, includeNotification: boolean): Promise<void> {
  if (product.available > 0) {
    product.available -= 1;
    await this.updateProduct(product);

    if (includeNotification) { // ❌ Flag decides behavior
      await this.notificationService.sendStockUpdate(product);
    }
  }
}

// Caller code is confusing - what does true mean?
await this.processProduct(product, true); // ❌ What does true mean?
await this.processProduct(product, false); // ❌ What does false mean?

// ❌ Even worse - multiple flags
public async saveProduct(
  product: Product,
  validate: boolean,
  sendNotification: boolean,
  logAction: boolean
): Promise<void> {
  if (validate) {
    this.validateProduct(product);
  }

  await this.database.save(product);

  if (sendNotification) {
    await this.notificationService.notify(product);
  }

  if (logAction) {
    await this.auditLog.log('PRODUCT_SAVED', product.id);
  }
}

// Caller is a mess
await this.saveProduct(product, true, false, true); // ❌ Impossible to understand
```

**Correct (split into separate methods):**

```typescript
// ✅ Two separate methods - clear intent
public async processProduct(product: Product): Promise<void> {
  if (product.available > 0) {
    product.available -= 1;
    await this.updateProduct(product);
  }
}

public async processProductWithNotification(product: Product): Promise<void> {
  await this.processProduct(product);
  await this.notificationService.sendStockUpdate(product);
}

// ✅ Caller code is self-documenting
await this.processProduct(product); // Clear - no notification
await this.processProductWithNotification(product); // Clear - with notification

// ✅ Or use separate methods with descriptive names
public async saveProduct(product: Product): Promise<void> {
  await this.database.save(product);
}

public async saveProductWithValidation(product: Product): Promise<void> {
  this.validateProduct(product);
  await this.saveProduct(product);
}

public async saveProductWithNotification(product: Product): Promise<void> {
  await this.saveProduct(product);
  await this.notificationService.notify(product);
}

public async saveProductComplete(product: Product): Promise<void> {
  this.validateProduct(product);
  await this.saveProduct(product);
  await this.notificationService.notify(product);
  await this.auditLog.log('PRODUCT_SAVED', product.id);
}
```

**Alternative: Use parameter object when genuinely needed:**

```typescript
// ✅ If you truly need options, use a named object
interface SaveOptions {
  validate?: boolean;
  notify?: boolean;
  log?: boolean;
}

public async saveProduct(
  product: Product,
  options: SaveOptions = {}
): Promise<void> {
  if (options.validate) {
    this.validateProduct(product);
  }

  await this.database.save(product);

  if (options.notify) {
    await this.notificationService.notify(product);
  }

  if (options.log) {
    await this.auditLog.log('PRODUCT_SAVED', product.id);
  }
}

// Caller is now clear
await this.saveProduct(product, { validate: true, log: true });
```

**Even better: Composition over flags:**

```typescript
// ✅ Best approach - compose small functions
public async saveProduct(product: Product): Promise<void> {
  await this.database.save(product);
}

public async saveValidatedProduct(product: Product): Promise<void> {
  this.validateProduct(product);
  await this.saveProduct(product);
}

// Caller composes behavior explicitly
this.validateProduct(product);
await this.saveProduct(product);
await this.notifyProductSaved(product);
// Much clearer than flags!
```

**Common flag violations:**

```typescript
// ❌ render(true) vs render(false)
render(isSummary: boolean)

// ✅ Split into two methods
renderSummary()
renderDetails()

// ❌ fetchData(useCache: boolean)
fetchData(useCache: boolean)

// ✅ Split
fetchDataFromCache()
fetchDataFromServer()

// ❌ processOrder(async: boolean)
processOrder(async: boolean)

// ✅ Split
processOrderSync()
processOrderAsync()
```

**When flags might be acceptable:**
- Configuration objects with named properties
- Builder pattern setters
- Feature flags from environment (but wrap in well-named functions)

**Martin Fowler's guideline:** "Flag arguments are ugly. Passing a boolean into a function is a truly terrible practice. It immediately complicates the signature of the method, loudly proclaiming that this function does more than one thing."

Reference: [Clean Code - Function Arguments](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
