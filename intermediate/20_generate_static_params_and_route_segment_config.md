# Question 20: How Do `generateStaticParams`, Dynamic APIs, and Route Segment Config Control Rendering?

## Interview Question

How do you control whether a route is rendered statically or dynamically in the App Router? Explain `generateStaticParams`, `dynamicParams`, the `dynamic` and `revalidate` segment options, Dynamic APIs like `cookies()` and `connection()`, and how this changes with Cache Components in Next.js 16.

## Answer

### 1. Short Answer

Next.js decides **at build time** whether each route can be **prerendered** (static) or must render **per request** (dynamic):

- **`generateStaticParams`** lists the dynamic-segment values to prerender at build time (it replaces `getStaticPaths`).
- **`dynamicParams`** (default `true`) controls what happens for params **not** returned: render on demand and cache (`true`), or return 404 (`false`).
- **Dynamic APIs** (`cookies()`, `headers()`, `draftMode()`, `connection()`, `searchParams`, uncached data) opt a route into dynamic rendering because their values only exist at request time.
- **Route Segment Config** exports (`dynamic`, `revalidate`, `fetchCache`, `runtime`, `preferredRegion`, `maxDuration`) override behavior per layout/page/route.

With **Cache Components** (`cacheComponents: true`, Next.js 16), the model shifts from per-route to **per-component**: `'use cache'` marks static/cacheable parts, `<Suspense>` marks dynamic parts, and `dynamic`/`revalidate`/`fetchCache` segment options are no longer used.

### 2. Detailed Explanation

#### Route Segment Config options (classic model)

| Option | Values | Effect |
|---|---|---|
| `dynamic` | `'auto'` (default), `'force-dynamic'`, `'error'`, `'force-static'` | Force or forbid dynamic rendering |
| `revalidate` | `false`, `0`, number (seconds) | Default revalidation time for the segment |
| `dynamicParams` | `true` (default), `false` | Allow/deny params not in `generateStaticParams` |
| `fetchCache` | `'auto'`, `'force-cache'`, `'force-no-store'`, … | Override default `fetch` caching (rarely needed) |
| `runtime` | `'nodejs'` (default), `'edge'` | Execution runtime |
| `preferredRegion` | `'auto'`, region IDs | Deployment region hint (platform-specific) |
| `maxDuration` | number (seconds) | Max execution time (platform-specific) |

- `'force-dynamic'`: Always render per request (like `getServerSideProps`).
- `'force-static'`: Prerender; Dynamic APIs return empty values.
- `'error'`: Prerender, and **fail the build** if a Dynamic API is used. This is a useful guard for pages that must stay static.

#### Dynamic APIs

```ts
import { cookies, headers, draftMode } from 'next/headers';
import { connection } from 'next/server';

await cookies();     // request cookies
await headers();     // request headers
await draftMode();   // CMS preview mode
await connection();  // "wait for a real request" without reading anything (e.g. before Math.random/Date)
```

All are **async** since Next.js 15.

#### `generateStaticParams` behavior

- Runs at build time, before the matching layouts/pages.
- `fetch` calls in it are memoized across `generateStaticParams`, layouts, and pages during the build.
- Return an **empty array** to prerender nothing at build time but still cache pages as they're first requested (ISR-on-demand). Exporting it at all (even empty) marks the route as statically generatable.
- Nested dynamic segments: parent params are passed to the child's `generateStaticParams`.

### 3. How Does Next.js Decide?

```mermaid
flowchart TD
    Start["next build analyzes route"] --> CC{"cacheComponents enabled?"}
    CC -->|"no, classic model"| Cfg{"dynamic = force-dynamic?"}
    Cfg -->|"yes"| Dyn["Dynamic route, rendered per request"]
    Cfg -->|"no"| API{"Uses Dynamic API or uncached data during render?"}
    API -->|"yes"| Dyn
    API -->|"no"| Static["Static route, prerendered, Full Route Cache, ISR if revalidate set"]
    CC -->|"yes, Cache Components"| Shell["Prerender static shell: everything outside Suspense must be static or use cache"]
    Shell --> Holes["Suspense boundaries with request data become streamed dynamic holes"]
    Holes --> PPR["Partial Prerender: static shell + dynamic streaming"]
```

**Explanation:** In the classic model, a single dynamic signal anywhere in the route makes the **whole route** dynamic. With Cache Components, Next.js prerenders as much as possible into a static shell and streams only the parts wrapped in Suspense that need request-time data. That is Partial Prerendering.

### 4. Practical Example — Classic Model

