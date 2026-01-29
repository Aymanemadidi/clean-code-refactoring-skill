# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Architectural Concerns (arch)

**Impact:** CRITICAL
**Description:** Proper layer separation is fundamental to maintainability. Violating architectural boundaries (controller knowing about database, business logic in controllers) creates tight coupling and makes code impossible to test or change safely.

## 2. Single Responsibility (srp)

**Impact:** CRITICAL
**Description:** The Single Responsibility Principle states that a class/function should have one reason to change. Violating SRP creates fragile code that breaks unexpectedly when requirements evolve.

## 3. Function Design (func)

**Impact:** HIGH
**Description:** Well-designed functions are the building blocks of clean code. Small, focused functions with descriptive names and minimal arguments make code understandable and maintainable.

## 4. Naming & Clarity (naming)

**Impact:** HIGH
**Description:** Code is read far more often than it's written. Clear, descriptive names eliminate the need for comments and make the code self-documenting. Cryptic abbreviations waste cognitive load.

## 5. Code Organization (org)

**Impact:** MEDIUM
**Description:** Code organization affects how quickly developers can understand and navigate the codebase. Well-organized code flows naturally from top to bottom.

## 6. Code Smells (smell)

**Impact:** MEDIUM-LOW
**Description:** Code smells indicate deeper design problems. Recognizing and refactoring them prevents technical debt from accumulating.
