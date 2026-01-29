---
title: Data Clumps Code Smell
impact: MEDIUM
impactDescription: Same data items appearing together repeatedly
tags: smell, refactoring, data-structures, extract-class
---

## Data Clumps Code Smell

**Impact: MEDIUM**

When the same group of data items appears together in multiple places, it's a Data Clump. They should be a class.

**Symptoms:**
- Same 3+ parameters passed to multiple functions
- Same fields in multiple classes
- Related primitive values always together

**Refactoring: Extract Class or Introduce Parameter Object**

```typescript
// ❌ Data clumps
function calculateShipping(
  streetAddress: string,
  city: string,
  state: string,
  zipCode: string
) { }

function validateAddress(
  streetAddress: string,
  city: string,
  state: string,
  zipCode: string
) { }

// ✅ Extract into class
class Address {
  constructor(
    public street: string,
    public city: string,
    public state: string,
    public zipCode: string
  ) {}
}

function calculateShipping(address: Address) { }
function validateAddress(address: Address) { }
```

Reference: [Refactoring - Data Clumps](https://refactoring.guru/smells/data-clumps)
