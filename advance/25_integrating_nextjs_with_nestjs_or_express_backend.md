# Question 25: How Do You Integrate Next.js with a Separate NestJS or Express Backend, and Design a Scalable API Architecture?

## Interview Question

Your company has a NestJS (or Express) backend that serves web, mobile, and partner clients. How should the Next.js App Router frontend integrate with it? Discuss where calls should originate (browser vs Next.js server), authentication propagation, caching, type sharing, error handling, avoiding duplicated logic, and how to design the overall API architecture for scale.

## Answer

### 1. Short Answer

Treat the NestJS/Express service as the **system of record for business logic**, and Next.js as a **presentation layer + BFF**:

- **Server-first calls**: Server Components and Server Actions call the backend **server-to-server** through a typed API client in a server-only module. This hides internal URLs and tokens, allows **caching with `fetch` tags**, reduces client JS, and avoids CORS.
- **Browser-direct calls** only where they add value (high-frequency interactions, uploads via presigned URLs, real-time), through a **narrow public API** with CORS and token auth, or through thin Next.js Route Handlers acting as a proxy.
- **Auth propagation**: The browser holds a Next.js session cookie; the BFF attaches a **short-lived access token** (JWT) to backend requests. The backend validates JWTs (JWKS) and **enforces authorization itself**. Next.js checks are for UX and defense in depth, not a replacement.
- **Contracts and types**: Generate a typed client from the backend's **OpenAPI** spec (NestJS `@nestjs/swagger` → `openapi-typescript`/`orval`), or share Zod schemas in a monorepo package. Validate responses at the boundary.
- **Caching and invalidation**: Cache public reads with `fetch` `next.tags` or `'use cache'`; the backend emits events/webhooks to trigger `revalidateTag`. Per-user calls use `no-store`.
- **No duplicated business logic**: Next.js shapes data for views; rules (pricing, permissions, workflows) live in the backend.
- **Scale**: Stateless services behind gateways, versioned APIs, idempotency keys, timeouts/retries/circuit breakers, rate limits, and observability with trace propagation.

### 2. Integration Options

| Option | How | Pros | Cons |
|---|---|---|---|
| **A. Server-to-server (recommended default)** | RSC/Actions → typed client → backend | Secure, cacheable, fewer client bundles, no CORS | Extra hop through Next.js for mutations |
| **B. Browser → backend directly** | Client fetch with Bearer token or cookie on a shared parent domain | Lower latency for interactive calls, offloads Next.js | CORS, token exposure risk, no Next.js caching |
| **C. Browser → Next.js Route Handler proxy → backend** | Rewrites or Route Handlers | Same-origin, can add auth | Pure proxying adds latency; avoid generic proxies (SSRF) |
| **D. `next.config` rewrites** | `/api/:path*` → backend | Simple same-origin routing | No server-side token injection unless combined with proxy logic |

### 3. Architecture

```mermaid
flowchart LR
    subgraph Clients["Clients"]
        Browser["Browser"]
        Mobile["Mobile app"]
        Partner["Partner integrations"]
    end

    subgraph Frontend["Next.js - presentation + BFF"]
        RSC["Server Components"]
        SA["Server Actions"]
        RH["Route Handlers: webhooks, token endpoint"]
        Client["Typed API client: server-only, OpenAPI-generated"]
    end

    Gateway["API Gateway: auth, rate limits, routing, versioning"]

    subgraph Backend["NestJS services"]
        Orders["Orders module or service"]
        Users["Users module or service"]
        Billing["Billing module or service"]
    end

    subgraph Data["Data"]
        PG[("PostgreSQL")]
        Redis[("Redis")]
        Bus["Event bus"]
    end

    Browser -->|"session cookie, same origin"| RSC
    Browser --> SA
    RSC --> Client
    SA --> Client
    Client -->|"Bearer access token + traceparent"| Gateway
    Mobile -->|"OAuth tokens"| Gateway
    Partner -->|"API keys or OAuth client credentials"| Gateway
    Gateway --> Orders
    Gateway --> Users
    Gateway --> Billing
    Orders --> PG
    Users --> PG
    Billing --> PG
    Orders --> Bus
    Bus -->|"product.updated, order.paid"| RH
    RH -->|"revalidateTag"| RSC
    Orders --> Redis
```

