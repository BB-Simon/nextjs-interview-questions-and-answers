# Question 12: How Do You Apply the BFF, Adapter, Factory, and Dependency Injection Patterns in Next.js?

## Interview Question

Your Next.js frontend talks to several backend services (an order service, a legacy CRM, and a payment provider). Explain how you would use Next.js as a Backend-for-Frontend (BFF), and how the Adapter, Factory, and Dependency Injection patterns help keep the integration code maintainable and testable. When are these patterns not worth it?

## Answer

### 1. Short Answer

- **BFF (Backend-for-Frontend)**: Next.js's server side (Server Components, Server Actions, Route Handlers) acts as a **frontend-specific backend** that aggregates, transforms, and secures calls to downstream services. The browser talks only to Next.js; tokens and service topology stay hidden, and the UI gets data shaped exactly for its needs.
- **Adapter**: Wraps each external API behind an **interface your app owns** (`CrmClient`, `PaymentGateway`), translating their data formats and errors into your domain types. Vendor changes stay in one place.
- **Factory**: Creates the right implementation based on configuration (real vs fake, region, tenant, provider), so callers don't use `new`/`if` chains everywhere.
- **Dependency Injection (DI)**: Services receive their dependencies (adapters, repositories, clock, logger) as parameters, instead of importing singletons. This makes them easy to test and swap. In Next.js, **lightweight function-based DI** (a composition root plus factory functions) is usually better than a DI container.

### 2. Detailed Explanation

#### Why a BFF?

| Without BFF (browser → services) | With Next.js as BFF |
|---|---|
| Browser holds service tokens or needs CORS for every service | Tokens stay server-side; same-origin requests |
| UI performs N calls and stitches data client-side | Server aggregates in parallel near the services |
| Over-fetching generic payloads | Responses tailored for each page (DTOs) |
| Service topology exposed | Internal URLs hidden |
| Each client (web, mobile) re-implements orchestration | Web-specific orchestration in Next.js; mobile can have its own BFF |

#### Adapter vs Facade vs Anti-Corruption Layer

- **Adapter**: Converts one interface to another (CRM SOAP/JSON → `Customer`).
- **Facade**: Simplifies a complex subsystem behind one entry point.
- **Anti-corruption layer** (DDD): A set of adapters protecting your domain model from a legacy model. In practice, your `server/integrations/*` folder.

### 3. Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        UI["React UI"]
    end

    subgraph BFF["Next.js BFF - server side"]
        Entry["Server Components, Server Actions, Route Handlers"]
        Svc["Checkout service: orchestration + business rules"]
        Root["Composition root: factories wire dependencies"]
        A1["OrderServiceAdapter"]
        A2["CrmAdapter"]
        A3["PaymentGateway: Stripe or Adyen"]
    end

    subgraph Downstream["Downstream services"]
        OS["Order microservice: REST"]
        CRM["Legacy CRM: XML"]
        PSP["Payment provider"]
    end

    UI -->|"same-origin, cookies"| Entry
    Entry --> Svc
    Root --> Svc
    Svc --> A1 --> OS
    Svc --> A2 --> CRM
    Svc --> A3 --> PSP
```

**Explanation:** The browser only knows Next.js. Entry points call a service that depends on **interfaces**, not vendors. The composition root (using factories) decides which concrete adapters to inject based on configuration. Swapping payment providers or mocking the CRM in tests touches only adapters and the root.

### 4. Practical Example

#### Port (interface) and adapters

```ts
// src/server/integrations/payments/payment-gateway.ts
export type Money = { amountCents: number; currency: 'USD' | 'EUR' };

export type PaymentIntent = { id: string; clientSecret: string; status: 'requires_payment' | 'succeeded' };

export interface PaymentGateway {
  createIntent(input: { orderId: string; amount: Money; customerEmail: string }): Promise<PaymentIntent>;
  refund(paymentId: string, amount?: Money): Promise<void>;
}

export class PaymentError extends Error {
  constructor(message: string, readonly retryable: boolean) {
    super(message);
  }
}
```

```ts
// src/server/integrations/payments/stripe-gateway.ts
import 'server-only';
import Stripe from 'stripe';
import type { PaymentGateway, PaymentIntent, Money } from './payment-gateway';
import { PaymentError } from './payment-gateway';

export class StripeGateway implements PaymentGateway {
  constructor(private readonly stripe: Stripe) {}

