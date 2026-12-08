# Question 7: What Are Cache Components, the `'use cache'` Directive, and Partial Prerendering?

## Interview Question

Explain Cache Components in Next.js 16: the `'use cache'` directive, `cacheLife`, `cacheTag`, how cache keys are computed, how it enables Partial Prerendering (PPR), its variants (`'use cache: remote'`, `'use cache: private'`), and how it differs from the previous caching model. What is its version history and status?

## Answer

### 1. Short Answer

**Cache Components** is Next.js 16's opt-in rendering and caching model (`cacheComponents: true` in `next.config`). It makes caching **explicit and granular**:

- **`'use cache'`** marks an async **function, component, or whole file** as cacheable. Its return value (data or rendered RSC output) is cached, with a **cache key derived automatically** from the build ID, the function's identity, and its **serialized arguments and closed-over values**.
- **`cacheLife(profile)`** sets the lifetime (`'seconds' | 'minutes' | 'hours' | 'days' | 'weeks' | 'max'` or custom profiles with `stale`/`revalidate`/`expire`).
- **`cacheTag(...tags)`** labels entries for on-demand invalidation (`revalidateTag`, `updateTag`).
- Anything **not** cached that reads request data must be inside **`<Suspense>`**. Next.js prerenders a **static shell** of everything cached or static, and streams the dynamic holes per request. This is **Partial Prerendering**.

**History:** PPR appeared as an experimental flag in Next.js 14 (`experimental.ppr`). `'use cache'` was introduced experimentally in Next.js 15 behind `dynamicIO`. **Next.js 16** consolidated these into **`cacheComponents`**, stabilized `cacheLife`/`cacheTag` (the `unstable_` prefixes were dropped), and removed the old `experimental.ppr` flag. The Next.js team announced (in the 16.4 release post) that Cache Components will become the **default in Next.js 17**.

### 2. Detailed Explanation

#### 2.1 Why a new model?

The classic model had two problems:

1. **Implicit, route-level decisions**: One `cookies()` call anywhere made the whole route dynamic, and caching depended on scattered `fetch` options and segment configs.
2. **Only `fetch` was cacheable** by default; DB queries needed `unstable_cache` with manual key arrays.

Cache Components flip the default: **everything is dynamic (computed at request time) unless you cache it**, and the build ensures the page has a fast static shell by **forcing you to decide** for each piece of request-time work: cache it, or put it behind Suspense.

#### 2.2 Where `'use cache'` can go

```tsx
// File level: every export is cached
'use cache';

// Component level
async function ProductCard({ id }: { id: string }) {
  'use cache';
  // ...
}

// Function level
async function getCategories() {
  'use cache';
  // ...
}
```

#### 2.3 Cache keys

The key is generated from:

- The **build ID** (a new deployment gets fresh entries).
- A **function ID** (a stable hash of the function's location).
- **Serializable arguments and closures** (props for components).

Non-serializable arguments (for example JSX `children`) are passed through as **references**: the cached component can render `children` without them being part of the key. This allows a cached shell to contain uncached content.

#### 2.4 Restrictions

- Inside `'use cache'` you **cannot** call `cookies()`, `headers()`, or read `searchParams` directly. Read them **outside** and pass the needed values **as arguments**, which then become part of the key.
- Return values must be serializable.

#### 2.5 Variants

| Directive | Storage | Use case | Status |
|---|---|---|---|
| `'use cache'` | Default handler (in-memory LRU on self-host; platform-backed on some hosts) | Shared data/UI | Stable with `cacheComponents` |
| `'use cache: remote'` | Remote/shared handler (e.g. Redis/KV via `cacheHandlers`) | Shared across instances; serverless where memory is short-lived | Check your version's docs |
| `'use cache: private'` | Per-user, browser-scoped; can read cookies | Personalized data you still want cached briefly | **Experimental** |

#### 2.6 `cacheLife` profiles

| Profile | Intent |
|---|---|
| `'seconds'` | Near real-time data |
| `'minutes'` | Frequently updated (feeds, prices) |
| `'hours'` | Several updates per day (inventory, weather) |
| `'days'` | Daily updates (blog content) |
| `'weeks'` | Rarely changes (podcast episodes) |
| `'max'` | Effectively static until invalidated |

Each profile defines **`stale`** (how long clients may use it without checking), **`revalidate`** (when the server refreshes in the background), and **`expire`** (max lifetime before blocking regeneration). Custom profiles go in `next.config` under `cacheLife`.

### 3. Visual Explanation — Partial Prerendering

```mermaid
flowchart TB
    subgraph Build["Build time"]
        Pre["Prerender route"] --> Shell["Static shell: layout, nav, cached product info"]
        Pre --> Holes["Suspense fallbacks recorded for dynamic parts"]
    end

    subgraph Request["Request time"]
        CDN["CDN or server sends static shell instantly"]
        Resume["Server resumes render for dynamic holes only"]
        Stream["Stream cart count, personalized price, recommendations"]
    end

    Shell --> CDN
    Holes --> Resume
    CDN --> Browser["Browser paints shell with fallbacks"]
    Resume --> Stream --> Browser
```

**Explanation:** At build time Next.js renders as much as possible and stops at Suspense boundaries whose content needs request data. At request time the shell is sent immediately (it's static, so it can be served from a CDN), while the server renders only the dynamic holes and streams them into the same response. You get static-site TTFB with dynamic content.

### 4. Practical Example

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  cacheComponents: true,
  cacheLife: {
    catalog: { stale: 300, revalidate: 900, expire: 86_400 }, // custom profile (seconds)
  },
};

export default nextConfig;
```

```tsx
// app/products/[slug]/page.tsx
import { Suspense } from 'react';
import { cookies } from 'next/headers';
import { cacheLife, cacheTag } from 'next/cache';
import { db } from '@/lib/db';
import { AddToCart } from './add-to-cart';

// Cached data function
async function getProduct(slug: string) {
  'use cache';
  cacheLife('catalog');
  cacheTag('products', `product:${slug}`);
  return db.product.findUniqueOrThrow({
    where: { slug },
    select: { id: true, name: true, description: true, basePriceCents: true },
  });
}

// Cached UI component: output becomes part of the static shell
async function ProductDetails({ slug }: { slug: string }) {
  'use cache';
  cacheLife('catalog');
  cacheTag(`product:${slug}`);
  const p = await getProduct(slug);
  return (
    <section>
      <h1>{p.name}</h1>
      <p>{p.description}</p>
    </section>
  );
}

// Dynamic: depends on the user's cookie → must be inside Suspense
async function MemberPrice({ slug }: { slug: string }) {
  const tier = (await cookies()).get('tier')?.value ?? 'standard';
  const p = await getProduct(slug); // cached data reused
  const multiplier = tier === 'gold' ? 0.9 : 1;
  return <p>Your price: ${((p.basePriceCents * multiplier) / 100).toFixed(2)}</p>;
}

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  return (
    <main>
      <ProductDetails slug={slug} />
      <Suspense fallback={<p>Loading your price…</p>}>
        <MemberPrice slug={slug} />
      </Suspense>
      <AddToCart slug={slug} />
    </main>
  );
}

