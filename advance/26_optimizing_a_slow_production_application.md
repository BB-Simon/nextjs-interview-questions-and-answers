# Question 26: Scenario — A Next.js Production Application Is Slow. How Do You Diagnose and Fix It?

## Interview Question

Users report that your Next.js application has become slow: product pages take 4–6 seconds to show content, the dashboard feels sluggish when typing, and server costs have tripled. Walk through how you would investigate and fix it, step by step.

## Answer

### 1. Short Answer

Follow a **measure → localize → hypothesize → fix → verify → guard** loop:

1. **Measure where it's slow** using field data (Web Vitals per route: LCP vs INP vs TTFB), server metrics (p95 latency, CPU, memory per route), and traces.
2. **Localize** by splitting the problem into **server time** (TTFB: rendering, data, caches), **network/delivery** (CDN hit ratio, payload sizes), and **client time** (JS size, hydration, long tasks).
3. **Common root causes** in Next.js apps:
   - Routes **accidentally dynamic** (cookies/headers read in a root layout; `force-dynamic` everywhere; Next.js 15+ uncached `fetch` defaults after an upgrade) → no CDN or Full Route Cache hits, and costs explode.
   - **Request waterfalls** (sequential awaits, nested async layouts).
   - **N+1 queries**, missing indexes, connection pool exhaustion.
   - **Calling own API routes** from Server Components.
   - **Oversized RSC payloads** (huge props to Client Components).
   - **Too much client JS** (`'use client'` at the top of trees, heavy libraries, providers wrapping everything) → poor INP.
   - **Unoptimized images / LCP behind Suspense or client fetching.**
   - **Per-instance caches** in multi-instance deployments (low hit rates), or cache stampedes.
4. **Fix the biggest contributor first**, verify with the same metrics, then add **guardrails** (build-output checks, budgets, alerts).

### 2. Investigation Flow

```mermaid
flowchart TD
    Start["Users report slowness"] --> RUM{"Which metric is bad? RUM by route"}
    RUM -->|"High TTFB"| Server["Server side"]
    RUM -->|"Good TTFB, bad LCP"| Delivery["Delivery and render path"]
    RUM -->|"Bad INP"| ClientJS["Client JavaScript"]

    Server --> S1{"Route static or dynamic in build output?"}
    S1 -->|"unexpectedly dynamic"| FixDyn["Remove dynamic APIs from shared layouts, add caching or PPR"]
    S1 -->|"dynamic by design"| S2["Trace the request: which spans are slow?"]
    S2 --> S3["Waterfalls: parallelize, stream with Suspense"]
    S2 --> S4["DB: N+1, missing indexes, pool waits"]
    S2 --> S5["Upstream APIs: timeouts, caching, tags"]

    Delivery --> D1["LCP element: image size, preload, in shell?"]
    Delivery --> D2["CDN hit ratio, cache headers"]
    Delivery --> D3["HTML + RSC payload size"]

    ClientJS --> C1["Bundle analysis per route"]
    ClientJS --> C2["Hydration cost: large client trees"]
    ClientJS --> C3["Long tasks: handlers, third-party scripts"]
```

**Explanation:** Real-user metrics tell you **which kind** of slowness you have. High TTFB points to the server and caching. Good TTFB with bad LCP points to resource delivery and render path. Bad INP points to client JavaScript. Each branch has a short list of typical Next.js causes to check.

### 3. Step-by-Step Walkthrough with Fixes

#### Step 1 — Check the build output for accidental dynamic rendering

```text
Route (app)
├ ƒ /                     ← was ○ before the last release!
├ ƒ /products/[slug]      ← was ● (SSG/ISR)
```

**Root cause found:** A new `getCurrentUser()` call (reading `cookies()`) was added to `app/layout.tsx` for the header avatar. In the classic model, that makes **every route dynamic**.

**Fix:** Move the user-specific part into a small component inside Suspense (or a client component fetching `/api/me`), and keep layouts static:

```tsx
// app/layout.tsx — before: await getCurrentUser() here (made everything dynamic)
import { Suspense } from 'react';
import { UserMenu, UserMenuSkeleton } from '@/features/accounts/components/user-menu';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <header>
          <Logo />
          <Suspense fallback={<UserMenuSkeleton />}>
            <UserMenu /> {/* reads cookies: dynamic hole (PPR with Cache Components) */}
          </Suspense>
        </header>
        {children}
      </body>
    </html>
  );
}

function Logo() {
  return <a href="/">Acme</a>;
}
```

Add a guardrail so it can't happen silently again: `export const dynamic = 'error'` on key static pages (classic model), or a CI check on the build output.

#### Step 2 — Remove waterfalls and self-API calls

