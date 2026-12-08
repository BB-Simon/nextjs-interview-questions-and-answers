# Question 11: How Does Streaming with Suspense Work in Next.js?

## Interview Question

What is streaming in Next.js? How do `loading.tsx` and `<Suspense>` enable it, and how do you design good Suspense boundaries?

## Answer

### 1. Short Answer

**Streaming** lets the server send the HTML (and RSC Payload) **in chunks** as each part of the page becomes ready, instead of waiting until all data is fetched. In React, the unit of streaming is a **`<Suspense>` boundary**: everything outside it is sent immediately (the **shell**), and the boundary's **fallback** is shown until its content is ready, at which point the server streams the real content plus a tiny inline script that swaps it into place. `loading.tsx` is a shortcut that wraps an entire route segment's page in a Suspense boundary.

### 2. Detailed Explanation

Without streaming, server rendering is **all-or-nothing**:

1. Fetch **all** data for the page.
2. Render **all** HTML.
3. Send it.
4. Download JS and hydrate **everything**.

Each step blocks on the slowest part. Streaming breaks this into independent units:

- **Faster TTFB and FCP**: The shell (layout, navigation, headings) arrives right away.
- **Progressive content**: Fast sections appear without waiting for slow ones.
- **Selective hydration**: React hydrates each streamed section independently and prioritizes the part the user interacts with.

#### `loading.tsx` vs `<Suspense>`

| | `loading.tsx` | `<Suspense>` |
|---|---|---|
| Scope | Whole page of a route segment | Any part of any component tree |
| Setup | Just add the file | Wrap components manually |
| Prefetching | Included in prefetch for dynamic routes (instant navigation feedback) | No special prefetch behavior |
| Granularity | Coarse | Fine |

Use both: `loading.tsx` for instant navigation feedback, and `<Suspense>` for granular streaming inside the page.

### 3. How Does It Work Internally?

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js Server
    participant Fast as Fast data source
    participant Slow as Slow data source

    B->>S: GET /dashboard
    S->>Fast: Query user
    S->>Slow: Query analytics
    S-->>B: Chunk 1: shell HTML with header, nav, and skeleton fallbacks
    B->>B: Paint shell immediately
    Fast-->>S: User data
    S-->>B: Chunk 2: hidden div with user card HTML + inline script to swap it into place
    B->>B: Replace fallback 1 with user card
    Slow-->>S: Analytics data
    S-->>B: Chunk 3: analytics HTML + swap script + RSC payload rows
    B->>B: Replace fallback 2 with chart
    B->>B: Hydrate sections as their JS and payload arrive
```

**Explanation:** The HTTP response stays open (chunked transfer encoding). The first chunk contains the full layout with fallback placeholders. As each Suspense boundary resolves, React appends its HTML to the stream inside a hidden container along with a small script that moves it into the placeholder's position. The RSC Payload is streamed too, so hydration can proceed section by section.

**HTTP status caveat:** Once streaming starts, the status code (200) and headers have already been sent. That's why `notFound()` or `redirect()` called inside a streamed boundary can't change the status code. Next.js handles them by injecting client-side behavior and a `noindex` meta tag. Put status-relevant checks **before** the first Suspense boundary (or in `proxy.ts`) when the status code matters.

### 4. Practical Example

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { RevenueChart } from './revenue-chart';
import { LatestInvoices } from './latest-invoices';
import { StatCards } from './stat-cards';
import { ChartSkeleton, InvoicesSkeleton, CardsSkeleton } from '@/components/skeletons';

export default function DashboardPage() {
  return (
    <main>
      <h1 className="text-2xl">Dashboard</h1>

      <Suspense fallback={<CardsSkeleton />}>
        <StatCards />
      </Suspense>

      <div className="mt-6 grid gap-6 md:grid-cols-8">
        <Suspense fallback={<ChartSkeleton />}>
          <RevenueChart />
        </Suspense>
        <Suspense fallback={<InvoicesSkeleton />}>
          <LatestInvoices />
        </Suspense>
      </div>
    </main>
  );
}
```

