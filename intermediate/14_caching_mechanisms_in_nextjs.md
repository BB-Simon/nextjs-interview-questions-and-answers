# Question 14: How Does Caching Work in Next.js?

## Interview Question

Explain the caching mechanisms in Next.js: Request Memoization, the Data Cache, the Full Route Cache, and the Router Cache. How do they differ, and how has caching behavior changed between Next.js 14, 15, and 16?

## Answer

### 1. Short Answer

Next.js has **four caching layers** (plus the newer `'use cache'` model):

| Cache | What it stores | Where | Lifetime | Purpose |
|---|---|---|---|---|
| **Request Memoization** | Return values of `fetch` (GET) / `React.cache` functions | Server memory | **One render pass** (single request) | Deduplicate identical calls within a request |
| **Data Cache** | `fetch` responses (and `'use cache'` / `unstable_cache` results) | Server, persistent (disk, or a custom handler such as Redis) | Across requests and deployments until revalidated | Avoid refetching data |
| **Full Route Cache** | Rendered HTML + RSC Payload of **static** routes | Server, persistent | Until revalidated or redeployed | Avoid re-rendering static routes |
| **Router Cache** | RSC Payloads of visited/prefetched segments | **Browser memory** | Session (with stale times) | Instant back/forward and navigation |

**Version history (important):**

- **Next.js 14**: Aggressive defaults. `fetch` was cached (`force-cache`), `GET` Route Handlers were static, and the client Router Cache reused page segments for 30 s (dynamic) or 5 min (static).
- **Next.js 15**: Defaults flipped to **uncached**: `fetch` is not cached by default, `GET` Route Handlers are dynamic, and the Router Cache `staleTimes.dynamic` default is **0** for pages (layouts are still reused; back/forward still restores).
- **Next.js 16**: Introduces **Cache Components** (`cacheComponents: true`) with the **`'use cache'`** directive, `cacheLife`, and `cacheTag` as the explicit, component/function-level caching model. `revalidateTag` takes a cache-life profile, `updateTag` and `refresh` are added for Server Actions. The Next.js team has said Cache Components will become the default in Next.js 17.

### 2. Detailed Explanation

#### 1. Request Memoization (React feature)

- Within a single server render, calling `fetch('https://api/x')` (GET) in multiple components triggers **one** network request.
- For non-`fetch` functions, wrap them with `React.cache(fn)`.
- Cleared when the request finishes. It is never shared between users.
- Applies only during React rendering (Server Components, `generateMetadata`, `generateStaticParams`), not inside Route Handlers.

#### 2. Data Cache (Next.js feature)

- Persists `fetch` results across requests and deployments (on platforms that support it).
- Controlled by `cache: 'force-cache' | 'no-store'`, `next.revalidate`, `next.tags`.
- Invalidated by time (`revalidate`), by `revalidateTag` / `updateTag`, or by `revalidatePath`.

#### 3. Full Route Cache

- At build time (or during revalidation), static routes are rendered and stored as **HTML + RSC Payload**.
- Dynamic routes (those using `cookies()`, `headers()`, `searchParams`, uncached data) **skip** it.
- Invalidating the Data Cache for a route's data also invalidates its Full Route Cache entry.

#### 4. Router Cache (client)

- Stores RSC Payloads of route segments in browser memory for prefetched and visited routes.
- Gives instant back/forward navigation and shared-layout reuse.
- Invalidated by `router.refresh()`, by Server Actions that call `revalidatePath`/`revalidateTag`/`updateTag`/`refresh`, by cookie changes in Server Actions, or by stale time expiry (`staleTimes` config, experimental).

### 3. How Do They Interact?

```mermaid
flowchart TB
    subgraph Browser["Browser"]
        RC["Router Cache: RSC Payloads per segment"]
    end

    subgraph Server["Next.js Server"]
        FRC["Full Route Cache: HTML + RSC Payload for static routes"]
        Render["React render pass"]
        RM["Request Memoization: per request"]
        DC["Data Cache: persistent fetch and use cache results"]
    end

    Source[("Data sources: DB and APIs")]

    Nav["Navigation or request"] --> RC
    RC -->|"miss"| FRC
    FRC -->|"miss or dynamic route"| Render
    Render --> RM
    RM -->|"first call in request"| DC
    DC -->|"miss or stale"| Source
```

**Explanation:** A request checks the caches from the outside in. The browser's Router Cache can satisfy navigations without any network request. If it misses, a static route may be served from the Full Route Cache without rendering. If the route must render, each data call is first deduplicated within the request (memoization), then checked against the persistent Data Cache, and only then sent to the real data source.

