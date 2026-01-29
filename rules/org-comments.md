---
title: Comments Best Practices
impact: MEDIUM
impactDescription: Use comments wisely - explain WHY, not WHAT
tags: organization, comments, documentation, clean-code
---

## Comments Best Practices

**Impact: MEDIUM**

Comments should explain WHY code does something, not WHAT it does. Good code is self-documenting. Bad code needs comments to explain what it's doing.

**Clean Code Principle:** "Always try to explain yourself in code."

**Good comments:**
- Explain WHY a decision was made
- Clarify consequences or tradeoffs
- Legal comments (copyright, licenses)
- Warning of consequences
- TODO with context

**Bad comments:**
- Redundant (repeating what code says)
- Obvious noise
- Commenting out code (delete it instead)
- Outdated or misleading

```typescript
// ❌ Bad comments - redundant, obvious, misleading

// This function gets the user
function getUser(id: number) { // ❌ Obvious from name
  // Declare variable i
  let i = 0; // ❌ Meaningless noise

  // Loop through users
  for (i = 0; i < users.length; i++) { // ❌ Code is obvious
    // Check if user id matches
    if (users[i].id === id) { // ❌ Code is obvious
      // Return the user
      return users[i]; // ❌ Obvious
    }
  }

  // Return null if not found
  return null; // ❌ Obvious
}

// Commented out old implementation
// function getUser(id: number) {
//   return users.find(u => u.id === id);
// }
// ❌ Delete commented code! Use version control instead

// ✅ Good - self-documenting code, no comments needed
function getUser(id: number): User | null {
  return users.find(user => user.id === id) ?? null;
}
```

**When to use comments - Explain WHY:**

```typescript
// ✅ Good - explains WHY we do something non-obvious
function calculatePrice(product: Product): number {
  const basePrice = product.price;

  // Apply 3% discount to offset credit card processing fees
  // Business decision from 2024-01-15 meeting with finance team
  const discountedPrice = basePrice * 0.97;

  return discountedPrice;
}

// ✅ Good - warning of consequences
function deleteUser(userId: number): void {
  // WARNING: This cascades to orders, reviews, and payment methods
  // Irreversible operation - ensure user confirmation before calling
  this.db.deleteUser(userId);
}

// ✅ Good - explains tradeoff
function processLargeFile(file: File): void {
  // Using streaming instead of loading entire file into memory
  // Trades speed for memory efficiency on files > 100MB
  const stream = fs.createReadStream(file.path);
  // ...
}

// ✅ Good - TODO with context
function generateReport(data: ReportData): Report {
  // TODO: Add caching layer once report generation exceeds 2s
  // See Jira ticket PERF-123 for performance requirements
  return this.buildReport(data);
}
```

**Explain yourself in code instead:**

```typescript
// ❌ Bad - comment explains what unclear code does
function calc(d: number): number {
  // Add 15% tax and 5% service fee
  return d * 1.15 * 1.05;
}

// ✅ Good - code explains itself
function calculateTotalWithTaxAndServiceFee(baseAmount: number): number {
  const TAX_RATE = 0.15;
  const SERVICE_FEE_RATE = 0.05;

  const withTax = baseAmount * (1 + TAX_RATE);
  const total = withTax * (1 + SERVICE_FEE_RATE);

  return total;
}

// Or even better - extract to well-named functions
function calculateTotalWithTaxAndServiceFee(baseAmount: number): number {
  const withTax = applyTax(baseAmount);
  return applyServiceFee(withTax);
}

function applyTax(amount: number): number {
  return amount * 1.15;
}

function applyServiceFee(amount: number): number {
  return amount * 1.05;
}
```

**Don't comment out code - delete it:**

```typescript
// ❌ Bad - commented out code
function processOrder(order: Order) {
  // const discount = calculateDiscount(order);
  // order.total -= discount;

  validateOrder(order);

  // if (order.isPriority) {
  //   processPriorityOrder(order);
  // } else {
  //   processRegularOrder(order);
  // }

  saveOrder(order);
}

// ✅ Good - delete it, version control remembers
function processOrder(order: Order) {
  validateOrder(order);
  saveOrder(order);
}

// If you need it back, use `git log` and `git checkout`
```

**Don't use closing brace comments:**

```typescript
// ❌ Bad - closing brace comments
function complexFunction() {
  if (condition1) {
    if (condition2) {
      while (condition3) {
        for (let i = 0; i < 10; i++) {
          // ...
        } // for
      } // while
    } // if condition2
  } // if condition1
} // complexFunction

// ✅ Good - extract to smaller functions instead
function complexFunction() {
  if (shouldProcessCondition1()) {
    processCondition1();
  }
}

function processCondition1() {
  if (shouldProcessCondition2()) {
    processCondition2();
  }
}

function processCondition2() {
  while (shouldContinueLoop()) {
    performIterations();
  }
}
```

**Legal/Copyright comments are OK:**

```typescript
// ✅ Good - legal requirement
/**
 * Copyright (c) 2024 Company Name
 * Licensed under MIT License
 * See LICENSE file for details
 */

// ✅ Good - attribution
// Algorithm adapted from Knuth's "The Art of Computer Programming"
// Volume 3, Section 6.4, page 157
function quickSort(arr: number[]): number[] {
  // ...
}
```

**JSDoc for public APIs is good:**

```typescript
// ✅ Good - public API documentation
/**
 * Calculates the total price including tax and shipping.
 *
 * @param basePrice - The base price before tax and shipping
 * @param shippingAddress - Destination address for shipping calculation
 * @returns Total price including all fees
 * @throws {InvalidAddressError} If shipping address is invalid
 */
export function calculateTotal(
  basePrice: number,
  shippingAddress: Address
): number {
  // Implementation...
}
```

**Martin's Rules:**
1. Don't comment bad code—rewrite it
2. Explain yourself in code
3. Don't use a comment when you can use a function or variable
4. Good comments:
   - Legal comments
   - Informative comments (when necessary)
   - Explanation of intent
   - Clarification (when you can't change obscure argument or return value)
   - Warning of consequences
   - TODO comments
5. Bad comments:
   - Mumbling
   - Redundant comments
   - Misleading comments
   - Mandated comments
   - Journal comments
   - Noise comments
   - Commented-out code

**Fowler's perspective:** "When you feel the need to write a comment, first try to refactor the code so that any comment becomes superfluous."

Reference: [Clean Code - Comments](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
