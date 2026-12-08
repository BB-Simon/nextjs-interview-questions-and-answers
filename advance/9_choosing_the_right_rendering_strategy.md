# Question 9: How Do You Choose the Right Rendering Strategy? Server Components vs SSR, and Hybrid Rendering

## Interview Question

Senior engineers are expected to choose rendering strategies per page and per component. How do you decide between static rendering, ISR, dynamic rendering, streaming, partial prerendering, and client-side rendering? Also clarify the difference between Server Components and SSR, and between hydration and the RSC Payload.

## Answer

### 1. Short Answer

Choose by answering four questions **for each piece of UI**, not each page:

1. **Does it depend on the request** (user, cookies, headers, query)? If not, it can be static or cached.
2. **How fresh must it be?** Never changes → static. Changes on a schedule or event → ISR / `cacheLife` + tags. Must be exact per request → dynamic.
3. **How slow is it?** Slow, non-critical parts → stream behind Suspense.
4. **Does it need browser interactivity or browser APIs?** → Client Component (SSR'd unless it can't be). Live/interactive data → client fetching (TanStack Query).

Modern pages are **hybrid**: static or cached shell + streamed dynamic sections + small client islands (with Cache Components this is formalized as Partial Prerendering).

**Server Components vs SSR:** *Server Components* define **where a component's code runs** (server only, never shipped). *SSR* defines **when/how HTML is produced** (on the server, per request or at build). Server Components can run at build time (static) or request time (dynamic). Client Components also get SSR'd. They are orthogonal.

**Hydration vs RSC Payload:** Hydration attaches React to existing HTML for **Client Components** on first load. The RSC Payload is the **serialized tree** (Server Component output + client references) used on first load and for every navigation/refresh, where no hydration happens.

### 2. Decision Matrix