```tsx
// app/dashboard/revenue-chart.tsx — async Server Component
import { getMonthlyRevenue } from '@/lib/dal/analytics';
import { BarChart } from '@/components/charts/bar-chart'; // Client Component

export async function RevenueChart() {
  const data = await getMonthlyRevenue(); // slow aggregation query
  return (
    <section className="md:col-span-4" aria-labelledby="revenue-title">
      <h2 id="revenue-title">Revenue</h2>
      <BarChart data={data.map((d) => ({ label: d.month, value: d.totalCents / 100 }))} />
    </section>
  );
}
```

```tsx
// app/dashboard/loading.tsx — shown instantly during navigation to /dashboard
import { CardsSkeleton } from '@/components/skeletons';
export default function Loading() {
  return <CardsSkeleton />;
}
```

**Resetting a boundary when params change:**

```tsx
<Suspense key={`${query}-${page}`} fallback={<TableSkeleton />}>
  <InvoicesTable query={query} page={page} />
</Suspense>
```

### 5. Code Explanation

- **Page component is not `async`**: It renders immediately. Each child fetches its own data, so the shell (`<h1>`, grid) is in the first chunk.
- **Three boundaries**: Stat cards, chart, and invoices stream independently in whatever order their data resolves.
- **`RevenueChart`**: An async Server Component that does the slow query and passes **small, serializable** chart data to a Client Component chart library.
- **Skeletons**: Match the final layout's dimensions to avoid layout shift (CLS).
- **`key` on Suspense**: Changing the key makes React treat it as a new boundary, so the fallback shows again when the search query changes. Without it, React (inside a transition) keeps showing the old content while the new content loads.

### 6. Designing Good Suspense Boundaries

- **Group by data dependency and visual unit**: one boundary per card or section that loads together.
- **Avoid "popcorn UI"**: Too many tiny boundaries popping in at different times feels chaotic. Group related content.
- **Keep the critical content outside boundaries** (or fast), so LCP isn't a skeleton.
- **Put boundaries close to the slow component**, not at the top of the page.
- **Pair with error boundaries** so a failing section doesn't break the page.

> **Cache Components note (Next.js 16, `cacheComponents: true`):** Suspense boundaries also define the line between the **static shell** (prerendered at build time) and **dynamic content** (streamed per request). This is Partial Prerendering. Accessing uncached data outside a Suspense boundary produces a build error that tells you to add a boundary or cache the data.

### 7. Best Practices

- Add `loading.tsx` to dynamic routes for instant navigation feedback.
- Use granular `<Suspense>` for independently slow sections.
- Fetch data in the component that needs it, inside the boundary.
- Make fallbacks accessible (`role="status"`, `aria-busy`, screen-reader text).

### 8. Common Mistakes

- Awaiting all data at the top of the page, which defeats streaming even with Suspense lower down.
- Wrapping the whole page in one boundary.
- Fallbacks with different sizes from the content, which causes layout shift.
- Expecting `notFound()` inside a streamed section to return a 404 status.
- Platforms or proxies that buffer responses (some reverse proxies, compression middleware) silently disabling streaming. Check proxy buffering (for example `X-Accel-Buffering: no` for Nginx).

### 9. Interview Tip

Explain streaming as **"sending the shell first and filling Suspense holes as data resolves,"** mention **selective hydration**, and point out the **status code caveat**. This shows you understand both the UX and HTTP sides.

## Key Takeaways

- Streaming sends HTML and RSC Payload chunks progressively; Suspense boundaries are the units.
- `loading.tsx` wraps a page in Suspense and improves navigation feedback.
- Design boundaries around independent, visually coherent sections.
- Status codes can't change after streaming starts.

## References

- [Next.js Docs: Streaming](https://nextjs.org/docs/app/getting-started/fetching-data#streaming)
- [Next.js Docs: loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [React: Suspense](https://react.dev/reference/react/Suspense)
- [React: renderToReadableStream](https://react.dev/reference/react-dom/server/renderToReadableStream)