**Explanation:** All clients converge on one API gateway, which applies authentication, rate limits, and versioning before routing to NestJS services, so business rules exist once. Next.js calls the gateway server-to-server with the user's access token and trace headers, and receives backend events through a webhook Route Handler to invalidate its caches.

### 4. Practical Example

#### A) Typed server-only API client

```bash
# Generate types from NestJS OpenAPI
npx openapi-typescript https://api.internal.example.com/openapi.json -o src/shared/api/schema.d.ts
```

```ts
// src/shared/server/api/client.ts
import 'server-only';
import createClient, { type Middleware } from 'openapi-fetch';
import type { paths } from '@/shared/api/schema';
import { getAccessToken } from '@/shared/server/auth/session';
import { headers } from 'next/headers';

const auth: Middleware = {
  async onRequest({ request }) {
    request.headers.set('Authorization', `Bearer ${await getAccessToken()}`);
    const reqId = (await headers()).get('x-request-id');
    if (reqId) request.headers.set('x-request-id', reqId);
    return request;
  },
};

export const api = createClient<paths>({
  baseUrl: process.env.API_BASE_URL, // internal URL, never exposed to the browser
  fetch: (req) => fetch(req, { signal: AbortSignal.timeout(5_000) }),
});
api.use(auth);

export class ApiError extends Error {
  constructor(readonly status: number, readonly code: string, message: string) {
    super(message);
  }
}
```

#### B) Feature-level functions (DTO shaping, caching)

```ts
// src/features/orders/server/orders-api.ts
import 'server-only';
import { api, ApiError } from '@/shared/server/api/client';

export async function listMyOrders(page: number) {
  const { data, error, response } = await api.GET('/v1/orders', {
    params: { query: { page, limit: 20 } },
    // user-specific: don't put it in the shared Data Cache
    cache: 'no-store',
  });
  if (error) throw new ApiError(response.status, error.code ?? 'UNKNOWN', error.message ?? 'Orders API error');
  return data.items.map((o) => ({
    id: o.id,
    number: o.number,
    status: o.status,
    total: new Intl.NumberFormat('en-US', { style: 'currency', currency: o.currency }).format(o.totalCents / 100),
  }));
}

export async function getPublicCatalogCategories() {
  const res = await fetch(`${process.env.API_BASE_URL}/v1/catalog/categories`, {
    next: { revalidate: 3600, tags: ['categories'] }, // public data: cache + tag
    signal: AbortSignal.timeout(5_000),
  });
  if (!res.ok) throw new ApiError(res.status, 'CATALOG_ERROR', 'Catalog unavailable');
  return (await res.json()) as { id: string; name: string; slug: string }[];
}
```

#### C) Server Action calling the backend (idempotent mutation)

```ts
// src/features/orders/actions.ts
'use server';
import { z } from 'zod';
import { updateTag } from 'next/cache';
import { api } from '@/shared/server/api/client';

export async function reorderAction(orderId: string) {
  const id = z.string().uuid().parse(orderId);
  const { data, error } = await api.POST('/v1/orders/{id}/reorder', {
    params: { path: { id } },
    headers: { 'Idempotency-Key': `reorder-${id}-${crypto.randomUUID()}` },
  });
  if (error) return { ok: false as const, message: error.message ?? 'Could not reorder' }; // backend enforces authz
  updateTag('my-orders');
  return { ok: true as const, newOrderId: data.id };
}
```

#### D) Backend side (NestJS) — the authority

```ts
// orders.controller.ts (NestJS)
@Controller('v1/orders')
@UseGuards(JwtAuthGuard)              // validates JWT via JWKS (issuer, audience, expiry)
export class OrdersController {
  constructor(private readonly orders: OrdersService) {}

  @Get()
  list(@CurrentUser() user: AuthUser, @Query() q: ListOrdersDto) {
    return this.orders.listForCustomer(user.id, q);  // ownership enforced in service
  }

  @Post(':id/reorder')
  @Throttle({ default: { limit: 10, ttl: 60_000 } })
  reorder(@CurrentUser() user: AuthUser, @Param('id', ParseUUIDPipe) id: string, @Headers('idempotency-key') key: string) {
    return this.orders.reorder(user.id, id, key);
  }
}
```