  async createIntent(input: { orderId: string; amount: Money; customerEmail: string }): Promise<PaymentIntent> {
    try {
      const pi = await this.stripe.paymentIntents.create(
        {
          amount: input.amount.amountCents,
          currency: input.amount.currency.toLowerCase(),
          receipt_email: input.customerEmail,
          metadata: { orderId: input.orderId },
        },
        { idempotencyKey: `order-${input.orderId}` }, // safe retries
      );
      return { id: pi.id, clientSecret: pi.client_secret!, status: 'requires_payment' };
    } catch (err) {
      const retryable = err instanceof Stripe.errors.StripeConnectionError;
      throw new PaymentError('Payment provider error', retryable); // vendor error → domain error
    }
  }

  async refund(paymentId: string, amount?: Money) {
    await this.stripe.refunds.create({ payment_intent: paymentId, amount: amount?.amountCents });
  }
}
```

```ts
// src/server/integrations/crm/crm-adapter.ts
import 'server-only';
import { XMLParser } from 'fast-xml-parser';

export type Customer = { id: string; email: string; tier: 'standard' | 'gold' };

export interface CrmClient {
  getCustomer(id: string): Promise<Customer | null>;
}

export class LegacyCrmAdapter implements CrmClient {
  private parser = new XMLParser();
  constructor(private readonly baseUrl: string, private readonly apiKey: string) {}

  async getCustomer(id: string): Promise<Customer | null> {
    const res = await fetch(`${this.baseUrl}/Customer.svc/Get?id=${encodeURIComponent(id)}`, {
      headers: { 'X-Api-Key': this.apiKey },
      next: { revalidate: 300, tags: [`customer:${id}`] },
      signal: AbortSignal.timeout(3000),
    });
    if (res.status === 404) return null;
    if (!res.ok) throw new Error(`CRM ${res.status}`);
    const xml = this.parser.parse(await res.text());
    const c = xml.CustomerResponse.Customer;
    return { id: String(c.CustNo), email: c.EmailAddr, tier: c.Segment === 'GLD' ? 'gold' : 'standard' };
  }
}
```

#### Factory + composition root

```ts
// src/server/container.ts — composition root (server-only)
import 'server-only';
import Stripe from 'stripe';
import { cache } from 'react';
import { StripeGateway } from './integrations/payments/stripe-gateway';
import { FakePaymentGateway } from './integrations/payments/fake-gateway';
import type { PaymentGateway } from './integrations/payments/payment-gateway';
import { LegacyCrmAdapter, type CrmClient } from './integrations/crm/crm-adapter';
import { createCheckoutService } from './services/checkout-service';
import { orderServiceClient } from './integrations/orders/order-service-client';

function createPaymentGateway(): PaymentGateway {
  switch (process.env.PAYMENT_PROVIDER) {
    case 'stripe':
      return new StripeGateway(new Stripe(process.env.STRIPE_SECRET_KEY!));
    case 'fake':
      return new FakePaymentGateway();
    default:
      throw new Error(`Unknown PAYMENT_PROVIDER: ${process.env.PAYMENT_PROVIDER}`);
  }
}

function createCrmClient(): CrmClient {
  return new LegacyCrmAdapter(process.env.CRM_URL!, process.env.CRM_API_KEY!);
}

// Stateless adapters can be process-wide singletons (no per-user state inside!)
const payments = createPaymentGateway();
const crm = createCrmClient();

// Per-request service instance (could carry request-scoped context like a logger with requestId)
export const getCheckoutService = cache(() =>
  createCheckoutService({ payments, crm, orders: orderServiceClient, now: () => new Date() }),
);
```

#### Service with injected dependencies

```ts
// src/server/services/checkout-service.ts
import 'server-only';
import type { PaymentGateway } from '../integrations/payments/payment-gateway';
import type { CrmClient } from '../integrations/crm/crm-adapter';
import type { OrderServiceClient } from '../integrations/orders/order-service-client';

type Deps = { payments: PaymentGateway; crm: CrmClient; orders: OrderServiceClient; now: () => Date };