### 4. Practical Example

```tsx
// app/products/[id]/page.tsx  (Next.js 15/16 without cacheComponents)
import { cache } from 'react';
import { db } from '@/lib/db';

// 1) Data Cache + tags (persistent across requests)
async function getPrice(id: string) {
  const res = await fetch(`https://pricing.example.com/prices/${id}`, {
    next: { revalidate: 60, tags: [`price:${id}`] },
  });
  return (await res.json()) as { amount: number; currency: string };
}

// 2) Request Memoization for a DB call (per request only)
const getProduct = cache(async (id: string) =>
  db.product.findUnique({ where: { id }, select: { id: true, name: true } }),
);

export async function generateMetadata({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id); // query #1
  return { title: product?.name };
}

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const [product, price] = await Promise.all([getProduct(id), getPrice(id)]); // memoized + data cache
  return (
    <h1>
      {product?.name}: {price.amount} {price.currency}
    </h1>
  );
}
```

**The same with Cache Components (Next.js 16, `cacheComponents: true`):**

```tsx
// lib/data/pricing.ts
import { cacheLife, cacheTag } from 'next/cache';

export async function getPrice(id: string) {
  'use cache';
  cacheLife('minutes');      // built-in profile (stale/revalidate/expire timings)
  cacheTag(`price:${id}`);
  const res = await fetch(`https://pricing.example.com/prices/${id}`);
  return (await res.json()) as { amount: number; currency: string };
}
```

### 5. Code Explanation

- **`getPrice`** uses the Data Cache: the price is fetched at most once per 60 s across **all users and requests**, and can be invalidated precisely with `revalidateTag('price:42', 'max')`.
- **`getProduct`** uses `React.cache`: `generateMetadata` and the page share a single DB query **within one request**. The next request queries again (not persistent).
- **The route**: Without Dynamic APIs and with cached data, this route can be prerendered (Full Route Cache) and served statically, with ISR every 60 s.
- **`'use cache'` version**: The function's return value is cached, with the cache key derived from its arguments and closed-over values. `cacheLife('minutes')` selects a built-in profile, and `cacheTag` enables invalidation. This works for any async code (DB queries too), not only `fetch`.

### 6. Comparison Table

| | Request Memoization | Data Cache | Full Route Cache | Router Cache |
|---|---|---|---|---|
| Scope | One request | All requests | All requests | One user's browser session |
| Stores | Function results | Data | HTML + RSC Payload | RSC Payload |
| Opt in/out | `React.cache` / automatic for fetch | `cache`, `revalidate`, `'use cache'` | Static vs dynamic route | `staleTimes`, `router.refresh()` |
| Invalidation | End of request | `revalidateTag/Path`, `updateTag`, time | Data revalidation, redeploy | `router.refresh`, actions, time |

### 7. Best Practices

- **Be explicit**: Decide per data source whether it can be cached and for how long.
- Tag cached data so you can invalidate it on demand.
- Use `React.cache` for DB calls that multiple components need within a request.
- For new projects on Next.js 16, evaluate **Cache Components**. They make caching explicit and enable Partial Prerendering.
- When self-hosting multiple instances, configure a **shared cache handler**; the default file-system cache is per instance.

### 8. Common Mistakes

- Using Next.js 14 blog posts to reason about 15/16 defaults.
- Thinking Request Memoization persists across requests (it doesn't).
- Caching user-specific data in the shared Data Cache. Everyone will see it. Keep per-user data dynamic, or use `'use cache: private'` (an experimental variant for per-user data) only where supported.
- Forgetting the browser Router Cache when debugging "stale" UI after a mutation done outside Server Actions (use `router.refresh()`).
- Testing caching in `next dev` (different behavior from production).

### 9. Interview Tip

Name the four layers, give **scope and lifetime** for each, and explicitly mention the **Next.js 15 default change** and **Next.js 16 Cache Components**. Interviewers often use caching to check whether a candidate's knowledge is current.

## Key Takeaways

- Four layers: Request Memoization (per request), Data Cache (persistent data), Full Route Cache (static output), Router Cache (browser).
- Next.js 15 made `fetch` and GET Route Handlers uncached by default.
- Next.js 16 adds Cache Components with `'use cache'`, `cacheLife`, and `cacheTag`.
- Invalidate with tags and paths; never cache user-specific data in shared caches.

## References

- [Next.js Docs: Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
- [Next.js Docs: Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Next.js Docs: 'use cache' directive](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- [Next.js 15 release blog (caching changes)](https://nextjs.org/blog/next-15)
- [Next.js 16 release blog](https://nextjs.org/blog/next-16)
