---
title: Avoid Cryptic Abbreviations in Variable Names
impact: HIGH
impactDescription: Cryptic names waste cognitive load and slow down code comprehension
tags: naming, readability, clarity, abbreviations, self-documenting
---

## Avoid Cryptic Abbreviations in Variable Names

**Impact: HIGH**

Use full, descriptive variable names instead of cryptic abbreviations. Code is read far more often than it's written. Every cryptic abbreviation forces the reader to mentally translate it.

**Why this matters:** Abbreviations like `dbse`, `ps`, `p`, `ns` force every reader to pause and figure out what they mean. This cognitive tax compounds across the entire codebase. Spell out the name - your IDE autocompletes anyway.

**Incorrect (cryptic abbreviations):**

```typescript
// ❌ What is dbse? Database service? Database session? Database?
const dbse = server.diContainer.resolve('db');

// ❌ What is ps? Process? PostScript? Product service?
const ps = server.diContainer.resolve('ps');

// ❌ What is p? Parameter? Product? Person?
for (const {product: p} of productList) {
  await ps.processProductOrder(p);
}

// ❌ What is ns? Namespace? Node server? Notification service?
this.ns.sendDelayNotification(leadTime, product.name);
```

**Why this is wrong:**
- Every reader must decode abbreviations
- `dbse` could mean "database", "db service", "db session"
- Single letters like `p` are especially bad - they're unsearchable
- Forces readers to look at context to understand
- Slows down code reviews

**Correct (descriptive names):**

```typescript
// ✅ Clear - everyone knows what this is
const database = server.diContainer.resolve('db');

// ✅ Or even better - use destructuring with full names
const {productService} = server.diContainer.cradle;

// ✅ Spell out the name - it's only 7 extra characters
for (const {product} of productList) {
  await productService.processProductOrder(product);
}

// ✅ In the class
export class ProductService {
  private readonly notificationService: INotificationService;
  private readonly database: Database;

  public constructor({ns, db}: Pick<Cradle, 'ns' | 'db'>) {
    this.notificationService = ns;
    this.database = db;
  }
}
```

**Benefits of descriptive names:**
- Zero cognitive load - name explains itself
- Searchable - can grep for `productService`
- Self-documenting - no need for comments
- Faster code reviews - reviewers don't pause to decode
- IDE autocomplete makes typing cost irrelevant

**When abbreviations are acceptable:**
- Loop indices: `i`, `j`, `k` for simple loops
- Well-known conventions: `req`, `res` in Express/Fastify
- Math/science: `x`, `y`, `dx`, `dy`
- Very limited scope (< 3 lines)

**When to spell it out (always):**
- Service names: `productService` not `ps`
- Database: `database` not `dbse` or `db`
- Domain objects: `product` not `p`
- Any variable that lives > 5 lines
- Anything that will be searched for

Reference: [Clean Code - Meaningful Names](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
