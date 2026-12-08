# Question 6: Design a Multi-Layer Caching Architecture for a Next.js Application

## Interview Question

Beyond Next.js's built-in caches, production systems use browser caching, CDN caching, HTTP caching headers, Redis, and database caching. Explain how all these layers interact with Request Memoization, the Data Cache, the Full Route Cache, and the Router Cache. How do you keep them consistent?

## Answer

### 1. Short Answer

A production Next.js system typically has **eight cache layers**, from closest to the user to closest to the data:

1. **Browser HTTP cache**: Honors `Cache-Control` for assets and responses.
2. **Next.js Router Cache**: RSC payloads in browser memory.
3. **CDN / edge cache**: Static assets, prerendered pages, cacheable API responses (`s-maxage`).
4. **Full Route Cache**: Prerendered HTML + RSC on the server.
5. **Data Cache / `'use cache'` store**: Cached fetch results and cached function/component outputs (disk by default; Redis/remote via cache handlers).
6. **Request Memoization**: Per-request deduplication (`fetch`, `React.cache`).
7. **Application cache (Redis)**: Explicit caching of computed data, sessions, rate-limit counters, shared across services.
8. **Database caches**: Buffer pool, query plans, materialized views, read replicas.

Consistency comes from **one invalidation strategy**: **tag-based invalidation** triggered by **domain events** (writes), propagated to each layer: `revalidateTag` / `updateTag` for Next.js caches, key deletion or pub/sub for Redis, CDN purge or short `s-maxage` + SWR, and `invalidateQueries`/`router.refresh` on the client, with **bounded staleness** (TTL) as a safety net everywhere.

### 2. Detailed Explanation

| Layer | Scope | Typical TTL | Invalidation | Must never contain |
|---|---|---|---|---|
| Browser HTTP cache | One user | Immutable assets: 1 year | New URL (hashing) | — |
| Router Cache | One tab | Seconds (configurable) | `router.refresh`, Server Actions | — |
| CDN | All users, per region | Seconds–days | Purge API, SWR expiry, `revalidate` | **Personalized responses** |
| Full Route Cache | All users | Until revalidated | `revalidatePath/Tag` | Per-user pages |
| Data Cache / `'use cache'` | All users (shared) | Profile-based | Tags, `cacheLife` | Per-user data (unless `'use cache: private'`) |
| Request Memoization | One request | Request | Automatic | — |
| Redis | All services | Explicit | `DEL`, pub/sub, versioned keys | Unencrypted secrets |
| DB | n/a | n/a | Engine-managed | — |

### 3. Visual Explanation

```mermaid
flowchart TB
    subgraph Client["Client"]
        BHC["Browser HTTP cache"]
        RCache["Router Cache"]
    end

    subgraph EdgeLayer["Edge"]
        CDN["CDN edge cache"]
    end

    subgraph App["Next.js instances x N"]
        FRC["Full Route Cache"]
        RM["Request Memoization"]
        DCH["Data Cache + use cache via shared cache handler"]
    end

    subgraph Shared["Shared infrastructure"]
        Redis[("Redis: cache handler backend + app cache + pub/sub")]
        DB[("PostgreSQL primary + read replicas")]
    end

    Writes["Writes: Server Actions, webhooks, admin"] -->|"1. commit"| DB
    Writes -->|"2. revalidateTag or updateTag"| DCH
    DCH -->|"tag invalidation shared across instances"| Redis
    Writes -->|"3. purge or rely on SWR"| CDN
    Writes -->|"4. action response refreshes"| RCache

    BHC --> CDN --> FRC --> RM --> DCH --> Redis
    DCH --> DB
```

**Explanation:** Reads flow down through the layers and stop at the first hit. Writes flow in the other direction: commit to the database first, then invalidate the Next.js cache by tag (stored in a **shared** handler so all instances see it), then deal with the CDN (purge, or rely on short `s-maxage` with stale-while-revalidate), and finally the acting user's Router Cache is refreshed by the Server Action response.

### 4. Consistency Strategies

1. **Write-through invalidation**: After a successful DB commit, invalidate tags. Never invalidate before the commit, or a concurrent read could re-cache the old value.
2. **Tag taxonomy**: Entity tags (`product:123`), collection tags (`products`), tenant tags (`tenant:acme`). Each cached read declares the tags it depends on.
3. **Bounded staleness**: Every cache entry has a TTL even when you invalidate on demand. This protects against missed events.
4. **Read-your-own-writes**: The acting user must see their change immediately: `updateTag` in Server Actions (Next.js 16), and bypass caches for the next read.
5. **Event-driven propagation**: Other services publish events (outbox pattern → queue). A consumer calls a secured revalidation endpoint.
6. **Version keys**: For Redis, include a schema version in keys (`v3:product:123`) to make deployments safe.
7. **Personalization isolation**: Never let a CDN or shared cache store responses that vary by cookie. Use `Cache-Control: private, no-store` for personalized HTML.

### 5. Practical Example

