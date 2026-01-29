---
title: Never Refactor Without Tests - The Golden Rule
impact: CRITICAL
impactDescription: Tests are the safety net - refactoring without them is reckless
tags: refactoring, testing, safety, tdd, characterization-tests
---

## Never Refactor Without Tests - The Golden Rule

**Impact: CRITICAL**

**The first step in refactoring is ALWAYS the same: Ensure you have solid tests for that section of code.** Never, ever refactor code without tests. This is Martin Fowler's Rule #1.

**Why this matters:** Even following structured refactorings, you're human and will make mistakes. Tests catch those mistakes immediately. Without tests, you're changing code blindly and hoping nothing breaks.

**The refactoring workflow:**

```
1. ✅ FIRST: Write/verify tests (THIS RULE)
2. ✅ THEN: Refactor with confidence
3. ✅ Run tests after EVERY small change
4. ✅ Commit when green

❌ NEVER: Refactor → Hope it works → Find out in production
```

---

## Before You Refactor: Test Coverage Checklist

### Step 1: Assess Current Test Coverage

```typescript
// ❌ NO TESTS - Stop immediately, write tests first
export class ProductService {
  public async processProductOrder(product: Product): Promise<void> {
    // Complex logic with no tests
    switch (product.type) {
      case 'NORMAL': // ...
      case 'SEASONAL': // ...
      case 'EXPIRABLE': // ...
    }
  }
}

// ✅ BEFORE refactoring, ensure you have tests like this:
describe('ProductService', () => {
  describe('processProductOrder', () => {
    it('should decrement stock for NORMAL product when available', async () => {
      const product: Product = {
        type: 'NORMAL',
        available: 10,
        // ...
      };
      await productService.processProductOrder(product);
      expect(product.available).toBe(9);
    });

    it('should send delay notification for NORMAL product when out of stock', async () => {
      const product: Product = {
        type: 'NORMAL',
        available: 0,
        leadTime: 15,
        // ...
      };
      await productService.processProductOrder(product);
      expect(mockNotifier.sendDelayNotification).toHaveBeenCalledWith(15, product.name);
    });

    // ... test EVERY code path before refactoring
  });
});
```

---

## Characterization Tests: When Legacy Code Has No Tests

When you inherit untested code, write **characterization tests** that lock down current behavior:

```typescript
// Legacy code with no tests - what does it actually do?
public async handleSeasonalProduct(product: Product): Promise<void> {
  const currentDate = new Date();
  if (new Date(currentDate.getTime() + (product.leadTime * 1000 * 60 * 60 * 24)) > product.seasonEndDate!) {
    this.notificationService.sendOutOfStockNotification(product.name);
    product.available = 0;
    await this.database.update(products).set(product).where(eq(products.id, product.id));
  }
  // ... more code
}

// ✅ FIRST: Write characterization tests for current behavior
describe('handleSeasonalProduct - characterization tests', () => {
  it('should mark product unavailable when delivery exceeds season end', async () => {
    // GIVEN: Current behavior - lock it down
    const now = new Date();
    const product: Product = {
      type: 'SEASONAL',
      leadTime: 30,
      available: 5,
      seasonEndDate: new Date(now.getTime() + (20 * DAY_MS)),
    };

    // WHEN: Run current code
    await productService.handleSeasonalProduct(product);

    // THEN: Assert what it ACTUALLY does (not what it SHOULD do)
    expect(product.available).toBe(0);
    expect(mockNotifier.sendOutOfStockNotification).toHaveBeenCalledWith(product.name);
  });

  // Write tests for ALL branches - lock down current behavior
});

// ✅ NOW you can refactor safely - tests will catch any changes in behavior
```

---

## Test Coverage Requirements Before Refactoring

| Code Complexity | Minimum Test Coverage | Test Types |
|----------------|----------------------|------------|
| Simple function (< 10 lines) | 80%+ | Unit tests |
| Complex function (> 10 lines) | 90%+ | Unit + Integration tests |
| Critical business logic | 95%+ | Unit + Integration + E2E |
| Untested legacy code | 100% of touched code | Characterization tests first |

---

## The Refactoring Safety Protocol

### ❌ WRONG: Refactor without tests

```typescript
// 1. See messy code
// 2. Start refactoring immediately ❌
// 3. Break things without knowing
// 4. Spend hours debugging
// 5. Give up or ship broken code
```

### ✅ RIGHT: Test-first refactoring

```typescript
// 1. Identify code to refactor
// 2. Write tests for current behavior ✅
// 3. Verify tests pass (green) ✅
// 4. Make ONE small refactoring ✅
// 5. Run tests immediately ✅
// 6. If green → commit, if red → revert ✅
// 7. Repeat steps 4-6
```

---

## Collaborative Test Strategy

When using this skill, **collaborate with the user** to choose testing tools:

### Questions to Ask:

1. **"What testing framework are you using?"**
   - Vitest, Jest, Mocha, etc.

2. **"Do you have existing tests for this code?"**
   - If yes → verify they're comprehensive
   - If no → write characterization tests first

