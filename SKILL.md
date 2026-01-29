---
name: clean-code-refactoring
description: Refactoring guidelines based on Martin Fowler's "Refactoring" and Robert C. Martin's "Clean Code". This skill should be used when writing, reviewing, or refactoring code to ensure maintainability, readability, and proper architecture. Triggers on tasks involving code smells, architectural violations, naming issues, or general code quality improvements.
license: MIT
metadata:
  author: Martin Fowler & Robert C. Martin
  version: "1.0.0"
---

# Clean Code Refactoring

Comprehensive refactoring guide based on Martin Fowler's "Refactoring" and Robert C. Martin's "Clean Code". Contains 31 rules across 6 categories + Rule #0 (testing), prioritized by impact to guide systematic refactoring toward maintainable, understandable code.

## When to Apply

Reference these guidelines when:
- Refactoring existing code (the most important time)
- Writing new code from scratch
- Reviewing code for maintainability issues
- Identifying and fixing code smells
- Improving architectural layering
- Enhancing code readability

## ⚠️ THE GOLDEN RULE (Rule #0)

**`refactor-tests-first`** - **NEVER refactor without tests. This is non-negotiable.**

Before applying ANY other rule in this skill, you MUST have solid tests. Martin Fowler's first step in refactoring is ALWAYS: "Ensure you have solid tests for that section of code."

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 0 | **Testing First (MANDATORY)** | **CRITICAL** | `refactor-` |
| 1 | Architectural Concerns | CRITICAL | `arch-` |
| 2 | Single Responsibility | CRITICAL | `srp-` |
| 3 | Function Design | HIGH | `func-` |
| 4 | Naming & Clarity | HIGH | `naming-` |
| 5 | Code Organization | MEDIUM | `org-` |
| 6 | Code Smells | MEDIUM-LOW | `smell-` |

## Quick Reference

### 0. Testing First (MANDATORY - Rule #0)

- `refactor-tests-first` - Never refactor without tests. Write characterization tests for legacy code. Collaborate with user on testing strategy. Run tests after every small change.

### 1. Architectural Concerns (CRITICAL)

- `arch-layer-separation` - Separate controller, service, and data layers
- `arch-dependency-injection` - Use DI to decouple dependencies
- `arch-business-in-service` - Keep business logic out of controllers
- `arch-law-of-demeter` - A class should only know its direct dependencies

### 2. Single Responsibility (CRITICAL)

- `srp-one-thing` - Functions/classes should do one thing well
- `srp-extract-method` - Extract long methods into smaller named methods
- `srp-no-flag-arguments` - Split methods instead of using boolean flags
- `srp-small-classes` - Classes should be small and focused

### 3. Function Design (HIGH)

- `func-small` - Functions should be small (ideally < 20 lines)
- `func-fewer-arguments` - Prefer 0-2 arguments, max 3
- `func-no-side-effects` - Functions shouldn't have hidden side effects
- `func-descriptive-names` - Use long descriptive names over comments

### 4. Naming & Clarity (HIGH)

- `naming-descriptive` - Names should reveal intent clearly
- `naming-no-abbreviations` - Avoid cryptic abbreviations (dbse, ps, p)
- `naming-class-nouns` - Classes are nouns, functions are verbs
- `naming-constants` - Replace magic numbers with named constants

### 5. Code Organization (MEDIUM)

- `org-vertical-ordering` - Related code appears vertically dense
- `org-declare-near-usage` - Declare variables close to usage
- `org-downward-direction` - Functions flow top-to-bottom
- `org-comments` - Explain yourself in code, not comments. Comments explain WHY not WHAT

### 6. Code Smells (MEDIUM-LOW)

- `smell-duplicate-code` - Same code structure in multiple places (CRITICAL)
- `smell-shotgun-surgery` - One change affects many classes (HIGH)
- `smell-long-method` - Methods that are too long (HIGH)
- `smell-large-class` - Classes trying to do too much (HIGH)
- `smell-long-parameter-list` - More than 3-4 parameters (MEDIUM)
- `smell-divergent-change` - One class changes for multiple reasons (MEDIUM)
- `smell-data-clumps` - Same data items together repeatedly (MEDIUM)
- `smell-primitive-obsession` - Using primitives instead of small objects (MEDIUM)
- `smell-feature-envy` - Method more interested in another class (MEDIUM)
- `smell-speculative-generality` - Code designed for future needs (MEDIUM)
- `smell-comments` - See org-comments for proper comment usage

## How to Use

Read individual rule files for detailed explanations and code examples:

```
rules/arch-layer-separation.md
rules/naming-no-abbreviations.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect code example with explanation
- Correct code example with explanation
- Additional context and refactoring techniques

## Full Compiled Document

For the complete guide with all rules expanded: `AGENTS.md`
