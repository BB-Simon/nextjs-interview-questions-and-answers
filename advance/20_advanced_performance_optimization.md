# Question 20: Advanced Performance Optimization — Core Web Vitals, React Rendering, Bundles, and Image Delivery at Scale

## Interview Question

As a senior engineer responsible for performance of a large Next.js application, how do you systematically optimize LCP, CLS, and INP? Cover React rendering optimization (including the React Compiler), bundle analysis, tree shaking, code splitting, third-party scripts, and image delivery architecture.

## Answer

### 1. Short Answer

Treat performance as a **system with budgets and feedback loops**:

1. **Measure** with field data (RUM via `useReportWebVitals`/CrUX) segmented by route template, device, and country. Diagnose with lab tools (Lighthouse, DevTools Performance, bundle analyzer).
2. **LCP**: Fast TTFB (static/PPR shells, caching, CDN, compute near data), early discovery of the LCP resource (`preload`, no client-side fetching), optimized images (AVIF/WebP, right `sizes`), and no render-blocking JS.
3. **CLS**: Reserved space for images, ads, embeds, and Suspense fallbacks; `next/font` metric overrides; no late-injected banners.
4. **INP**: **Less JavaScript** (Server Components, small client islands), less hydration work, transitions for expensive updates, memoization (**React Compiler**), virtualization, yielding long tasks, and disciplined third-party scripts.
5. **Bundles**: Analyze per route, remove or replace heavy dependencies, rely on ESM tree shaking, `optimizePackageImports`, dynamic imports for below-the-fold or interaction-only features.
6. **Images**: Use a CDN-backed image pipeline (Next.js optimizer or an image CDN via a custom loader) with long-lived caching, responsive variants, and LCP preloading.
7. **Guardrails**: Performance budgets in CI (Lighthouse CI, bundle size checks), regression alerts on field metrics.

### 2. Detailed Explanation

#### 2.1 LCP breakdown and fixes

```mermaid
flowchart LR
    TTFB["TTFB: server + network"] --> Delay["Resource load delay: discovery"]
    Delay --> Load["Resource load time: bytes"]
    Load --> Render["Element render delay: JS, fonts, hydration"]
```

| Phase | Typical cause | Fix in Next.js |
|---|---|---|
| TTFB | Dynamic render waiting on slow data; far region | Static/PPR shell, `'use cache'`, streaming, region near DB, CDN |
| Load delay | Image discovered late (CSS background, client-rendered) | `next/image` with `preload`; render hero on the server |
| Load time | Oversized images | Correct `sizes`, AVIF, quality 60–75, image CDN |
| Render delay | Fonts, JS blocking, hero inside a client component waiting for hydration | `next/font`, Server Component hero, avoid Suspense around LCP |

#### 2.2 INP: where the main thread goes

- **Hydration cost** proportional to client component tree size.
- **Re-render cascades** from context changes or unstable props.
- **Long event handlers** (sorting 10k rows synchronously).
- **Third-party scripts** (tag managers, chat widgets, A/B tools).

Techniques:

| Technique | Use |
|---|---|
| Server Components | Remove client JS for static UI |
| `useTransition` / `useDeferredValue` | Keep input responsive while heavy UI updates |
| React Compiler (`reactCompiler: true`, stable support in Next.js 16) | Automatic memoization, fewer manual `useMemo`/`memo` |
| Context splitting / selectors (Zustand) | Avoid global re-renders |
| Virtualization | Long lists and tables |
| Web Workers | CPU-heavy work (parsing, filtering) |
| Yielding | `await scheduler.yield()` where available, or chunking with `setTimeout` |
| `next/script` `lazyOnload` / `worker` | Defer third-party work |

#### 2.3 Bundle analysis and tree shaking

- Tree shaking needs **ESM** and **side-effect-free** modules (`"sideEffects": false` in package.json).
- **Barrel files** can defeat tree shaking. `optimizePackageImports` rewrites imports for listed packages.
- Common heavy offenders: moment.js, full lodash, chart libraries, rich text editors, Markdown and syntax highlighters (move to Server Components), and date-time zone data.

### 3. Practical Example — A Systematic Optimization Pass

#### Step 1: Measure by template

```ts
// src/app/api/vitals/route.ts — collect RUM with route templates (low cardinality)
export async function POST(req: Request) {
  const m = (await req.json()) as { name: string; value: number; rating: string; route: string };
  // e.g. send to ClickHouse/BigQuery/Datadog; aggregate p75 per route + device class
  console.log(JSON.stringify({ type: 'web-vital', ...m }));
  return new Response(null, { status: 204 });
}
```

```tsx
// src/app/_components/web-vitals.tsx
'use client';
import { useReportWebVitals } from 'next/web-vitals';
import { usePathname } from 'next/navigation';

// Normalize concrete URLs into templates to keep metric cardinality low
function toTemplate(pathname: string) {
  return pathname
    .replace(/^\/products\/[^/]+/, '/products/[slug]')
    .replace(/\/[0-9a-f-]{36}(?=\/|$)/g, '/[id]'); // UUIDs
}

export function WebVitals() {
  const pathname = usePathname();
  useReportWebVitals((metric) => {
    navigator.sendBeacon(
      '/api/vitals',
      JSON.stringify({ name: metric.name, value: metric.value, rating: metric.rating, route: toTemplate(pathname) }),
    );
  });
  return null;
}
```

#### Step 2: Fix the LCP template (product page)

