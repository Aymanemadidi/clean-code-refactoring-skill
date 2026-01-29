---
title: Classes Are Nouns, Functions Are Verbs
impact: MEDIUM
impactDescription: Follow naming conventions - classes noun phrases, functions verb phrases
tags: naming, conventions, classes, functions
---

## Classes Are Nouns, Functions Are Verbs

**Impact: MEDIUM**

Class and object names should be noun phrases. Function names should be verb phrases. This makes the code read naturally.

**Classes (nouns):**

```typescript
// ✅ Good class names (nouns)
class Product { }
class OrderProcessor { }
class EmailNotificationService { }
class ShoppingCart { }

// ❌ Bad class names (verbs or vague)
class ProcessData { } // ❌ Verb
class Manager { } // ❌ Too vague
class Info { } // ❌ Meaningless
```

**Functions (verbs):**

```typescript
// ✅ Good function names (verbs)
function calculateTotal() { }
function sendEmail() { }
function validateProduct() { }
function isValid() { }

// ❌ Bad function names (nouns)
function product() { } // ❌ Noun
function data() { } // ❌ Noun
```

Reference: [Clean Code - Class Names](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