```tsx
// Before: sequential + HTTP hop to own API
const product = await fetch(`${process.env.SITE_URL}/api/products/${slug}`).then((r) => r.json());
const reviews = await getReviews(product.id);
const related = await getRelated(product.categoryId);

// After: direct DAL calls, parallel where independent, streaming for slow parts
const product = await getProduct(slug); // cached ('use cache' / fetch tags)
return (
  <>
    <ProductHero product={product} />
    <Suspense fallback={<ReviewsSkeleton />}><Reviews productId={product.id} /></Suspense>
    <Suspense fallback={<RelatedSkeleton />}><Related categoryId={product.categoryId} /></Suspense>
  </>
);
```

#### Step 3 — Fix database hot spots

```sql
-- Found via traces + pg_stat_statements: reviews query does a sequential scan
EXPLAIN ANALYZE SELECT id, rating, body FROM reviews WHERE product_id = $1 ORDER BY created_at DESC LIMIT 10;
CREATE INDEX CONCURRENTLY idx_reviews_product_created ON reviews (product_id, created_at DESC);
```

```ts
// N+1 fix: batch author lookups instead of one query per review
const reviews = await db.query.reviews.findMany({
  where: (r, { eq }) => eq(r.productId, productId),
  with: { author: { columns: { id: true, displayName: true } } }, // single joined query
  limit: 10,
});
```

Also check **pool saturation** (requests waiting for connections). Size pools against DB limits, and use a pooler in serverless.

#### Step 4 — Shrink the RSC payload and client JS

```tsx
// Before: passing full objects (with descriptions, variants, internal fields) to a client list
<ProductGridClient products={products} />   // 1.8 MB HTML + payload

// After: server-rendered grid; only the interactive part is client-side with minimal props
<ProductGrid products={products.map(({ id, name, price, thumb }) => ({ id, name, price, thumb }))} />
```

- Run the bundle analyzer; move markdown/date/highlighting libs to Server Components; lazy-load modals and charts with `next/dynamic`.
- Move `'use client'` from page-level components to leaves.
- Narrow context providers to subtrees, split contexts, or use selector-based stores.

#### Step 5 — Fix dashboard INP

- Profile in Chrome DevTools Performance with CPU throttling: long tasks on each keystroke from filtering 20k rows and re-rendering a big table.
- Fix: `useDeferredValue` for the filter, virtualization (`@tanstack/react-virtual`), and memoization (or the React Compiler). Move filtering to the server (URL params) for very large sets.
- Defer third-party scripts (`lazyOnload`) and remove unused tags.

#### Step 6 — Fix caching infrastructure

- Multi-instance deployment with the default file-system cache → **shared Redis cache handler**.
- Upgrade to Next.js 15+ changed `fetch` defaults → add explicit `cache`/`revalidate`/tags (or adopt `'use cache'`).
- Add CDN `stale-while-revalidate`; pre-warm top pages after deploys.

### 4. Verifying and Guarding

| Guardrail | Tool |
|---|---|
| Route rendering mode doesn't regress | CI check on `next build` output / `dynamic = 'error'` |
| JS budget per route | Bundle analysis in CI |
| Lab regressions | Lighthouse CI on key templates |
| Field regressions | RUM dashboards + alerts on p75 LCP/INP, deploy markers |
| Server latency/cost | p95 per route, DB query metrics, cache hit ratio alerts |

### 5. Example Outcome (realistic numbers)

| Metric | Before | After |
|---|---|---|
| Product page TTFB p75 | 1.9 s | 120 ms (CDN shell) |
| Product page LCP p75 | 4.8 s | 1.7 s |
| Dashboard INP p75 | 480 ms | 140 ms |
| Server compute cost | 3× baseline | ~0.8× baseline |

### 6. Common Mistakes During Investigation

- Profiling in `next dev` (on-demand compilation, no caching, no prefetching).
- Optimizing the wrong metric (bundle size when TTFB is the problem).
- Adding caches without understanding invalidation, which trades slowness for stale data.
- Fixing symptoms with `force-dynamic` or `no-store` everywhere.
- No baseline measurements, so the improvement can't be proven.

### 7. Interview Tip

Show a **methodical process** with real Next.js-specific culprits: accidental dynamic rendering via layouts, waterfalls, self-API calls, payload bloat, client-boundary placement, and caching after version upgrades. Finish with guardrails. That's how senior engineers prevent regressions.

## Key Takeaways

- Use RUM to classify slowness (TTFB vs LCP vs INP), then trace and profile the right layer.
- Common culprits: accidental dynamic routes, waterfalls, DB issues, payload bloat, excessive client JS.
- Fix the largest contributor first and verify with the same metrics.
- Add CI and monitoring guardrails so regressions are caught automatically.

## References

- [Next.js Docs: Production Checklist](https://nextjs.org/docs/app/guides/production-checklist)
- [Next.js Docs: Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
- [Next.js Docs: Package Bundling (analyzing bundles)](https://nextjs.org/docs/app/guides/package-bundling)
- [web.dev: Web Vitals](https://web.dev/articles/vitals)
- [PostgreSQL: pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