export function createCheckoutService({ payments, crm, orders, now }: Deps) {
  return {
    async startCheckout(customerId: string, cartId: string) {
      // Parallel aggregation: BFF responsibility
      const [customer, cart] = await Promise.all([crm.getCustomer(customerId), orders.getCart(cartId)]);
      if (!customer) throw new Error('Customer not found');

      const discount = customer.tier === 'gold' ? 0.1 : 0;
      const totalCents = Math.round(cart.subtotalCents * (1 - discount));
      const order = await orders.createOrder({ cartId, customerId, totalCents, placedAt: now() });

      const intent = await payments.createIntent({
        orderId: order.id,
        amount: { amountCents: totalCents, currency: 'USD' },
        customerEmail: customer.email,
      });
      return { orderId: order.id, clientSecret: intent.clientSecret, totalCents };
    },
  };
}
```

```ts
// Unit test (Vitest) — no network, no Next.js runtime
import { describe, it, expect } from 'vitest';
import { createCheckoutService } from './checkout-service';

describe('checkout', () => {
  it('applies gold discount', async () => {
    const svc = createCheckoutService({
      crm: { getCustomer: async () => ({ id: 'c1', email: 'a@b.c', tier: 'gold' }) },
      orders: {
        getCart: async () => ({ id: 'k1', subtotalCents: 10_000 }),
        createOrder: async (o) => ({ id: 'o1', ...o }),
      } as never,
      payments: { createIntent: async () => ({ id: 'p1', clientSecret: 's', status: 'requires_payment' }), refund: async () => {} },
      now: () => new Date('2026-01-01'),
    });
    const res = await svc.startCheckout('c1', 'k1');
    expect(res.totalCents).toBe(9_000);
  });
});
```

### 5. Code Explanation

- **`PaymentGateway` interface (port)**: The service depends on this, not on Stripe. Domain types (`Money`, `PaymentIntent`) are yours.
- **`StripeGateway` (adapter)**: Translates to Stripe's API, adds an **idempotency key** (safe retries), and maps vendor errors to `PaymentError`.
- **`LegacyCrmAdapter`**: Converts XML and cryptic codes (`GLD`) into a clean `Customer`, and uses `fetch` with caching, tags, and a **timeout** (`AbortSignal.timeout`) to protect the BFF from a slow legacy system.
- **Factory (`createPaymentGateway`)**: Picks an implementation from config. Tests and local development use `fake`.
- **Composition root (`container.ts`)**: The only place that knows concrete classes. Stateless adapters are singletons; the service is created per request with `React.cache`.
- **Service**: Pure orchestration with injected dependencies, including `now()` for deterministic tests.
- **Test**: Runs without network or Next.js. This is the main payoff of DI.

### 6. When Not Worth It

- Single integration with a stable SDK: call it from a small server module; skip interfaces.
- DI containers (InversifyJS, tsyringe) add decorators/reflection and conflict with tree shaking and RSC module semantics. Function-based DI is enough.
- Don't create interfaces with exactly one implementation "for the future" unless testing needs them.

### 7. Best Practices

- BFF responses are **UI-specific DTOs**; don't proxy raw downstream payloads.
- Add **timeouts, retries with backoff (idempotent calls only), and circuit breakers** to adapters.
- Keep secrets in adapters/server modules guarded with `server-only`.
- Never store per-user state in singleton adapters.
- Propagate request IDs and auth context to downstream calls for tracing.

### 8. Common Mistakes

- Turning the BFF into a generic proxy (`/api/proxy?url=`), which creates SSRF risk and leaks topology.
- Calling downstream services sequentially when they're independent.
- Leaking vendor types (`Stripe.PaymentIntent`) across the codebase.
- Module-level singletons holding request data (cross-user leaks).

### 9. Interview Tip

Tie each pattern to a concrete pain: **BFF** (security and aggregation), **Adapter** (vendor isolation), **Factory** (configuration-driven selection), **DI** (testability). Then say clearly that you'd use **function-based DI with a composition root**, not a heavy container, and only where there's real benefit.

## Key Takeaways

- Next.js's server layer is a natural BFF: aggregate, secure, and shape data for the UI.
- Adapters isolate vendors behind domain interfaces; factories choose implementations from config.
- Function-based DI with a composition root gives testability without framework overhead.
- Add timeouts, idempotency, and tracing to every downstream integration.

## References

- [Next.js Docs: Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)
- [Sam Newman: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/)
- [Refactoring Guru: Adapter](https://refactoring.guru/design-patterns/adapter)
- [Refactoring Guru: Factory Method](https://refactoring.guru/design-patterns/factory-method)
