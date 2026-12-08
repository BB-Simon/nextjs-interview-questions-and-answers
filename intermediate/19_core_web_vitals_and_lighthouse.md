# Question 19: What Are Core Web Vitals, and How Do You Improve Them in a Next.js App?

## Interview Question

What are Core Web Vitals (LCP, CLS, INP)? How do you measure them in Next.js, and what are concrete techniques to improve each one? How does Lighthouse relate to them?

## Answer

### 1. Short Answer

**Core Web Vitals** are Google's user-centric performance metrics, measured on real users (field data) at the **75th percentile**:

| Metric | Measures | Good | Poor |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | Loading: when the main content appears | ≤ 2.5 s | > 4.0 s |
| **CLS** (Cumulative Layout Shift) | Visual stability: unexpected layout movement | ≤ 0.1 | > 0.25 |
| **INP** (Interaction to Next Paint) | Responsiveness: delay from interaction to visual update | ≤ 200 ms | > 500 ms |

(INP replaced FID as a Core Web Vital in March 2024.) Supporting metrics include **TTFB** and **FCP**.

**Lighthouse** is a **lab** tool: it simulates a device and network to give a reproducible score and diagnostics. It can't measure real INP, because it uses Total Blocking Time (TBT) as a proxy. **Field data** (Chrome UX Report, RUM) is what Google uses for ranking signals.

### 2. Detailed Explanation and Next.js Techniques

#### LCP — make the main content appear fast

LCP = TTFB + resource load delay + resource load time + render delay.

| Problem | Next.js fix |
|---|---|
| Slow TTFB | Static rendering/ISR, caching, CDN, streaming, avoid waterfalls, region close to the DB |
| LCP image discovered late | `next/image` with `preload` (Next.js 16) / `priority` (≤15) |
| Huge images | `next/image` with correct `sizes`, AVIF/WebP |
| Render blocked by JS | Server Components, less client JS, no client-side fetching for hero content |
| Web font delays text | `next/font` (self-hosted, preloaded, `swap`) |
| Content behind a Suspense fallback | Keep LCP content in the static shell, not in a slow boundary |

#### CLS — keep the layout stable

| Problem | Fix |
|---|---|
| Images without dimensions | `next/image` requires width/height or `fill` in a sized container |
| Font swap shifts text | `next/font` fallback metric adjustments |
| Skeletons with wrong size | Match fallback dimensions to the final content |
| Ads, embeds, banners injected late | Reserve space with `min-height` / `aspect-ratio` |
| Cookie banners pushing content | Use overlays (fixed position) |

#### INP — respond quickly to interactions

| Problem | Fix |
|---|---|
| Long tasks during hydration | Less client JS (Server Components), lazy loading, fewer providers |
| Expensive re-renders | `useTransition`/`useDeferredValue`, memoization (or the React Compiler), virtualization for long lists |
| Heavy event handlers | Yield to the main thread (`await scheduler.yield()` where supported), web workers |
| Third-party scripts hogging the main thread | `next/script` with `lazyOnload`/`worker`, remove unnecessary tags |

### 3. Measuring in Next.js

```tsx
// app/_components/web-vitals.tsx
'use client';

import { useReportWebVitals } from 'next/web-vitals';

export function WebVitals() {
  useReportWebVitals((metric) => {
    // metric: { name: 'LCP' | 'CLS' | 'INP' | 'FCP' | 'TTFB', value, rating, id, navigationType }
    const body = JSON.stringify({
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      id: metric.id,
      page: window.location.pathname,
    });
    // sendBeacon survives page unload
    if (!navigator.sendBeacon?.('/api/vitals', body)) {
      fetch('/api/vitals', { method: 'POST', body, keepalive: true });
    }
  });
  return null;
}
```

```tsx
// app/layout.tsx
import { WebVitals } from './_components/web-vitals';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <WebVitals />
        {children}
      </body>
    </html>
  );
}
```

### 4. Code Explanation