| Content characteristics | Strategy | Next.js mechanism |
|---|---|---|
| Same for everyone, rarely changes (marketing, docs) | **Static** | Default prerender, `dynamic = 'error'` guard |
| Same for everyone, changes periodically (blog, catalog) | **ISR / cached** | `revalidate`, `cacheLife`, tags + webhooks |
| Per-user or per-request (dashboard, cart, account) | **Dynamic** | Dynamic APIs, uncached data |
| Mostly static, small personalized parts (product page with "your price") | **Partial Prerendering** | Cache Components: `'use cache'` shell + Suspense holes |
| Slow third-party data (recommendations) | **Streaming** | Suspense boundaries |
| Interactive widgets (filters, editors) | **Client Component** (SSR'd) | `'use client'` |
| Browser-only (maps, canvas, geolocation) | **CSR** | `next/dynamic` with `ssr: false` |
| Live data (stock ticks, notifications) | **Client fetching / realtime** | TanStack Query polling, SSE, WebSockets |
| Search results (SEO + query-dependent) | **Dynamic + cache data by query** | `searchParams` + cached data functions |

### 3. Visual Explanation — Decision Flow

```mermaid
flowchart TD
    Q0["UI section"] --> Q1{"Needs browser APIs or rich interactivity?"}
    Q1 -->|"yes"| CC["Client Component, SSR unless browser-only"]
    Q1 -->|"no"| Q2{"Depends on request data: user, cookies, query?"}
    Q2 -->|"no"| Q3{"Changes after deploy?"}
    Q3 -->|"no"| Static["Static prerender"]
    Q3 -->|"yes"| ISR["Cached with cacheLife or revalidate + tags"]
    Q2 -->|"yes"| Q4{"Slow or non-critical?"}
    Q4 -->|"yes"| Stream["Dynamic inside Suspense, streamed"]
    Q4 -->|"no"| Dyn["Dynamic, keep near the top only if fast"]
    CC --> Q5{"Data changes while user watches?"}
    Q5 -->|"yes"| Live["TanStack Query or SSE or WebSocket"]
    Q5 -->|"no"| Props["Props from Server Component"]
```

**Explanation:** Start from the needs of the UI section, not the page. Interactivity decides server vs client components. Request dependence and freshness decide static vs cached vs dynamic. Latency and criticality decide whether to stream behind Suspense.

### 4. Server Components vs SSR — Clarified

```mermaid
flowchart LR
    subgraph Axis1["Where code runs"]
        SCx["Server Component: server only"]
        CCx["Client Component: server SSR + browser"]
    end
    subgraph Axis2["When HTML is produced"]
        Build["Build time: static"]
        Req["Request time: dynamic SSR"]
        Browser["Browser only: CSR"]
    end
    SCx --> Build
    SCx --> Req
    CCx --> Build
    CCx --> Req
    CCx --> Browser
```

**Explanation:** The two concepts are independent axes. A Server Component on a static page runs at **build time**. The same component on a dynamic page runs **per request**. A Client Component can be prerendered at build time, SSR'd per request, or rendered only in the browser (`ssr: false`).

### 5. Practical Example — A Hybrid E-commerce Category Page

```tsx
// app/c/[category]/page.tsx (Cache Components enabled)
import { Suspense } from 'react';
import { cacheLife, cacheTag } from 'next/cache';
import { getCategory, getProductsPage } from '@/lib/dal/catalog';
import { getPersonalizedBanner } from '@/lib/dal/personalization';
import { Filters } from './filters';              // Client Component (interactive)
import { ProductGrid } from './product-grid';     // Server Component
import { RecentlyViewed } from './recently-viewed'; // Client Component (localStorage)

async function CategoryHeader({ slug }: { slug: string }) {
  'use cache';
  cacheLife('days');
  cacheTag(`category:${slug}`);
  const category = await getCategory(slug);
  return <h1>{category.title}</h1>;              // static shell
}

async function Results({ slug, searchParams }: { slug: string; searchParams: Promise<Record<string, string>> }) {
  const sp = await searchParams;                 // request-time → dynamic hole
  const page = await getProductsPage(slug, sp);  // DAL caches by (slug, filters) internally
  return <ProductGrid products={page.items} />;
}

async function PersonalBanner() {
  const banner = await getPersonalizedBanner(); // reads session cookie
  return banner ? <aside>{banner.text}</aside> : null;
}

export default async function CategoryPage({
  params,
  searchParams,
}: {
  params: Promise<{ category: string }>;
  searchParams: Promise<Record<string, string>>;
}) {
  const { category } = await params;
  return (
    <>
      <CategoryHeader slug={category} />
      <Suspense fallback={null}><PersonalBanner /></Suspense>
      <Filters />
      <Suspense key={category} fallback={<GridSkeleton />}>
        <Results slug={category} searchParams={searchParams} />
      </Suspense>
      <RecentlyViewed />
    </>
  );
}

function GridSkeleton() {
  return <div className="grid h-[800px] grid-cols-4 gap-4" aria-busy="true" />;
}
```

### 6. Code Explanation

- **`CategoryHeader`**: Cached for days and tagged; part of the **static shell** served instantly.
- **`PersonalBanner`**: Reads cookies, so it's a dynamic hole. `fallback={null}` avoids an empty placeholder for an optional element.
- **`Filters`**: A Client Component that updates `searchParams` via the router; it is SSR'd for immediate display.
- **`Results`**: Depends on `searchParams`, so it's streamed. The DAL can still cache common filter combinations.
- **`RecentlyViewed`**: Reads `localStorage`, so it renders on the client (after mount) to avoid hydration mismatches.
- Result: **TTFB of a static page**, SEO-complete headings, personalized and query-dependent content streamed, and minimal client JS.

### 7. Trade-offs to Discuss

- **Static/ISR**: Cheapest and fastest, but staleness and build-time cost for huge param sets.
- **Dynamic**: Always fresh, but server cost scales with traffic and TTFB depends on data latency.
- **Streaming**: Great UX, but status codes are fixed after the shell and requires infrastructure that doesn't buffer.
- **PPR**: Best of both, but requires Cache Components discipline (explicit caching, Suspense placement).
- **CSR**: Flexible and offloads the server, but slower first paint, weaker SEO, and more JS.

### 8. Common Mistakes

- Choosing one strategy per app ("we're an SSR app").
- Making a page dynamic because of one personalized widget (use Suspense holes or PPR).
- Client-rendering SEO-critical content.
- Confusing Server Components with SSR in design discussions.

### 9. Interview Tip

Show **component-level thinking** and use a concrete page to demonstrate hybrid rendering. Precisely separating **RSC (where code runs)** from **SSR (when HTML is generated)** is a strong senior-level signal.

## Key Takeaways

- Choose rendering per UI section based on request dependence, freshness, latency, and interactivity.
- Modern pages are hybrid: static/cached shell, streamed dynamic parts, small client islands.
- Server Components and SSR are orthogonal concepts.
- Hydration is for Client Components on first load; the RSC Payload drives the tree on load and navigation.

## References

- [Next.js Docs: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js Docs: Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Next.js Docs: Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
- [React: Server Components](https://react.dev/reference/rsc/server-components)
