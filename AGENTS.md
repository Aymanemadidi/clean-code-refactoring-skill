# AGENTS.md - Clean Code Refactoring Skill

This file provides guidance to AI coding agents (Claude Code, Cursor, Copilot, etc.) when using the Clean Code Refactoring skill.

## Skill Overview

A comprehensive refactoring skill based on Martin Fowler's "Refactoring" (Chapters 1-4) and Robert C. Martin's "Clean Code". Contains 31 rules + Rule #0 (testing-first mandate) to guide systematic, safe refactoring.

**Version:** 1.0.0
**Coverage:** 100% of Fowler Chapters 1-4 + Clean Code principles

## When to Activate This Skill

Activate this skill when the user requests:
- "Refactor this code"
- "Review this code for quality issues"
- "Fix code smells"
- "Improve code maintainability"
- "Make this code cleaner"
- "Apply clean code principles"
- "Check for architectural violations"
- Any code review or quality improvement task

## ⚠️ CRITICAL: Rule #0 (The Foundation)

**NEVER REFACTOR WITHOUT TESTS**

Before applying ANY refactoring rule, you MUST:

1. **Assess current test coverage**
   - Ask: "Do you have tests for this code?"
   - Ask: "What testing framework are you using?" (Vitest, Jest, etc.)
   - Ask: "What's your current test coverage?"

2. **Write tests if missing**
   - For legacy code: Write characterization tests
   - Capture current behavior BEFORE refactoring
   - Ensure tests are self-checking (red/green)

3. **Test after EVERY change**
   - Make small changes (one rule at a time)
   - Run tests immediately after each change
   - Commit when green, revert when red

**See:** `rules/refactor-tests-first.md` for full collaboration protocol

## Rule Categories (Priority Order)

Apply rules in this order for systematic refactoring:

### 0. Testing First (MANDATORY)
- `refactor-tests-first` - The foundation, non-negotiable

### 1. Architecture (CRITICAL)
- `arch-layer-separation` - Controller/Service/Data separation
- `arch-dependency-injection` - Use DI for testability
- `arch-business-in-service` - Business logic in services, not controllers
- `arch-law-of-demeter` - Talk only to immediate friends

### 2. Single Responsibility (CRITICAL)
- `srp-one-thing` - Functions/classes do one thing
- `srp-extract-method` - Break long methods into smaller ones
- `srp-no-flag-arguments` - No boolean flags, split functions
- `srp-small-classes` - One reason to change

### 3. Function Design (HIGH)
- `func-small` - < 20 lines ideal, < 30 max
- `func-fewer-arguments` - 0-2 args ideal, 3 max
- `func-no-side-effects` - No hidden behavior
- `func-descriptive-names` - Long descriptive > short cryptic

### 4. Naming (HIGH)
- `naming-descriptive` - Names reveal intent
- `naming-no-abbreviations` - `productService` not `ps`
- `naming-class-nouns` - Classes are nouns, functions are verbs
- `naming-constants` - Named constants for magic numbers

### 5. Organization (MEDIUM)
- `org-vertical-ordering` - Related code vertically dense
- `org-declare-near-usage` - Variables near usage
- `org-downward-direction` - Functions flow top-to-bottom
- `org-comments` - Explain WHY not WHAT

### 6. Code Smells (MEDIUM-HIGH)
- `smell-duplicate-code` (CRITICAL) - DRY principle
- `smell-shotgun-surgery` (HIGH) - Scattered changes
- `smell-long-method` (HIGH) - > 30 lines
- `smell-large-class` (HIGH) - Too many responsibilities
- `smell-long-parameter-list` (MEDIUM) - > 3-4 params
- `smell-divergent-change` (MEDIUM) - Multiple reasons to change
- `smell-data-clumps` (MEDIUM) - Same data together
- `smell-primitive-obsession` (MEDIUM) - Use domain objects
- `smell-feature-envy` (MEDIUM) - Method envies another class
- `smell-speculative-generality` (MEDIUM) - YAGNI

## How to Use This Skill

### 1. Read the Relevant Rule File

Each rule has a detailed markdown file in `rules/`:

```
rules/arch-layer-separation.md
rules/naming-no-abbreviations.md
rules/smell-duplicate-code.md
```

Each file contains:
- **Impact level** (CRITICAL, HIGH, MEDIUM)
- **Symptoms** - How to recognize the smell
- **❌ Incorrect example** - What NOT to do
- **✅ Correct example** - What TO do
- **Refactoring techniques** - How to fix it
- **References** - Links to Fowler/Martin

