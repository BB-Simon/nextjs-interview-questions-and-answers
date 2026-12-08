# Question 19: Edge Runtime vs Node.js Runtime, Serverless, Cold Starts, and Database Connection Pooling

## Interview Question

Compare the Edge and Node.js runtimes in Next.js. How do serverless deployments affect cold starts and database connections? How do you implement connection pooling correctly in serverless and long-running environments?

## Answer

### 1. Short Answer

- **Node.js runtime** (default for pages, Route Handlers, Server Actions, and, since Next.js 16, **`proxy.ts`**): Full Node.js APIs and npm ecosystem, TCP database drivers, larger memory and CPU limits. Runs on long-lived servers, containers, or serverless functions.
- **Edge runtime** (opt-in with `export const runtime = 'edge'`): A V8-isolate runtime with **Web APIs only** (no `fs`, limited Node APIs, size limits). It starts in milliseconds and can run close to users, but **is usually far from your database**, so data-heavy routes often get *slower*. The Next.js team now recommends Node.js for most use cases.
- **Serverless** scales automatically but introduces **cold starts** (loading code and initializing clients) and **connection storms**: every concurrent function instance can open its own DB connections, exhausting PostgreSQL's limits.
- **Pooling solutions**: In long-running servers, use one **module-level pool** per process. In serverless, use an **external pooler** (PgBouncer in transaction mode, RDS Proxy, Supavisor, Neon's pooler), HTTP/WebSocket-based drivers (Neon serverless, PlanetScale), **small per-instance pools**, and runtime features such as Vercel Fluid compute's `attachDatabasePool` or equivalent to reuse instances.

### 2. Detailed Comparison

| | Node.js runtime | Edge runtime |
|---|---|---|
| APIs | Full Node.js | Web standard (fetch, Request, crypto.subtle, streams) |
| npm compatibility | Full | Packages must avoid Node built-ins/native modules |
| DB access | TCP drivers (pg, mysql2), ORMs | HTTP/WebSocket drivers only |
| Cold start | 100 ms to a few s (bundle size, init) | Very small |
| Location | Region(s) you choose, near the DB | Many PoPs near users |
| Limits | Generous memory/time (platform-dependent) | Tight CPU/memory/code size |
| ISR / some features | Supported | Some features unsupported (e.g. ISR) |
| Typical use | Almost everything | Lightweight personalization, geolocation redirects, A/B at edge (often via platform middleware) |

> **Version note:** Next.js 15.5 made the Node.js runtime stable for middleware. **Next.js 16** renamed middleware to `proxy.ts` and runs it on **Node.js**. `middleware.ts` remains (deprecated) for Edge use cases.

### 3. Latency Reality: Edge Isn't Always Faster

```mermaid
flowchart LR
    subgraph EdgeCase["Edge function far from DB"]
        U1["User in Sydney"] -->|"5 ms"| E["Edge PoP Sydney"]
        E -->|"3 queries x 150 ms"| DB1[("DB in us-east-1")]
    end
    subgraph NodeCase["Regional Node function near DB"]
        U2["User in Sydney"] -->|"150 ms once"| N["Function in us-east-1"]
        N -->|"3 queries x 2 ms"| DB2[("DB in us-east-1")]
    end
```

**Explanation:** Running compute near the user helps only if the work doesn't need the database. With three sequential queries, the edge function pays the long trip three times (~450 ms), while the regional function pays it once (~150 ms) and queries locally. **Put compute next to the data**, and use CDN caching and streaming to make users feel the speed.

### 4. Cold Starts

Causes: container or isolate boot, loading large bundles, initializing SDKs and DB clients, TLS handshakes.

Mitigations:

- Keep server bundles lean (avoid huge SDKs in hot paths; `serverExternalPackages` for heavy native packages).
- Initialize clients **lazily** and **reuse** them across invocations (module scope).
- Prefer platforms or modes that keep instances warm and handle concurrency within an instance (for example Vercel Fluid compute, Cloud Run min instances, provisioned concurrency).
- Cache aggressively so most requests never hit cold code paths.
- Use `after()` (from `next/server`) for non-critical work (logging, analytics) so responses aren't delayed.

### 5. Connection Pooling

```mermaid
flowchart TB
    subgraph Serverless["Serverless: hundreds of concurrent instances"]
        F1["Instance 1: pool max 2"]
        F2["Instance 2: pool max 2"]
        F3["Instance N: pool max 2"]
    end
    Pooler["External pooler: PgBouncer transaction mode, RDS Proxy, Supavisor"]
    PG[("PostgreSQL: max_connections 200")]

    F1 --> Pooler
    F2 --> Pooler
    F3 --> Pooler
    Pooler -->|"about 50 real connections multiplexed"| PG

    subgraph LongRunning["Long-running Node server x 4 pods"]
        P1["Pod pool max 20"]
    end
    P1 --> PG
```

**Explanation:** Serverless can create thousands of short-lived clients, more than PostgreSQL can accept. An external pooler multiplexes many client connections onto a few real ones. Long-running servers can use an in-process pool directly, but the sum of all pods' pools must stay below the DB's limit.

**Transaction-mode pooler caveats:** Session state doesn't persist across transactions. Disable **named prepared statements** if the pooler doesn't support them (newer PgBouncer versions do support them with configuration). Avoid session-level `SET`; use `SET LOCAL`/`set_config(..., true)` inside transactions. Avoid `LISTEN/NOTIFY` and advisory session locks through the pooler.

### 6. Practical Example

```ts
// src/shared/server/db/client.ts — Node.js runtime, works for servers and serverless
import 'server-only';
import { Pool } from 'pg';
import { drizzle } from 'drizzle-orm/node-postgres';
import * as schema from './schema';

declare global {
  // eslint-disable-next-line no-var
  var __pgPool: Pool | undefined; // survive dev hot-reloads
}

const isServerless = !!process.env.VERCEL || !!process.env.AWS_LAMBDA_FUNCTION_NAME;

function createPool() {
  return new Pool({
    connectionString: process.env.DATABASE_URL,      // points to the pooler in serverless
    max: isServerless ? 3 : 20,                       // small per-instance pool in serverless
    idleTimeoutMillis: isServerless ? 5_000 : 30_000,
    connectionTimeoutMillis: 5_000,
    statement_timeout: 10_000,                         // kill runaway queries
    ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: true } : undefined,
  });
}

export const pool = globalThis.__pgPool ?? createPool();
if (process.env.NODE_ENV !== 'production') globalThis.__pgPool = pool;

export const db = drizzle(pool, { schema });
```

```ts
// Edge-compatible alternative (HTTP driver) for a lightweight edge route
// src/app/api/geo-flags/route.ts
import { neon } from '@neondatabase/serverless';

export const runtime = 'edge';

const sql = neon(process.env.DATABASE_URL!);

export async function GET(request: Request) {
  const country = request.headers.get('x-vercel-ip-country') ?? 'US'; // platform-specific header
  const rows = await sql`SELECT flag, enabled FROM feature_flags WHERE country = ${country}`;
  return Response.json(rows, { headers: { 'Cache-Control': 'public, s-maxage=60' } });
}
```

```ts
// Non-blocking post-response work
// src/app/(app)/orders/actions.ts
'use server';
import { after } from 'next/server';
import { placeOrder } from '@/features/orders/server';
import { track } from '@/shared/server/analytics';

export async function placeOrderAction(cartId: string) {
  const order = await placeOrder(cartId);
  after(() => track('order_placed', { orderId: order.id })); // runs after the response is sent
  return { orderId: order.id };
}
```

### 7. Code Explanation

- **Global pool singleton**: One pool per process. The `globalThis` cache prevents dev hot reloads from creating new pools on every edit.
- **Environment-dependent sizing**: Serverless instances keep tiny pools and short idle timeouts; long-running pods keep larger pools. Always ensure `pods × max ≤ DB capacity` (minus admin/migration headroom).
- **`statement_timeout`**: Protects the DB from slow queries tying up connections.
- **Edge route with an HTTP driver**: TCP isn't available on the Edge runtime. The Neon HTTP driver works, and the response is CDN-cacheable.
- **`after()`**: Defers analytics until after the response, which reduces latency (stable since Next.js 15.1).

### 8. Decision Guidelines

- Default to the **Node.js runtime in the region nearest your primary database**.
- Use **edge** for tiny, data-light logic (redirects, header-based rewrites, flags served from edge config/KV), often handled by CDN rules instead.
- For global latency, use **CDN caching + streaming + read replicas** before moving compute to the edge.
- In serverless, **always** put a pooler in front of PostgreSQL or use a serverless-native driver.

### 9. Common Mistakes

- Moving data-heavy routes to the edge and making them slower.
- Creating a new `Pool`/`PrismaClient` per request.
- Unbounded pools in autoscaling deployments (`max: 20` × 100 instances = 2,000 connections).
- Using session features (prepared statements, `SET`) through a transaction-mode pooler without configuration.
- Assuming every npm package works on the Edge runtime.

### 10. Interview Tip

Lead with **"compute should be close to data,"** then explain **why serverless needs external pooling** with numbers (instances × pool size vs `max_connections`). Mention the Next.js 16 `proxy.ts` Node.js runtime change.

## Key Takeaways

- Node.js runtime is the default and best fit for data-driven work; Edge suits tiny, data-light logic.
- Serverless scales instances, not database connections, so use poolers or HTTP drivers.
- Reuse module-level clients; size pools against total DB capacity.
- Reduce cold-start impact with lean bundles, warm instances, caching, and `after()`.

## References

- [Next.js Docs: Edge and Node.js Runtimes](https://nextjs.org/docs/app/api-reference/edge)
- [Next.js Docs: Route Segment Config (runtime)](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)
- [Next.js Docs: after](https://nextjs.org/docs/app/api-reference/functions/after)
- [PgBouncer: Features and transaction pooling](https://www.pgbouncer.org/features.html)
- [Prisma: Connection management in serverless](https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/databases-connections)