#### Data layer with Redis (cache-aside) + Next.js tags

```ts
// lib/cache/redis.ts
import 'server-only';
import { Redis } from 'ioredis';

export const redis = new Redis(process.env.REDIS_URL!, { maxRetriesPerRequest: 2 });

export async function cacheAside<T>(key: string, ttlSec: number, load: () => Promise<T>): Promise<T> {
  const hit = await redis.get(key);
  if (hit) return JSON.parse(hit) as T;
  const value = await load();
  await redis.set(key, JSON.stringify(value), 'EX', ttlSec);
  return value;
}
```

```ts
// lib/dal/products.ts  (Next.js 16 with cacheComponents: true)
import 'server-only';
import { cacheLife, cacheTag } from 'next/cache';
import { db } from '@/lib/db';
import { cacheAside } from '@/lib/cache/redis';

export async function getProduct(id: string) {
  'use cache';
  cacheTag('products', `product:${id}`);
  cacheLife('hours');
  // Redis protects the DB for consumers outside Next.js too (mobile API, workers)
  return cacheAside(`v2:product:${id}`, 600, () =>
    db.product.findUniqueOrThrow({
      where: { id },
      select: { id: true, name: true, priceCents: true, stock: true },
    }),
  );
}
```

```ts
// lib/services/products.ts — write path
import 'server-only';
import { revalidateTag } from 'next/cache';
import { db } from '@/lib/db';
import { redis } from '@/lib/cache/redis';

export async function updatePrice(id: string, priceCents: number) {
  await db.product.update({ where: { id }, data: { priceCents } }); // 1. commit
  await redis.del(`v2:product:${id}`);                               // 2. app cache
  revalidateTag(`product:${id}`, 'max');                              // 3. Next.js caches (SWR)
  await redis.publish('cache-invalidation', JSON.stringify({ tags: [`product:${id}`] })); // 4. other services
}
```

#### HTTP caching for a public API (CDN-friendly)

```ts
// app/api/public/products/[id]/route.ts
import { getProduct } from '@/lib/dal/products';

export async function GET(_: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id);
  return Response.json(product, {
    headers: {
      'Cache-Control': 'public, s-maxage=60, stale-while-revalidate=600',
      'CDN-Cache-Control': 'max-age=60', // targeted at CDNs that support it
    },
  });
}
```

### 6. Code Explanation

- **`cacheAside`**: Classic Redis pattern: try the cache, otherwise load and store with TTL. It is useful when **non-Next.js consumers** need the same cached data.
- **`'use cache'` + tags**: The Next.js layer caches the function result. With a **Redis-backed cache handler** (`cacheHandlers` config), entries and tag invalidations are shared across instances.
- **Write path order**: Commit → delete the Redis key → invalidate Next.js tags → broadcast. Invalidating after the commit avoids caching stale reads.
- **`revalidateTag(tag, 'max')`**: SWR semantics; users keep getting fast responses while fresh data loads. Use `updateTag` in Server Actions when the editor must see the result immediately.
- **CDN headers**: `s-maxage` targets shared caches only; `stale-while-revalidate` lets the CDN serve stale content while revalidating in the background.

> Layering Redis under `'use cache'` is not always necessary. If only Next.js reads the data, a shared Next.js cache handler may be enough. Add Redis when multiple services share the data or you need explicit control.

### 7. Best Practices

- Map every data source to a **cache policy** (TTL, tags, scope, personalization).
- Use **shared cache handlers** for multi-instance deployments.
- Prefer **SWR semantics** for public data and **immediate expiry** for actor-visible writes.
- Monitor **hit rates**, **staleness**, and **invalidation lag**.
- Protect against **cache stampedes**: request coalescing (memoization helps within a request), locks, or jittered TTLs.

### 8. Common Mistakes

- Caching responses with `Set-Cookie` or personalized content at the CDN.
- Invalidating before the transaction commits.
- Per-instance file-system caches behind a load balancer (users see different versions).
- No TTL safety net ("we'll always invalidate"), so a missed event means stale data forever.
- Over-layering: three caches on the same data with independent TTLs, which is hard to reason about.

### 9. Interview Tip

Present layers **from browser to database** with scope and invalidation for each, then explain **write ordering** and **tag-based invalidation propagated across instances**. Emphasize **never caching personalized responses in shared layers**.

## Key Takeaways

- Production caching spans browser, Router Cache, CDN, Next.js server caches, Redis, and the database.
- Use tag-based invalidation triggered after commits, with TTLs as a safety net.
- Shared cache handlers keep multi-instance deployments consistent.
- Personalized data must stay out of shared caches.

## References

- [Next.js Docs: Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
- [Next.js Docs: cacheHandlers](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers)
- [Next.js Docs: Self-hosting — Caching and ISR](https://nextjs.org/docs/app/guides/self-hosting#caching-and-isr)
- [MDN: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [RFC 5861: stale-while-revalidate](https://www.rfc-editor.org/rfc/rfc5861)
