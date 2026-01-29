---
title: Long Parameter List Code Smell
impact: MEDIUM
impactDescription: Functions with more than 3-4 parameters are hard to understand
tags: smell, refactoring, parameter-object, functions
---

## Long Parameter List Code Smell

**Impact: MEDIUM**

A function with a long list of parameters (more than 3-4) is hard to call and understand. Often indicates missing abstraction.

**Symptoms:**
- More than 3-4 parameters
- Same group of parameters passed together
- Hard to remember parameter order
- Parameters that change together

**Refactoring: Introduce Parameter Object or Preserve Whole Object**

```typescript
// ❌ Long parameter list
function createUser(
  firstName: string,
  lastName: string,
  email: string,
  streetAddress: string,
  city: string,
  state: string,
  zipCode: string,
  country: string,
  phoneNumber: string
) {
  // 9 parameters! Hard to call, hard to remember order
}

// Usage - error-prone
createUser(
  'John',
  'Doe',
  'john@example.com',
  '123 Main St',
  'Springfield',
  'IL', // ❌ Easy to mix up state/city/zipCode order
  '62701',
  'USA',
  '555-1234'
);

// ✅ Introduce Parameter Object
interface Address {
  street: string;
  city: string;
  state: string;
  zipCode: string;
  country: string;
}

interface UserInfo {
  firstName: string;
  lastName: string;
  email: string;
  phoneNumber: string;
}

function createUser(userInfo: UserInfo, address: Address) {
  // 2 parameters - clear and organized
}

// Usage - clear intent
createUser(
  {
    firstName: 'John',
    lastName: 'Doe',
    email: 'john@example.com',
    phoneNumber: '555-1234'
  },
  {
    street: '123 Main St',
    city: 'Springfield',
    state: 'IL',
    zipCode: '62701',
    country: 'USA'
  }
);
```

**When passing whole objects:**

```typescript
// ❌ Passing multiple properties from same object
function calculateShippingCost(
  orderTotal: number,
  orderWeight: number,
  orderItemCount: number,
  orderDestination: string
) {
  // All these come from the same Order object
}

const cost = calculateShippingCost(
  order.total,
  order.weight,
  order.itemCount,
  order.destination
);

// ✅ Pass the whole object
function calculateShippingCost(order: Order) {
  // Access what you need from the order
  const { total, weight, itemCount, destination } = order;
}

const cost = calculateShippingCost(order);
```

**Flag parameters (special case):**

```typescript
// ❌ Boolean flags increase complexity
function renderPage(showHeader: boolean, showFooter: boolean, showSidebar: boolean) {
  if (showHeader) { /* ... */ }
  if (showFooter) { /* ... */ }
  if (showSidebar) { /* ... */ }
}

// ✅ Split into separate functions or use configuration object
interface PageConfig {
  header: boolean;
  footer: boolean;
  sidebar: boolean;
}

function renderPage(config: PageConfig) {
  if (config.header) { /* ... */ }
  if (config.footer) { /* ... */ }
  if (config.sidebar) { /* ... */ }
}

// Or even better - split functions
function renderFullPage() { /* ... */ }
function renderMinimalPage() { /* ... */ }
```

**Guideline from Fowler:** "More than three or four parameters is very rare and should be avoided."

**Ideal parameter count:**
- 0 parameters: Best
- 1 parameter: Good
- 2 parameters: Acceptable
- 3 parameters: Think twice
- 4+ parameters: Refactor required

Reference: [Refactoring - Long Parameter List](https://refactoring.guru/smells/long-parameter-list)