export async function generateStaticParams() {
  const top = await db.product.findMany({ take: 100, orderBy: { sales: 'desc' }, select: { slug: true } });
  return top.map(({ slug }) => ({ slug }));
}
```

```ts
// app/admin/products/actions.ts
'use server';
import { updateTag } from 'next/cache';
import { requirePermission } from '@/lib/auth/dal';
import { db } from '@/lib/db';

export async function renameProduct(slug: string, name: string) {
  await requirePermission('products:write');
  await db.product.update({ where: { slug }, data: { name } });
  updateTag(`product:${slug}`); // immediate expiry: the admin sees the new name right away
}
```

### 5. Code Explanation

- **`cacheComponents: true`**: Enables the model. Route segment options like `dynamic`, `revalidate`, and `fetchCache` no longer apply.
- **Custom `catalog` profile**: Clients may reuse data for 5 minutes, the server revalidates in the background after 15 minutes, and entries hard-expire after a day.
- **`getProduct`**: Cached **data** function; the key includes `slug`. Both the cached component and the dynamic component reuse it.
- **`ProductDetails`**: Cached **component**. Its rendered output is stored and becomes part of the **static shell** for prerendered slugs.
- **`MemberPrice`**: Reads `cookies()`, so it's request-specific. Wrapping it in `<Suspense>` makes it a dynamic hole. Without the boundary, `next build` fails with an "uncached data accessed outside of Suspense" style error.
- **`generateStaticParams`**: Top 100 products get prerendered shells. Others are generated on first request and cached.
- **`updateTag`**: Server Action–only immediate invalidation for read-your-own-writes.

### 6. Classic Model vs Cache Components

| Concern | Classic (Next.js 15 default) | Cache Components (Next.js 16 opt-in) |
|---|---|---|
| Default | Static unless dynamic signals; fetch uncached | Dynamic unless cached; build enforces Suspense for request data |
| Granularity | Route | Function/component |
| Caching non-fetch data | `unstable_cache` | `'use cache'` |
| Time-based | `revalidate` option / segment config | `cacheLife` |
| Tags | `next.tags` on fetch | `cacheTag` |
| Mixed static + dynamic page | Whole route dynamic | Static shell + dynamic holes (PPR) |

### 7. Best Practices

- Cache **at the data function level first**, then cache components that are expensive to render.
- Read request data (cookies, headers) **outside** cached scopes and pass only what's needed as arguments.
- Use **tags consistently** (entity and collection).
- Put Suspense boundaries **close to** dynamic components to maximize the shell.
- When self-hosting multiple instances, configure **`cacheHandlers`** for shared storage.
- Upgrading toward Next.js 17: adopt `cacheComponents` incrementally and fix build errors route by route.

### 8. Common Mistakes

- Calling `cookies()` inside a `'use cache'` function (error).
- Passing large objects as arguments to cached functions. They're serialized into the key, so pass IDs.
- Caching per-user data in the shared `'use cache'`.
- Wrapping the entire page in one Suspense boundary, which leaves an empty shell and loses the benefit.
- Expecting `export const revalidate` to work with `cacheComponents` enabled.

### 9. Interview Tip

Frame Cache Components as **"explicit caching + compiler-enforced static shell."** Explain the key composition (build ID + function ID + args), PPR's shell/hole model, the Next.js 14 → 15 → 16 evolution, and the stated plan to make it the default in Next.js 17.

## Key Takeaways

- `'use cache'` caches functions/components with automatic keys; `cacheLife` and `cacheTag` control lifetime and invalidation.
- Request-time data must be outside cached scopes and inside Suspense.
- Partial Prerendering serves a static shell instantly and streams dynamic holes.
- Cache Components are opt-in in Next.js 16 and announced as the default for Next.js 17.

## References

- [Next.js Docs: Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Next.js Docs: 'use cache'](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- [Next.js Docs: cacheLife](https://nextjs.org/docs/app/api-reference/functions/cacheLife)
- [Next.js Docs: cacheTag](https://nextjs.org/docs/app/api-reference/functions/cacheTag)
- [Next.js 16 release blog](https://nextjs.org/blog/next-16)
