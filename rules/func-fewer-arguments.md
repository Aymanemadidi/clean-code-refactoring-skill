---
title: Functions Should Have Fewer Arguments
impact: HIGH
impactDescription: Many arguments make functions hard to understand and test
tags: functions, arguments, parameters, complexity, testability
---

## Functions Should Have Fewer Arguments

**Impact: HIGH**

The ideal number of arguments for a function is zero (niladic). Next best is one (monadic), then two (dyadic). Three arguments (triadic) should be avoided where possible. More than three (polyadic) requires very special justification.

**Why this matters:** Arguments are hard. They require conceptual power. Each argument forces the reader to understand what it means in the context of the function. Testing becomes exponentially harder with each argument (need to test combinations).

**Argument count guidelines:**
- **0 arguments (niladic):** ✅ Best
- **1 argument (monadic):** ✅ Good
- **2 arguments (dyadic):** ⚠️ OK, but look for ways to reduce
- **3 arguments (triadic):** ❌ Avoid if possible
- **4+ arguments (polyadic):** ❌❌ Needs refactoring

**Incorrect (too many arguments):**

```typescript
// ❌ 6 arguments - impossible to remember order
public async notifyDelay(
  leadTime: number,
  productName: string,
  customerEmail: string,
  orderId: number,
  estimatedDelivery: Date,
  includeTracking: boolean
): Promise<void> {
  // ...
}

// Caller - which argument is which?
await this.notifyDelay(
  15, // ❌ What is 15?
  'USB Cable', // ❌ Is this before or after the number?
  'user@example.com',
  12345,
  new Date('2026-02-15'),
  true // ❌ What does true mean?
);

// ❌ Testing nightmare - combinatorial explosion
// 6 parameters = potentially 2^6 = 64 test cases!
```

**Correct (reduced arguments):**

```typescript
// ✅ Solution 1: Parameter object
interface DelayNotification {
  leadTime: number;
  productName: string;
  customerEmail: string;
  orderId: number;
  estimatedDelivery: Date;
  includeTracking: boolean;
}

public async notifyDelay(notification: DelayNotification): Promise<void> {
  // Now it's ONE argument
}

// Caller is self-documenting
await this.notifyDelay({
  leadTime: 15,
  productName: 'USB Cable',
  customerEmail: 'user@example.com',
  orderId: 12345,
  estimatedDelivery: new Date('2026-02-15'),
  includeTracking: true,
});

// ✅ Solution 2: Use instance variables (convert to method on class)
class DelayNotifier {
  constructor(
    private readonly productName: string,
    private readonly customerEmail: string,
    private readonly orderId: number
  ) {}

  public async notify(leadTime: number, estimatedDelivery: Date): Promise<void> {
    // Now only 2 arguments - others are instance variables
  }
}

// ✅ Solution 3: Split into smaller functions
public async notifyDelay(leadTime: number, product: Product): Promise<void> {
  const notification = this.buildNotification(leadTime, product);
  await this.sendNotification(notification);
}
```

**Common patterns:**

```typescript
// ❌ Too many arguments
function createUser(
  name: string,
  email: string,
  password: string,
  role: string,
  department: string,
  manager: string
): User { }

// ✅ Parameter object
interface CreateUserData {
  name: string;
  email: string;
  password: string;
  role: string;
  department: string;
  manager: string;
}
function createUser(data: CreateUserData): User { }

// ❌ Coordinate arguments (always used together)
function drawCircle(x: number, y: number, radius: number) { }

// ✅ Parameter object
class Point {
  constructor(public x: number, public y: number) {}
}
function drawCircle(center: Point, radius: number) { }

// ❌ Flag arguments (already covered in srp-no-flag-arguments)
function saveProduct(product: Product, validate: boolean, notify: boolean) { }

// ✅ Split methods
function saveProduct(product: Product) { }
function saveValidatedProduct(product: Product) { }
function saveProductWithNotification(product: Product) { }
```

**Monadic functions (1 argument) - good patterns:**

```typescript
// ✅ Asking a question about the argument
function isAvailable(product: Product): boolean { }
function isEmpty(array: any[]): boolean { }

// ✅ Transforming the argument
function parseJSON(text: string): object { }
function toLowerCase(text: string): string { }

// ✅ Event (use the argument but no return)
function handleClick(event: MouseEvent): void { }
function logError(error: Error): void { }
```

**Dyadic functions (2 arguments) - acceptable when:**

```typescript
// ✅ Natural pairs (order is obvious)
class Point {
  constructor(x: number, y: number) { }
}

// ✅ Natural ordering
assertEquals(expected, actual);

// ❌ NOT natural - which is which?
writeField(outputStream, name); // Is it write(what, where) or write(where, what)?

// ✅ Make it monadic
outputStream.writeField(name); // Clear!
```

**Argument lists (variable arguments):**

```typescript
// ✅ Acceptable if all arguments treated identically
function sum(...numbers: number[]): number {
  return numbers.reduce((a, b) => a + b, 0);
}

function format(template: string, ...args: any[]): string {
  // All args used the same way
}
```

**Output arguments - especially bad:**

```typescript
// ❌ Output argument (modifies the argument)
function appendFooter(report: Report): void {
  report.footer = generateFooter();
}

// ✅ Return new value or use method
function appendFooter(report: Report): Report {
  return { ...report, footer: generateFooter() };
}

// ✅ Or make it a method
class Report {
  appendFooter(): void {
    this.footer = generateFooter();
  }
}
```

**Testing complexity:**

```typescript
// 0 arguments = 1 test
function getCurrentDate(): Date { }

// 1 argument = ~3-5 tests (normal, edge cases)
function isAdult(age: number): boolean { }

// 2 arguments = ~9-15 tests (combinations)
function calculateTotal(price: number, quantity: number): number { }

// 3 arguments = ~27-50 tests (combinatorial explosion)
function calculateTax(price: number, quantity: number, state: string): number { }

// 6 arguments = hundreds of potential test cases ❌
```

**Bob Martin's guideline:** "The ideal number of arguments for a function is zero. Arguments are hard from a testing point of view. If there are two or three arguments, you have to write tests for all the reasonable combinations of those values."

Reference: [Clean Code - Function Arguments](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
