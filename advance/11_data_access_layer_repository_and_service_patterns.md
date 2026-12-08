# Question 11: How Do You Design a Data Access Layer with Repository and Service Patterns in Next.js?

## Interview Question

Design the server-side data architecture of a Next.js application. Explain the Data Access Layer (DAL), the Repository pattern, and the Service Layer pattern, how they interact with Server Components, Server Actions, and Route Handlers, and how they enforce security. When is this architecture overkill?

## Answer

### 1. Short Answer

A layered server architecture separates concerns:

- **Entry points** (Server Components, Server Actions, Route Handlers) handle **transport**: parse input, call services, render or return responses.
- **Service layer** holds **business logic and authorization**: use cases such as "place order," "invite member." It orchestrates repositories, enforces rules, and emits events.
- **Repository layer** encapsulates **persistence**: SQL/ORM queries for one aggregate (orders, users), returning domain or DB types.
- **DAL** (Next.js's recommended term) is the server-only boundary that **verifies the session, enforces authorization, and returns minimal DTOs** for rendering. In practice it is the read side of the service layer, plus the auth helpers.

Next.js's security guidance strongly recommends a DAL: **all data access goes through server-only functions that check auth and return safe DTOs**, so no component queries the DB ad hoc and nothing sensitive leaks into Client Component props.

### 2. Detailed Explanation

| Layer | Responsibilities | Knows about | Must not |
|---|---|---|---|
| Entry (RSC/Action/Route) | Parse/validate input, call service, render/respond, revalidate | Service API, HTTP/React | Contain SQL or business rules |
| Service / DAL | Authn/authz, business rules, transactions, DTO mapping, cache tags | Repositories, session | Know about React/HTTP specifics |
| Repository | Queries, mapping rows ↔ entities | DB client/ORM | Check permissions or know the user |
| Infrastructure | DB pool, Redis, queues, external APIs | Drivers | Contain business rules |

**Why DTOs?** Server Components can pass anything to Client Components, and every prop is serialized into the page. Returning `user` rows directly risks leaking `passwordHash`, `stripeCustomerId`, or internal flags. DTOs make the boundary explicit.

### 3. Architecture

```mermaid
flowchart TB
    subgraph Entry["Entry points - transport"]
        RSC["Server Components"]
        SA["Server Actions"]
        RH["Route Handlers"]
    end

    subgraph DALayer["Data Access Layer / Services - server-only"]
        Auth["verifySession + permissions"]
        Q["Queries: read use cases returning DTOs"]
        Cmd["Commands: write use cases with transactions"]
    end

    subgraph Repo["Repositories"]
        OR["OrderRepository"]
        UR["UserRepository"]
    end

    subgraph Infra["Infrastructure"]
        DB[("PostgreSQL via Drizzle or Prisma")]
        Cache[("Redis")]
        Bus["Event bus or queue"]
    end

    RSC --> Q
    SA --> Cmd
    RH --> Q
    RH --> Cmd
    Q --> Auth
    Cmd --> Auth
    Q --> OR
    Q --> UR
    Cmd --> OR
    OR --> DB
    UR --> DB
    Q --> Cache
    Cmd --> Bus
```

**Explanation:** Entry points are thin adapters. Every read and write passes through the service/DAL layer, which authenticates, authorizes, applies business rules, and shapes output. Repositories are the only code that talks to the database. Because all paths share this layer, authorization can't be skipped by calling a different entry point.

### 4. Folder Structure

```text
src/
├── app/                              # routing + entry points only
│   └── (app)/orders/
│       ├── page.tsx                  # RSC → orderQueries.listForCurrentUser()
│       └── actions.ts                # Server Actions → orderCommands.cancel()
├── server/
│   ├── auth/
│   │   ├── session.ts                # cookie/session primitives
│   │   └── dal.ts                    # verifySession, requirePermission
│   ├── db/
│   │   ├── client.ts                 # pooled DB client
│   │   └── schema.ts                 # Drizzle schema
│   ├── repositories/
│   │   └── order-repository.ts
│   └── services/
│       └── orders/
│           ├── order-queries.ts      # read side (DAL) → DTOs
│           ├── order-commands.ts     # write side → transactions, events
│           └── dto.ts
```

### 5. Practical Example (Drizzle + PostgreSQL)

```ts
// src/server/repositories/order-repository.ts
import 'server-only';
import { and, desc, eq, lt } from 'drizzle-orm';
import { db, type Tx } from '@/server/db/client';
import { orders, orderItems } from '@/server/db/schema';

export const orderRepository = {
  async findPageByCustomer(customerId: string, cursor: Date | null, limit: number) {
    return db
      .select()
      .from(orders)
      .where(and(eq(orders.customerId, customerId), cursor ? lt(orders.createdAt, cursor) : undefined))
      .orderBy(desc(orders.createdAt))
      .limit(limit + 1); // fetch one extra to know if there's a next page
  },

  async findByIdForCustomer(id: string, customerId: string) {
    const [row] = await db
      .select()
      .from(orders)
      .where(and(eq(orders.id, id), eq(orders.customerId, customerId)))
      .limit(1);
    return row ?? null;
  },

  async markCancelled(tx: Tx, id: string) {
    await tx.update(orders).set({ status: 'cancelled', cancelledAt: new Date() }).where(eq(orders.id, id));
  },

  async itemsFor(tx: Tx, orderId: string) {
    return tx.select().from(orderItems).where(eq(orderItems.orderId, orderId));
  },
};
```

```ts
// src/server/services/orders/dto.ts
export type OrderSummaryDTO = {
  id: string;
  number: string;
  status: 'pending' | 'paid' | 'shipped' | 'cancelled';
  totalFormatted: string;
  createdAt: string; // ISO string: serializable and explicit
};
```

```ts
// src/server/services/orders/order-queries.ts — DAL (read side)
import 'server-only';
import { cache } from 'react';
import { verifySession } from '@/server/auth/dal';
import { orderRepository } from '@/server/repositories/order-repository';
import type { OrderSummaryDTO } from './dto';

const money = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });

export const listOrdersForCurrentUser = cache(async (cursor: string | null) => {
  const { userId } = await verifySession(); // authn at the data boundary
  const rows = await orderRepository.findPageByCustomer(userId, cursor ? new Date(cursor) : null, 20);
  const hasMore = rows.length > 20;
  const page = rows.slice(0, 20);

  const items: OrderSummaryDTO[] = page.map((o) => ({
    id: o.id,
    number: o.number,
    status: o.status,
    totalFormatted: money.format(o.totalCents / 100),
    createdAt: o.createdAt.toISOString(),
  }));

  return { items, nextCursor: hasMore ? page.at(-1)!.createdAt.toISOString() : null };
});
```

```ts
// src/server/services/orders/order-commands.ts — write side
import 'server-only';
import { db } from '@/server/db/client';
import { verifySession } from '@/server/auth/dal';
import { orderRepository } from '@/server/repositories/order-repository';
import { inventoryRepository } from '@/server/repositories/inventory-repository';
import { publish } from '@/server/infra/events';

export class OrderNotCancellableError extends Error {}

export async function cancelOrder(orderId: string) {
  const { userId } = await verifySession();
  const order = await orderRepository.findByIdForCustomer(orderId, userId); // ownership check (IDOR-safe)
  if (!order) throw new OrderNotCancellableError('Order not found');
  if (order.status !== 'pending' && order.status !== 'paid') {
    throw new OrderNotCancellableError('Order can no longer be cancelled');
  }

  await db.transaction(async (tx) => {
    await orderRepository.markCancelled(tx, order.id);
    const items = await orderRepository.itemsFor(tx, order.id);
    await inventoryRepository.restock(tx, items); // business rule: return stock
  });

  await publish('order.cancelled', { orderId: order.id, userId }); // refunds handled async
  return { orderId: order.id };
}
```

```ts
// src/app/(app)/orders/actions.ts — thin entry point
'use server';

import { z } from 'zod';
import { updateTag } from 'next/cache';
import { cancelOrder, OrderNotCancellableError } from '@/server/services/orders/order-commands';

export async function cancelOrderAction(orderId: string) {
  const id = z.string().uuid().safeParse(orderId);
  if (!id.success) return { ok: false as const, error: 'Invalid order id' };
  try {
    await cancelOrder(id.data);
    updateTag(`orders:${id.data}`);
    return { ok: true as const };
  } catch (e) {
    if (e instanceof OrderNotCancellableError) return { ok: false as const, error: e.message };
    throw e;
  }
}
```

### 6. Code Explanation

- **Repository**: Pure persistence. `findByIdForCustomer` encodes ownership in the query itself, so a guessed ID from another customer returns `null`. The `limit + 1` trick determines `hasMore` without a `COUNT(*)`.
- **DTO**: Explicit, serializable, formatted for display. There are no internal columns.
- **Queries (DAL)**: `verifySession()` runs before any data access. `React.cache` dedupes within a request. Cursor pagination is stable for growing data.
- **Commands**: Business rules (status checks), a **transaction** for multi-table consistency, and an **event** for slow side effects (refunds, emails), which keeps the request fast.
- **Action**: Validates input shape, maps domain errors to user-friendly results, and invalidates caches.

### 7. Best Practices

- Mark all DAL/service/repository modules with `import 'server-only'`.
- Authorization lives in **services/DAL**, never only in UI or proxy.
- Return **DTOs**; consider React taint APIs for extra protection.
- Use transactions for multi-step writes; move slow side effects to queues.
- Keep repositories free of user context (inject IDs) for reuse in jobs and scripts.

### 8. When It's Overkill

- Small apps or prototypes: a single `lib/data.ts` with auth-checked functions (a "thin DAL") is enough.
- Don't add repository interfaces "for swapping databases" unless that's a real requirement. The ORM is already an abstraction.
- Avoid one-to-one pass-through services that only call a repository method.

### 9. Common Mistakes

- Querying the DB directly in pages "just this once," which bypasses authorization.
- Returning ORM entities to Client Components.
- Business logic in Server Actions, so it gets duplicated in Route Handlers later.
- Authorization in repositories mixed with queries, which makes them hard to reuse in background jobs.

### 10. Interview Tip

Lead with **security**: "the DAL is where authorization and DTO shaping happen, so every entry point is safe by construction." Then show layering, a transaction example, and say when you'd simplify.

## Key Takeaways

- Entry points are thin; services/DAL hold auth and business rules; repositories hold queries.
- DTOs prevent sensitive data from leaking into the RSC payload.
- Ownership and tenancy checks belong in queries and services (IDOR prevention).
- Scale the layering to project size; avoid ceremony in small apps.

## References

- [Next.js Docs: Data Security — Data Access Layer](https://nextjs.org/docs/app/guides/data-security)
- [Next.js Blog: How to Think About Security in Next.js](https://nextjs.org/blog/security-nextjs-server-components-actions)
- [Martin Fowler: Repository](https://martinfowler.com/eaaCatalog/repository.html)
- [Martin Fowler: Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html)