```tsx
// Before: hero image in a Client Component carousel, data fetched in useEffect
// After: server-rendered first slide, preloaded, carousel hydrates around it
import Image from 'next/image';
import dynamic from 'next/dynamic';

const CarouselControls = dynamic(() => import('./carousel-controls')); // lazy, non-LCP

export async function ProductHero({ images, name }: { images: { url: string; alt: string }[]; name: string }) {
  const [first] = images;
  return (
    <div className="relative aspect-square">
      <Image src={first.url} alt={first.alt || name} fill sizes="(max-width: 768px) 100vw, 50vw" preload quality={70} />
      <CarouselControls images={images.slice(1)} />
    </div>
  );
}
```

#### Step 3: Fix INP on a heavy filter UI

```tsx
'use client';

import { useDeferredValue, useMemo, useState } from 'react';

export function ProductFilter({ products }: { products: { id: string; name: string; tags: string[] }[] }) {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query); // input stays responsive
  const results = useMemo(
    () => products.filter((p) => p.name.toLowerCase().includes(deferredQuery.toLowerCase())),
    [products, deferredQuery],
  ); // with the React Compiler enabled this memoization is automatic
  const isStale = query !== deferredQuery;

  return (
    <>
      <input aria-label="Filter products" value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul style={{ opacity: isStale ? 0.6 : 1 }}>
        {results.slice(0, 200).map((p) => <li key={p.id}>{p.name}</li>)}
      </ul>
    </>
  );
}
```

#### Step 4: Bundle hygiene

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  reactCompiler: true,
  experimental: {
    optimizePackageImports: ['@acme/design-system', '@acme/icons'],
  },
  images: {
    formats: ['image/avif', 'image/webp'],
    qualities: [50, 70, 85],
    deviceSizes: [360, 640, 828, 1080, 1280, 1920],
    minimumCacheTTL: 60 * 60 * 24 * 30, // 30 days (Next.js 16 default is 4 hours)
  },
};
export default nextConfig;
```

#### Step 5: Image delivery at scale (custom loader to an image CDN)

```ts
// src/shared/lib/image-loader.ts
'use client';
import type { ImageLoaderProps } from 'next/image';

export default function cdnLoader({ src, width, quality }: ImageLoaderProps) {
  const params = new URLSearchParams({ w: String(width), q: String(quality ?? 70), auto: 'format' });
  return `https://img.example-cdn.com${src}?${params}`;
}
// next.config.ts: images: { loader: 'custom', loaderFile: './src/shared/lib/image-loader.ts' }
```

### 4. Code Explanation

- **RUM by route template**: Aggregating by template (not full URL) gives actionable p75 numbers per page type.
- **Hero refactor**: The LCP image is server-rendered and preloaded with correct `sizes` and moderate quality. The interactive carousel loads lazily and doesn't block LCP.
- **`useDeferredValue`**: Typing updates `query` immediately, and filtering uses the deferred value at lower priority. That improves INP without debouncing. Rendering is capped at 200 items; use virtualization for larger lists.
- **`reactCompiler: true`**: Next.js 16 has stable support for the React Compiler (opt-in; it requires `babel-plugin-react-compiler` and adds some build time). It auto-memoizes components and hooks.
- **`minimumCacheTTL`**: Next.js 16 lowered the default to 4 hours. Raise it for immutable image URLs to cut optimizer load.
- **Custom loader**: Offloads image processing to a specialized CDN at scale (global edge caching, no CPU load on Next.js servers).

### 5. Image Delivery Architecture

```mermaid
flowchart LR
    Browser["Browser requests srcset width"] --> CDN["Image CDN edge cache"]
    CDN -->|"miss"| Opt["Optimizer: Next.js image endpoint or image service"]
    Opt -->|"fetch original"| Origin[("Object storage: originals")]
    Opt -->|"resize, AVIF/WebP, quality"| CDN
    CDN -->|"cached variant, long TTL"| Browser
    Upload["Upload pipeline"] -->|"validate, strip EXIF, store original"| Origin
```

**Explanation:** Originals live in object storage. The optimizer generates variants on demand per width/quality/format, and the CDN caches them globally with long TTLs. Uploads are normalized up front (validated, metadata stripped). Next.js servers don't spend CPU on image transforms in the hot path when an image CDN is used.

### 6. Budgets and Guardrails

- **Route JS budget** (e.g. ≤ 150 KB gzipped first-load JS for the storefront).
- **Lighthouse CI** on key templates in pull requests (lab regression signal).
- **Field alerts** when p75 LCP/INP regresses beyond thresholds after deploys.
- **Third-party script governance**: Ownership, purpose, loading strategy, and a periodic review.

### 7. Common Mistakes

- Optimizing Lighthouse scores while field INP is poor on low-end Android devices.
- Global context providers causing whole-app re-renders on every keystroke.
- Shipping Markdown, syntax highlighting, or date libraries to the client.
- Preloading many images; lazy-loading the LCP image.
- Ignoring hydration cost of large Client Components in the shell.

### 8. Interview Tip

Present a **methodology** (measure by template → diagnose by metric phase → fix → guard with budgets), then give **one concrete fix per metric**. Mentioning the React Compiler, `useDeferredValue`, and image CDN loaders shows current, practical depth.

## Key Takeaways

- Use field data per route template to prioritize work; lab tools to diagnose.
- LCP: fast shell, early-discovered and optimized hero; CLS: reserved space and font metrics; INP: less JS and cheaper updates.
- Analyze bundles, prefer ESM and server-side heavy dependencies, lazy-load non-critical features.
- Scale images with a CDN-backed pipeline and long cache TTLs.

## References

- [web.dev: Optimize LCP](https://web.dev/articles/optimize-lcp)
- [web.dev: Optimize INP](https://web.dev/articles/optimize-inp)
- [Next.js Docs: reactCompiler](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)
- [Next.js Docs: Image Component (loaders, config)](https://nextjs.org/docs/app/api-reference/components/image)
- [React: useDeferredValue](https://react.dev/reference/react/useDeferredValue)
