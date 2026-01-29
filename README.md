# Clean Code Refactoring Skill

A comprehensive refactoring skill based on Martin Fowler's "Refactoring" and Robert C. Martin's "Clean Code".

## ⚠️ THE GOLDEN RULE (Rule #0)

**NEVER REFACTOR WITHOUT TESTS**

This is Martin Fowler's first commandment. Before you apply ANY other rule, you must have solid tests.

```
1. ✅ Write/verify tests FIRST
2. ✅ Refactor with confidence
3. ✅ Run tests after every change
4. ✅ Commit when green

❌ NEVER: Refactor → Hope it works → Find out in production
```

## Installation

```bash
npx skills add <your-org>/clean-code-refactoring
```

## What This Skill Does

This skill provides systematic guidance for **safe refactoring** with:
- **Testing-first approach** (the foundation - Rule #0)
- **Architectural layering** (controller/service separation)
- **Code readability** (naming, function size, organization)
- **Maintainability** (single responsibility, low coupling)
- **Smell detection** (duplication, long methods, large classes)

## When to Use

This skill should be used when:
- Refactoring existing code (the primary use case)
- Reviewing pull requests for code quality
- Writing new code with quality in mind
- Identifying and fixing code smells
- Improving test coverage by making code more testable

## Rule Categories (31 Total)

### 0. Testing First (MANDATORY - Rule #0) ⚠️
**The foundation - do this before everything else**

### 1. Architectural Concerns (CRITICAL)
Layer separation, dependency injection, keeping business logic in services

### 2. Single Responsibility (CRITICAL)
Functions and classes that do one thing well

### 3. Function Design (HIGH)
Small functions, descriptive names, minimal arguments

### 4. Naming & Clarity (HIGH)
Descriptive names, avoiding abbreviations, self-documenting code

### 5. Code Organization (MEDIUM)
Vertical ordering, keeping related code together

### 6. Code Smells (MEDIUM-LOW)
Recognizing and refactoring common code smells

## Key Rules

The most impactful rules to learn first:

1. **refactor-tests-first** - NEVER refactor without tests (Rule #0) ⚠️
2. **arch-layer-separation** - Controllers should NOT access the database directly
3. **naming-no-abbreviations** - Use `productService` not `ps`, `database` not `dbse`
4. **srp-extract-method** - Extract long methods into well-named smaller methods
5. **smell-duplicate-code** - Eliminate duplication (DRY principle)

## Example: Before and After

**Before (architectural violation):**
```typescript
// Controller directly accesses database ❌
const dbse = server.diContainer.resolve('db');
const ps = server.diContainer.resolve('ps');
const order = await dbse.query.orders.findFirst({...});
for (const {product: p} of order.products) {
  await ps.processProductOrder(p);
}
```

**After (clean architecture):**
```typescript
// Controller only knows about service ✅
const productService = server.diContainer.resolve('ps');
await productService.processOrder(request.params.orderId);
```

## Real-World Impact

This skill was created after a real Theodo interview failure where the candidate:
- ❌ Left database injection in controller (`const dbse = server.diContainer.resolve('db')`)
- ❌ Used cryptic naming (`dbse`, `ps`, `p`)
- ❌ Kept business logic in controller (loop, orchestration)
- ❌ **Had insufficient test coverage (only 1 test for entire service!)**

All of these are CRITICAL violations that this skill helps you avoid.

## How This Skill Collaborates With You

### On Testing Strategy

The skill will ask:
- "What testing framework are you using?" (Vitest, Jest, etc.)
- "Do you have existing tests for this code?"
- "What's your current test coverage?"
- "Can we add tests before refactoring?"
- "What dependencies need mocking?"

**If no tests exist** → Skill helps you write characterization tests first.

### On Refactoring Approach

The skill follows this workflow:
1. Assess current tests (STOP if insufficient)
2. Write missing tests (characterization tests for legacy code)
3. Verify tests pass (green)
4. Apply one refactoring rule at a time
5. Run tests immediately after each change
6. Commit when green, revert when red

## References

- Martin Fowler - [Refactoring](https://martinfowler.com/books/refactoring.html)
- Robert C. Martin - [Clean Code](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [Refactoring Guru](https://refactoring.guru)
- [Source Making - Refactoring](https://sourcemaking.com/refactoring)

## License

MIT