```tsx
// app/docs/[...slug]/page.tsx
import { notFound } from 'next/navigation';
import { getAllDocSlugs, getDoc } from '@/lib/docs';

export const dynamicParams = false; // unknown slugs → 404
export const revalidate = 86400;    // regenerate daily

export async function generateStaticParams() {
  const slugs = await getAllDocSlugs(); // e.g. [['getting-started'], ['api', 'auth']]
  return slugs.map((slug) => ({ slug }));
}

export default async function DocPage({ params }: { params: Promise<{ slug: string[] }> }) {
  const { slug } = await params;
  const doc = await getDoc(slug.join('/'));
  if (!doc) notFound();
  return <article dangerouslySetInnerHTML={{ __html: doc.html }} />; // trusted, build-generated HTML
}
```

```tsx
// app/marketing/page.tsx — guard against accidental dynamic usage
export const dynamic = 'error';

export default function MarketingPage() {
  return <h1>Fast, static, guaranteed.</h1>;
}
```

### 5. Practical Example — Cache Components (Next.js 16)

```ts
// next.config.ts
import type { NextConfig } from 'next';
const nextConfig: NextConfig = { cacheComponents: true };
export default nextConfig;
```

```tsx
// app/products/[id]/page.tsx
import { Suspense } from 'react';
import { cookies } from 'next/headers';
import { cacheLife, cacheTag } from 'next/cache';
import { db } from '@/lib/db';

async function ProductInfo({ id }: { id: string }) {
  'use cache';
  cacheLife('hours');
  cacheTag(`product:${id}`);
  const product = await db.product.findUnique({ where: { id } });
  return <h1>{product?.name}</h1>; // part of the static shell
}

async function PersonalizedPrice({ id }: { id: string }) {
  const currency = (await cookies()).get('currency')?.value ?? 'USD'; // request-time data
  const price = await db.price.findFirst({ where: { productId: id, currency } });
  return <p>{price?.amount} {currency}</p>;
}

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  return (
    <>
      <ProductInfo id={id} />
      <Suspense fallback={<p>Loading price…</p>}>
        <PersonalizedPrice id={id} />
      </Suspense>
    </>
  );
}

export async function generateStaticParams() {
  return [{ id: 'best-seller-1' }, { id: 'best-seller-2' }];
}
```

### 6. Code Explanation

- **Classic docs page**: `generateStaticParams` returns catch-all arrays. `dynamicParams = false` makes unknown docs 404 without rendering. `revalidate` enables daily ISR.
- **`dynamic = 'error'`**: The build fails if someone later adds `cookies()` to the marketing page, which protects performance.
- **Cache Components page**:
  - `ProductInfo` uses `'use cache'`, so its output is cached and included in the **prerendered static shell**.
  - `PersonalizedPrice` reads cookies, so it is **dynamic** and must be inside `<Suspense>`. Next.js streams it per request. If it weren't wrapped, the build would error with guidance.
  - The page is built as a static shell (fast from CDN) plus a streamed dynamic hole. That is **Partial Prerendering** (◐ in the build output).

### 7. Best Practices

- Prefer static; push request-time data into small Suspense-wrapped components.
- Use `dynamic = 'error'` on pages that must stay static (marketing, docs).
- Prerender high-traffic params; let the long tail render on demand.
- Avoid `force-dynamic` as a blanket fix for caching confusion. Understand which API made the route dynamic.
- In Next.js 16, evaluate migrating to Cache Components for granular control.

### 8. Common Mistakes

- Reading `cookies()` in a root layout, which makes every route dynamic in the classic model.
- Returning params with non-string values from `generateStaticParams`.
- Expecting `dynamicParams = false` to work without exporting `generateStaticParams`.
- Using `export const revalidate`/`dynamic` with `cacheComponents: true`. These options aren't compatible; use `cacheLife` and Suspense instead.
- Calling `Math.random()` or `new Date()` in a static component and being surprised it's frozen at build time. Use `connection()` first, or move it to a dynamic or client component.

### 9. Interview Tip

Explain both mental models: **classic per-route (static unless a dynamic signal appears)** and **Cache Components per-component (static shell + Suspense holes)**. Knowing that `dynamic`/`revalidate` segment config is replaced under Cache Components shows current, version-accurate knowledge.

## Key Takeaways

- `generateStaticParams` prerenders known params; `dynamicParams` controls unknown ones.
- Dynamic APIs (`cookies`, `headers`, `searchParams`, `connection`) make rendering request-time.
- Route Segment Config tunes behavior per segment in the classic model.
- Cache Components (Next.js 16) move the decision to the component level: `'use cache'` vs `<Suspense>`.

## References

- [Next.js Docs: generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params)
- [Next.js Docs: Route Segment Config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)
- [Next.js Docs: Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Next.js Docs: connection](https://nextjs.org/docs/app/api-reference/functions/connection)
