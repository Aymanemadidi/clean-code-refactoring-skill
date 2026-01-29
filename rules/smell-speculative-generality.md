---
title: Speculative Generality Code Smell
impact: MEDIUM
impactDescription: Code designed for future needs that may never come
tags: smell, yagni, refactoring, simplicity, over-engineering
---

## Speculative Generality Code Smell

**Impact: MEDIUM**

Speculative Generality occurs when code is made more general or flexible than necessary, trying to handle cases that don't exist yet and may never exist.

**Symptoms:**
- Abstract classes with only one implementation
- Parameters that are never used
- Methods that are never called
- "We might need this someday..."
- Overly flexible configuration
- Unnecessary design patterns

**Related Principle:** YAGNI (You Aren't Gonna Need It)

**Refactoring: Collapse Hierarchy, Inline Function, Remove Dead Code**

```typescript
// ❌ Speculative Generality - over-engineered for "future needs"

// Abstract class with only ONE implementation
abstract class PaymentProcessor {
  abstract processPayment(amount: number): Promise<void>;
  abstract refundPayment(transactionId: string): Promise<void>;
  abstract getTransactionHistory(): Promise<Transaction[]>;
}

// Only one concrete implementation exists
class StripePaymentProcessor extends PaymentProcessor {
  async processPayment(amount: number): Promise<void> {
    // Stripe implementation
  }

  async refundPayment(transactionId: string): Promise<void> {
    // Stripe implementation
  }

  async getTransactionHistory(): Promise<Transaction[]> {
    // Stripe implementation
  }
}

// No other payment processors exist or are planned!
// ❌ Unnecessary abstraction

// ✅ Simple and direct - add abstraction when you have 2+ implementations
class PaymentProcessor {
  async processPayment(amount: number): Promise<void> {
    // Stripe implementation directly
  }

  async refundPayment(transactionId: string): Promise<void> {
    // Stripe implementation directly
  }

  async getTransactionHistory(): Promise<Transaction[]> {
    // Stripe implementation directly
  }
}

// When you add PayPal later, THEN extract the interface
```

**Unused parameters "for future flexibility":**

```typescript
// ❌ Speculative parameters
class UserService {
  createUser(
    email: string,
    password: string,
    options?: {
      sendWelcomeEmail?: boolean;    // ❌ Always undefined, never used
      customTemplate?: string;        // ❌ Always undefined, never used
      emailProvider?: 'sendgrid' | 'mailgun'; // ❌ Always undefined, never used
    }
  ) {
    // options is never actually used
    const user = { email, password };
    this.db.save(user);
  }
}

// "We might need those options someday!"
// ❌ They add complexity NOW for hypothetical future

// ✅ Keep it simple - add parameters when you need them
class UserService {
  createUser(email: string, password: string) {
    const user = { email, password };
    this.db.save(user);
  }
}

// When you need email options, add them then!
```

**Over-flexible configuration:**

```typescript
// ❌ Speculative configuration system
interface AppConfig {
  database: {
    type: 'postgres' | 'mysql' | 'mongodb' | 'sqlite'; // Only using postgres
    host: string;
    port: number;
    ssl: boolean;
    poolSize: number;
    timeout: number;
    retryAttempts: number; // Never configured
    retryDelay: number;    // Never configured
  };
  cache: {
    enabled: boolean;      // Always true
    provider: 'redis' | 'memcached' | 'memory'; // Only using redis
    ttl: number;
  };
  logging: {
    level: 'debug' | 'info' | 'warn' | 'error';
    format: 'json' | 'text' | 'custom'; // Only using json
    customFormatter?: (log: any) => string; // Never used
  };
}

// Most of these options are never changed from defaults!
// ❌ Premature flexibility

// ✅ Start simple - current actual needs
interface AppConfig {
  databaseUrl: string;  // postgres://...
  redisUrl: string;
  logLevel: 'debug' | 'info' | 'warn' | 'error';
}

// Add configuration options when you actually need them
```

**Unused methods "we might need later":**

```typescript
// ❌ Speculative methods
class ProductRepository {
  findById(id: number): Promise<Product> {
    // ✅ Used
  }

  findAll(): Promise<Product[]> {
    // ✅ Used
  }

  findByCategory(category: string): Promise<Product[]> {
    // ❌ Never called anywhere - "we might need it"
  }

  findByPriceRange(min: number, max: number): Promise<Product[]> {
    // ❌ Never called anywhere - "future feature"
  }

  findByTags(tags: string[]): Promise<Product[]> {
    // ❌ Never called anywhere - "could be useful"
  }

  findBySku(sku: string): Promise<Product> {
    // ❌ Never called anywhere - "just in case"
  }
}

// ✅ Only implement what you need NOW
class ProductRepository {
  findById(id: number): Promise<Product> {
    // ✅ Actually used
  }

  findAll(): Promise<Product[]> {
    // ✅ Actually used
  }

  // Add other methods when you need them!
}
```

**Plugin system nobody uses:**

```typescript
// ❌ Built a plugin system "for extensibility"
interface Plugin {
  name: string;
  version: string;
  init(app: Application): void;
  onRequest?(req: Request): void;
  onResponse?(res: Response): void;
  onError?(error: Error): void;
}

class PluginManager {
  private plugins: Plugin[] = [];

  register(plugin: Plugin) { /* ... */ }
  unregister(pluginName: string) { /* ... */ }
  executeHook(hook: keyof Plugin, ...args: any[]) { /* ... */ }
}

// No plugins exist! Nobody asked for this!
// ✅ Remove until you have 2+ plugins that need it
```

**Fowler's Guideline:** "Only add generality when you need it, and you can see how it will be used. Don't add it just because you think you might need it."

**The YAGNI Principle:**
- You Aren't Gonna Need It
- Build for TODAY's requirements
- Refactor TOMORROW when requirements change
- Premature abstraction is as bad as premature optimization

**When is generality appropriate?**
- ✅ You have 2+ actual use cases NOW
- ✅ A requirement is explicitly stated
- ✅ You're building a library/framework that others will extend
- ❌ "We might need this someday"
- ❌ "It's more flexible this way"
- ❌ "What if we want to support X in the future?"

Reference: [Refactoring - Speculative Generality](https://refactoring.guru/smells/speculative-generality)