### 2. Apply Rules Systematically

**DO:**
- Start with Rule #0 (tests)
- Apply CRITICAL rules first
- Make small changes (one rule at a time)
- Run tests after each change
- Commit when green

**DON'T:**
- Skip testing
- Apply all rules at once
- Mix multiple refactorings in one change
- Continue if tests fail

### 3. Collaboration Protocol

When refactoring, ask the user:
- "What testing framework are you using?"
- "Can I see your existing tests?"
- "Should I write characterization tests first?"
- "Which rule should we prioritize?" (if multiple smells)

### 4. Present Changes Clearly

When showing refactored code:
```markdown
## Applied: arch-layer-separation

**Issue:** Controller was accessing database directly

**Before:**
[Show violating code]

**After:**
[Show refactored code]

**Impact:** Controller is now thin (1 line), testable, follows Law of Demeter
```

## Common Refactoring Patterns

### Pattern 1: Controller Refactoring
```typescript
// ❌ Before - Violates arch-layer-separation
const database = server.diContainer.resolve('db');
const products = await database.select().from(productsTable);
// ... business logic ...

// ✅ After - Thin controller
const productService = server.diContainer.resolve('productService');
await productService.processOrder(orderId);
```

### Pattern 2: Extract Method
```typescript
// ❌ Before - Long method (smell-long-method)
function processOrder(order) {
  // 50 lines of code
}

// ✅ After - Small focused methods
function processOrder(order) {
  const validated = validateOrder(order);
  const total = calculateTotal(validated);
  await saveOrder(validated, total);
}
```

### Pattern 3: Replace Primitive with Object
```typescript
// ❌ Before - Primitive obsession
let email: string = "user@example.com";
// Validation scattered everywhere

// ✅ After - Domain object
class Email {
  constructor(private value: string) {
    if (!this.isValid(value)) throw new Error('Invalid email');
  }
  private isValid(email: string): boolean { /* ... */ }
}
```

## Progressive Disclosure

For detailed information, read these files in order of need:

1. **SKILL.md** - Overview of all 31 rules (quick reference)
2. **rules/{rule-name}.md** - Specific rule details with examples
3. **RULES_SUMMARY.md** - Summary of all rules by category
4. **README.md** - Installation and usage guide

**DO NOT** load all rules at once. Load only the relevant rule file for the current refactoring.

## Context Efficiency

To minimize context usage:
- Load SKILL.md for quick reference
- Load individual rule files as needed
- Don't load all 31 rules simultaneously
- Use RULES_SUMMARY.md for quick lookup

## Output Format

When presenting refactoring results:

```markdown
## Refactoring Summary

**Rules Applied:**
1. refactor-tests-first - Added 5 characterization tests
2. arch-layer-separation - Moved database access to service
3. naming-no-abbreviations - Renamed `ps` → `productService`

**Files Changed:**
- src/controllers/ProductController.ts
- src/services/ProductService.ts
- tests/ProductService.test.ts

**Test Results:**
✅ All 15 tests passing (5 new + 10 existing)

**Next Steps:**
- Consider applying `smell-duplicate-code` to `calculatePrice()` methods
- Consider extracting `NotificationService` (currently in ProductService)
```

## Real-World Example (Theodo Interview Failure)

This skill was built from a real interview failure. The candidate violated:

1. ❌ **Insufficient tests** - Only 1 test for entire service
2. ❌ **arch-layer-separation** - `const dbse = server.diContainer.resolve('db')`
3. ❌ **naming-no-abbreviations** - Used `dbse`, `ps`, `p`
4. ❌ **srp-extract-method** - Business logic in controller

**Applying this skill would have prevented all 4 violations.**

See `FINAL_SUMMARY.md` for the complete story.

## Troubleshooting

**Q: User asks to refactor but has no tests**
A: STOP. Apply Rule #0 first. Write characterization tests before refactoring.

**Q: Multiple smells detected, which to fix first?**
A: Follow priority: CRITICAL → HIGH → MEDIUM. Ask user if they have preference.

**Q: Tests fail after refactoring**
A: Revert the change immediately. Re-apply the refactoring in smaller steps.

**Q: User wants to skip testing**
A: Explain Rule #0 is non-negotiable. Offer to write characterization tests together.

## References

- [Martin Fowler - Refactoring](https://martinfowler.com/books/refactoring.html)
- [Robert C. Martin - Clean Code](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [Refactoring Guru](https://refactoring.guru)

## Installation

```bash
npx skills add Aymanemadidi/clean-code-refactoring-skill
```

## License

MIT