- **`useReportWebVitals`**: A Next.js hook (built on the `web-vitals` library) that reports metrics for real users. It's a Client Component, but it renders `null` and is tiny.
- **`metric.rating`**: `'good' | 'needs-improvement' | 'poor'`, based on the official thresholds.
- **`navigator.sendBeacon`**: Reliable delivery even when the user leaves the page (CLS and INP are often finalized on page hide).
- **Separate component**: Keeps the root layout a Server Component.
- You can also use **Vercel Speed Insights**, Sentry, Datadog RUM, or Google Analytics for the same purpose.

### 5. Practical Example — Optimizing an E-commerce Product Page

```tsx
// app/products/[slug]/page.tsx
import Image from 'next/image';
import { Suspense } from 'react';
import { getProduct } from '@/lib/dal/products';
import { AddToCart } from './add-to-cart';
import { Reviews, ReviewsSkeleton } from './reviews';

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const product = await getProduct(slug); // cached ('use cache' or fetch revalidate)

  return (
    <main className="grid gap-8 md:grid-cols-2">
      <Image
        src={product.imageUrl}
        alt={product.name}
        width={800}
        height={800}
        sizes="(max-width: 768px) 100vw, 50vw"
        preload                                    // LCP element
      />
      <section>
        <h1>{product.name}</h1>
        <p>{product.priceFormatted}</p>
        <AddToCart productId={product.id} />       {/* small client island */}
      </section>
      <Suspense fallback={<ReviewsSkeleton />}>   {/* below the fold, streamed */}
        <Reviews productId={product.id} />
      </Suspense>
    </main>
  );
}
```

- **LCP**: Cached data (fast TTFB), the preloaded image with correct `sizes`, and server-rendered text.
- **CLS**: Explicit image dimensions and a reviews skeleton matching the final height.
- **INP**: Only `AddToCart` hydrates. Reviews are server-rendered with no client JS.

### 6. Lab vs Field

```mermaid
flowchart LR
    subgraph Lab["Lab data"]
        LH["Lighthouse / PageSpeed lab section"]
        DT["Chrome DevTools Performance panel"]
    end
    subgraph Field["Field data"]
        CrUX["Chrome UX Report: 28-day p75"]
        RUM["Your RUM: useReportWebVitals, Speed Insights"]
    end
    Lab -->|"debug and reproduce"| Fix["Optimize"]
    Field -->|"prioritize real user problems"| Fix
    Fix --> Deploy["Deploy"] --> Field
```

**Explanation:** Use field data to find which pages and metrics actually hurt users, use lab tools to reproduce and diagnose, then deploy fixes and confirm the improvement in field data.

### 7. Best Practices

- Optimize based on **field data**, prioritizing high-traffic templates.
- Treat the LCP element explicitly: know what it is for each template.
- Set **performance budgets** (JS KB per route, LCP targets) in CI with Lighthouse CI.
- Test on **mid-range mobile devices** and throttled networks.
- Audit third-party scripts regularly. They are often the biggest INP problem.

### 8. Common Mistakes

- Chasing a 100 Lighthouse score while field INP is poor.
- Running Lighthouse against `next dev`.
- Preloading many images (competition for bandwidth delays the real LCP image).
- Putting the hero content inside a slow Suspense boundary.
- Ignoring CLS from late-loading consent banners and ads.

### 9. Interview Tip

Give the **three metrics with thresholds**, then map each to **specific Next.js features** (image/font/streaming for LCP; dimensions/font fallbacks for CLS; Server Components/lazy loading/transitions for INP). Mention the **lab vs field** distinction.

## Key Takeaways

- LCP ≤ 2.5 s, CLS ≤ 0.1, INP ≤ 200 ms at the 75th percentile of real users.
- Next.js features map directly to each metric: images, fonts, Server Components, streaming.
- Measure real users with `useReportWebVitals`; use Lighthouse for diagnosis.
- Third-party scripts and excessive client JS are the most common INP problems.

## References

- [web.dev: Web Vitals](https://web.dev/articles/vitals)
- [Next.js Docs: useReportWebVitals](https://nextjs.org/docs/app/api-reference/functions/use-report-web-vitals)
- [web.dev: Optimize INP](https://web.dev/articles/optimize-inp)
- [Chrome Developers: Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)