#### E) Backend → Next.js cache invalidation webhook

```ts
// src/app/api/webhooks/backend/route.ts
import { revalidateTag } from 'next/cache';
import { createHmac, timingSafeEqual } from 'node:crypto';

export async function POST(req: Request) {
  const body = await req.text();
  const sig = req.headers.get('x-signature') ?? '';
  const expected = createHmac('sha256', process.env.BACKEND_WEBHOOK_SECRET!).update(body).digest('hex');
  if (sig.length !== expected.length || !timingSafeEqual(Buffer.from(sig), Buffer.from(expected))) {
    return new Response('Invalid signature', { status: 401 });
  }
  const event = JSON.parse(body) as { type: string; tags: string[] };
  event.tags.forEach((t) => revalidateTag(t, 'max'));
  return Response.json({ ok: true });
}
```

### 5. Code Explanation

- **`openapi-fetch` + generated `paths`**: Compile-time checked paths, params, and response types derived from NestJS's OpenAPI spec. Contract changes break the frontend build instead of production.
- **Auth middleware**: Attaches a fresh access token (refreshing if needed, see the authentication question) and the request ID to every backend call.
- **Timeouts** on all calls prevent slow backends from tying up Next.js workers.
- **DTO shaping in Next.js**: Formatting for display only. Business rules remain in NestJS.
- **`no-store` vs tagged caching**: Per-user data is never cached in shared caches; public catalog data is cached and invalidated by backend events.
- **Idempotency keys** make retried mutations safe (network retries, double clicks).
- **NestJS guards and throttling**: The backend validates JWTs and enforces ownership and rate limits for **all** clients, so Next.js isn't the only line of defense.
- **HMAC-signed webhook** with constant-time comparison for cache invalidation events.

### 6. Scalable API Architecture Principles

- **Versioned APIs** (`/v1`), backward-compatible changes, deprecation windows.
- **Gateway** for cross-cutting concerns (authn, rate limits, quotas, routing, request size limits).
- **Stateless services** + horizontal scaling; caches and sessions in Redis.
- **Pagination** (cursor-based), field selection, and compression for large responses.
- **Resilience**: timeouts, retries with backoff for idempotent calls, circuit breakers, bulkheads.
- **Events** for cross-service communication (outbox), not synchronous chains.
- **Observability**: W3C trace context propagated from Next.js into NestJS (OpenTelemetry on both sides).
- **Consider GraphQL or tRPC** only when they fit: GraphQL for diverse clients with varied data needs; tRPC when frontend and backend are both TypeScript in one monorepo and only internal clients exist.

### 7. Common Mistakes

- Duplicating business rules in Server Actions *and* NestJS (they drift apart).
- Calling the backend from Client Components with long-lived tokens in localStorage.
- Generic `/api/proxy?url=` handlers (SSRF, auth confusion).
- Sequential backend calls per page (waterfalls). Parallelize, or add aggregate endpoints.
- Caching user-specific backend responses with `force-cache`.
- Treating Next.js authorization as sufficient and leaving the backend open.

### 8. Interview Tip

Make the division of responsibilities explicit: **"NestJS owns business logic and authorization for all clients; Next.js is the web BFF that calls it server-to-server with typed contracts, caches public data, and renders."** Then cover token propagation, contract generation, and event-driven cache invalidation.

## Key Takeaways

- Default to server-to-server calls from Server Components and Actions via a typed, server-only client.
- The backend remains the authority for business rules and authorization; Next.js shapes data for views.
- Share contracts through OpenAPI or shared schemas; validate at boundaries.
- Cache public data with tags and invalidate via backend events; never share-cache user data.

## References

- [Next.js Docs: Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)
- [Next.js Docs: rewrites](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites)
- [NestJS: OpenAPI (Swagger)](https://docs.nestjs.com/openapi/introduction)
- [openapi-typescript / openapi-fetch](https://openapi-ts.dev/)
- [NestJS: Authentication](https://docs.nestjs.com/security/authentication)