3. **"What's your test coverage currently?"**
   - Run coverage tool: `npx vitest --coverage`
   - Identify untested code paths

4. **"Can we add tests before refactoring?"**
   - If no → STOP, don't refactor
   - If yes → proceed with test-first approach

5. **"What database/dependencies need mocking?"**
   - Identify external dependencies
   - Set up mocks/stubs (vitest-mock-extended, etc.)

---

## Example: Your Theodo Interview (What Should Have Happened)

### ❌ What you did:
```typescript
// 1. Saw code with 1 test
// 2. Started refactoring immediately
// 3. Moved switch statement to service
// 4. Tests still passed (only 1 test!)
// 5. Submitted incomplete refactoring
```

### ✅ What you should have done:
```typescript
// 1. Read existing code (product.service.ts)
// 2. Noticed only 1 test exists ❌
// 3. STOP - write tests FIRST:
//    - Test NORMAL product (3 cases)
//    - Test SEASONAL product (3 cases)
//    - Test EXPIRABLE product (3 cases)
//    - Test controller integration (3 cases)
// 4. NOW you have 12+ tests
// 5. Refactor with confidence
// 6. Tests catch the controller/db violation
// 7. Fix before submitting
```

---

## Red-Green-Refactor Cycle

```
┌─────────────────────────────────────┐
│  RED: Write failing test            │
│  (or characterization test)         │
└──────────────┬──────────────────────┘
               │
               ↓
┌─────────────────────────────────────┐
│  GREEN: Make test pass              │
│  (minimal code)                     │
└──────────────┬──────────────────────┘
               │
               ↓
┌─────────────────────────────────────┐
│  REFACTOR: Improve structure        │
│  (with test safety net)             │
└──────────────┬──────────────────────┘
               │
               ↓ (repeat)
```

---

## Signs You Need More Tests

- ⚠️ Coverage < 80% for code you're refactoring
- ⚠️ No integration tests for critical paths
- ⚠️ Tests only test happy path, not edge cases
- ⚠️ Tests are too broad (test entire system, not units)
- ⚠️ Can't run tests locally in < 10 seconds
- ⚠️ Tests break when you refactor (testing implementation, not behavior)

---

## Testing Strategy by Code Type

### Controllers (Integration Tests)
```typescript
// ✅ Test HTTP layer end-to-end
describe('POST /orders/:orderId/processOrder', () => {
  it('should process order and return 200', async () => {
    const response = await supertest(app)
      .post('/orders/123/processOrder')
      .expect(200);

    expect(response.body.orderId).toBe(123);
  });

  it('should handle invalid orderId', async () => {
    await supertest(app)
      .post('/orders/invalid/processOrder')
      .expect(400);
  });
});
```

### Services (Unit Tests)
```typescript
// ✅ Test business logic with mocked dependencies
describe('ProductService.processProductOrder', () => {
  let mockDb: DeepMockProxy<Database>;
  let mockNotifier: DeepMockProxy<INotificationService>;
  let service: ProductService;

  beforeEach(() => {
    mockDb = mockDeep<Database>();
    mockNotifier = mockDeep<INotificationService>();
    service = new ProductService(mockDb, mockNotifier);
  });

  it('should decrement stock for available product', async () => {
    // Test in isolation with mocks
  });
});
```

### Database Queries (Integration Tests with Test DB)
```typescript
// ✅ Test against real test database
describe('Product queries', () => {
  let testDb: Database;

  beforeEach(async () => {
    testDb = await createTestDatabase();
    await testDb.insert(products).values(testProducts);
  });

  afterEach(async () => {
    await cleanupTestDatabase(testDb);
  });

  it('should fetch products with relations', async () => {
    const result = await testDb.query.products.findFirst({...});
    expect(result).toBeDefined();
  });
});
```

---

## Fowler's Refactoring Commandments

1. **Tests first, always** ✅ (This rule)
2. Small steps
3. Run tests after each step
4. Commit when green
5. Never refactor and add features simultaneously

---

## Your Action Items Before Any Refactoring

```bash
# 1. Check current test coverage
npx vitest --coverage

# 2. If coverage < 80%, STOP and write tests
# 3. Run tests to verify they pass
npx vitest

# 4. Only NOW can you start refactoring
# 5. After EVERY small change, run tests
# 6. Commit only when tests are green
```

---

**Martin Fowler's Golden Rule:** "Whenever I do refactoring, the first step is always the same. I need to ensure I have a solid set of tests for that section of code."

**Your mantra:** "No tests, no refactoring. Ever."

---

## Integration with Other Rules

This rule is **prerequisite** to all other refactoring rules:

```
1. ✅ refactor-tests-first (THIS RULE)
2. ✅ arch-layer-separation (THEN these rules)
3. ✅ srp-extract-method
4. ✅ naming-no-abbreviations
... all other rules
```

**Bottom line:** If you take only ONE thing from this entire skill, take this:

> **Never refactor without tests. Not even once. Not even for "just a small change."**

Reference: [Refactoring - Chapter 4: Building Tests](https://martinfowler.com/books/refactoring.html)
