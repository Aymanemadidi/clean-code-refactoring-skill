---
title: Use Long Descriptive Function Names
impact: HIGH
impactDescription: Descriptive names eliminate need for comments
tags: naming, functions, readability, self-documenting, intent
---

## Use Long Descriptive Function Names

**Impact: HIGH**

Don't be afraid to make a name long. A long descriptive name is better than a short enigmatic name. A long descriptive name is better than a long descriptive comment.

**Why this matters:** The function name is the first (and often only) thing developers read. It should tell you exactly what the function does. If you need a comment to explain a function, the function name is wrong.

**Incorrect (vague, short names):**

```typescript
// ❌ What does "handle" do? Too vague
async handle(p: Product): Promise<void> {
  // Need comment to explain
  // Processes product order based on type and availability
  const currentDate = new Date();
  // ...
}

// ❌ What does "process" do? Could mean anything
async process(product: Product): Promise<void> { }

// ❌ Too short - doesn't reveal intent
async check(p: Product): boolean { }

// ❌ Generic names that mean nothing
async doIt(product: Product): Promise<void> { }
async execute(data: any): Promise<void> { }
async run(params: object): void { }

// ❌ Abbreviations that obscure meaning
async procProdOrd(p: Product): Promise<void> { }
async calcTotAmt(items: Item[]): number { }
```

**Correct (long, descriptive names):**

```typescript
// ✅ Name tells exactly what it does - no comment needed
async processProductOrderBasedOnTypeAndAvailability(product: Product): Promise<void> {
  const currentDate = new Date();
  // ...
}

// ✅ Or shorter but still descriptive
async processProductOrder(product: Product): Promise<void> { }

// ✅ Name reveals specific check
async isProductAvailableForPurchase(product: Product): boolean { }
async isSeasonalProductInSeason(product: Product, date: Date): boolean { }

// ✅ Name shows exact calculation
async calculateEstimatedDeliveryDate(leadTime: number): Date { }
async calculateTotalPriceIncludingTax(items: Item[], taxRate: number): number { }

// ✅ Name shows exact action
async markProductAsOutOfStock(product: Product): Promise<void> { }
async sendDelayNotificationToCustomer(product: Product, leadTime: number): Promise<void> { }
async decrementProductStockAndSaveToDatabase(product: Product): Promise<void> { }
```

**Good naming patterns:**

```typescript
// ✅ Boolean functions - start with is/has/can/should
isValid(product: Product): boolean { }
hasAvailableStock(product: Product): boolean { }
canProcessOrder(product: Product): boolean { }
shouldSendNotification(product: Product): boolean { }

// ✅ Actions - start with verb
createProduct(data: ProductData): Product { }
updateProduct(product: Product): Promise<void> { }
deleteProduct(id: number): Promise<void> { }
sendNotification(message: string): Promise<void> { }

// ✅ Queries - what they return is clear
getProductById(id: number): Promise<Product> { }
findProductsByCategory(category: string): Promise<Product[]> { }
calculateTotalPrice(items: Item[]): number { }

// ✅ Conversions - format is clear
productToDTO(product: Product): ProductDTO { }
jsonToProduct(json: string): Product { }
convertProductToViewModel(product: Product): ProductViewModel { }
```

**Specific > Generic:**

```typescript
// ❌ Generic verbs (could mean anything)
handle()
process()
manage()
execute()
do()
perform()

// ✅ Specific verbs (clear intent)
decrementStock()
calculateTax()
validateEmail()
sendEmail()
parseJSON()
formatDate()
```

**Name should describe ALL behavior:**

```typescript
// ❌ Name doesn't reveal it saves to database
async updateProductLeadTime(product: Product, leadTime: number): Promise<void> {
  product.leadTime = leadTime;
  await this.database.save(product); // ❌ Saves but name doesn't say so
}

// ✅ Name reveals all behavior
async updateProductLeadTimeAndSave(product: Product, leadTime: number): Promise<void> {
  product.leadTime = leadTime;
  await this.database.save(product);
}

// ❌ Name says "notify" but it does MORE
async notifyDelay(leadTime: number, product: Product): Promise<void> {
  product.leadTime = leadTime; // ❌ Also updates product
  await this.database.save(product); // ❌ Also saves
  this.notificationService.send(...); // What name promises
}

// ✅ Name reveals all behavior
async updateLeadTimeAndNotifyDelay(
  leadTime: number,
  product: Product
): Promise<void> {
  product.leadTime = leadTime;
  await this.database.save(product);
  this.notificationService.send(...);
}
```

**Replace comments with better names:**

```typescript
// ❌ Need comment to explain
// Checks if the product can be delivered before season ends
function check(product: Product, leadTime: number): boolean {
  const estimatedDelivery = new Date(Date.now() + leadTime * DAY_MS);
  return estimatedDelivery < product.seasonEndDate!;
}

// ✅ Name replaces comment
function canDeliverProductBeforeSeasonEnds(
  product: Product,
  leadTime: number
): boolean {
  const estimatedDelivery = new Date(Date.now() + leadTime * DAY_MS);
  return estimatedDelivery < product.seasonEndDate!;
}

// ❌ Comment explains implementation detail
// Loops through products and processes each one
async processAll(products: Product[]): Promise<void> {
  for (const product of products) {
    await this.process(product);
  }
}

// ✅ Name makes comment unnecessary
async processEachProductInOrder(products: Product[]): Promise<void> {
  for (const product of products) {
    await this.processProductOrder(product);
  }
}
```

**Long names are OK:**

```typescript
// ✅ Don't fear long names - they're self-documenting
async calculateEstimatedDeliveryDateConsideringSeasonalAvailability(
  product: Product,
  orderDate: Date
): Promise<Date> {
  // Name tells exactly what this does
}

// ✅ Long name > short name + comment
async sendLowStockNotificationToInventoryManagerIfThresholdExceeded(
  product: Product
): Promise<void> {
  // No comment needed!
}

// Your IDE autocompletes anyway, so typing cost is zero
```

**Consistency matters:**

```typescript
// ❌ Inconsistent - using different verbs for same concept
getProduct()
fetchOrder()
retrieveCustomer()

// ✅ Consistent - same verb for same concept
getProduct()
getOrder()
getCustomer()

// Or
fetchProduct()
fetchOrder()
fetchCustomer()
```

**Bob Martin's guideline:** "Don't be afraid to make a name long. A long descriptive name is better than a short enigmatic name. A long descriptive name is better than a long descriptive comment. Use a naming convention that allows multiple words to be easily read in the function names, and then make use of those multiple words to give the function a name that says what it does."

**Ward Cunningham's guideline:** "You know you are working on clean code when each routine you read turns out to be pretty much what you expected."

Reference: [Clean Code - Meaningful Names](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
