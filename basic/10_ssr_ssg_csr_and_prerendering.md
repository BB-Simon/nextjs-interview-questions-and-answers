# Question 10: What Are SSR, SSG, and CSR? What Is Pre-rendering?

## Interview Question

Explain Server-Side Rendering (SSR), Static Site Generation (SSG), and Client-Side Rendering (CSR). What does "pre-rendering" mean, and how does Next.js decide which strategy a route uses?

## Answer

### 1. Short Answer

- **Pre-rendering** means generating HTML **before it reaches the browser**, on the server, instead of letting JavaScript build the page in the browser. Next.js pre-renders every route by default.
- **SSG (Static Site Generation / static rendering)**: HTML is generated **once at build time** (or in the background during revalidation) and reused for every request, usually served from a CDN.
- **SSR (Server-Side Rendering / dynamic rendering)**: HTML is generated **on the server for each request**, so it can include per-user or real-time data.
- **CSR (Client-Side Rendering)**: The browser receives a minimal shell and JavaScript renders the content and fetches data **in the browser**.

In the App Router you don't pick a strategy with special functions. Next.js decides **per route** based on the APIs and caching you use: routes are static by default and become dynamic when they use request-time data.

### 2. Detailed Explanation

| | SSG / Static | SSR / Dynamic | CSR |
|---|---|---|---|
| When HTML is generated | Build time (plus revalidation) | Every request | In the browser |
| Data freshness | As fresh as last build/revalidation | Always fresh | Fresh, fetched client-side |
| TTFB (time to first byte) | Fastest (CDN) | Slower, depends on data | Fast shell, slow content |
| Personalization | No (same for everyone) | Yes (cookies, headers) | Yes |
| SEO | Excellent | Excellent | Weaker |
| Server cost | Very low | Higher | Low |
| Examples | Marketing pages, docs, blog | Dashboards, search results, cart | Highly interactive widgets, editors, client-only admin tools |

**Terminology across routers:**

| Concept | Pages Router | App Router |
|---|---|---|
| SSG | `getStaticProps` | Default; cached `fetch`, `'use cache'`, `generateStaticParams` |
| SSR | `getServerSideProps` | Using `cookies()`, `headers()`, `searchParams`, uncached `fetch`, `connection()` |
| CSR | `useEffect` + fetch in page | Client Component + `useEffect`/SWR/TanStack Query |
| ISR | `revalidate` in `getStaticProps` | `next: { revalidate }`, `export const revalidate`, `cacheLife` |

#### How the App Router decides (Next.js 15/16 without Cache Components)

A route is **static** unless during rendering it:

- Calls a **Dynamic API**: `cookies()`, `headers()`, `draftMode()`, `connection()`, or reads `searchParams`.
- Uses `fetch` with `cache: 'no-store'`. In Next.js 15+, a `fetch` without options is also not cached, and if the route has no other cached data it is rendered dynamically.
- Exports `export const dynamic = 'force-dynamic'`.

Run `next build` and look at the route table: `○` (Static) and `ƒ` (Dynamic) show the result for each route.

> **Cache Components (Next.js 16, opt-in via `cacheComponents: true`):** Instead of a whole route being static or dynamic, each component can be cached (`'use cache'`) or dynamic (wrapped in `<Suspense>`), producing a static shell with dynamic holes. This model is called **Partial Prerendering**. The Next.js team has said Cache Components will become the default in Next.js 17. See the advanced section for details.

### 3. Why Do These Strategies Exist?

They trade off **speed, freshness, personalization, and cost**:

- If content is the same for everyone and changes rarely, generating it once is cheapest and fastest (SSG).
- If content depends on who is asking or must be up to the second, render per request (SSR).
- If content only matters after user interaction, or must be computed with browser-only APIs, render on the client (CSR).

Real applications mix all three, often on the same page.

### 4. How Does It Work? — Flow Diagrams

#### SSG flow

```mermaid
sequenceDiagram
    participant Dev as next build
    participant CDN as CDN or Static Storage
    participant B as Browser

    Dev->>Dev: Render route, fetch data once
    Dev->>CDN: Upload HTML + RSC Payload + assets
    B->>CDN: GET /about
    CDN-->>B: Cached HTML, very fast
    B->>B: Hydrate Client Components only
```

**Explanation:** All data work happens at build time. Every visitor gets the same prebuilt file from a CDN edge close to them.

#### SSR flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js Server
    participant DB as Database

    B->>S: GET /dashboard with session cookie
    S->>S: Read cookies, match route
    S->>DB: Query user-specific data
    DB-->>S: Rows
    S->>S: Render Server Components to HTML + RSC Payload
    S-->>B: Stream HTML
    B->>B: Hydrate Client Components
```

**Explanation:** The server does the work on every request, so the output can be personalized. Streaming lets the browser start painting before all data has arrived.

#### CSR flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js Server
    participant API as API

    B->>S: GET /editor
    S-->>B: HTML shell with loading placeholder + JS
    B->>B: Download and run JS
    B->>API: fetch data from the browser
    API-->>B: JSON
    B->>B: React renders content
```

**Explanation:** The first HTML contains only a placeholder. Content appears after JavaScript runs and the browser fetches data, so there are two network round trips before meaningful content.

### 5. Practical Example — One Page per Strategy

```tsx
// 1) STATIC (SSG): app/about/page.tsx
export default function AboutPage() {
  return <h1>About Acme</h1>; // no dynamic APIs → prerendered at build time
}
```

```tsx
// 2) DYNAMIC (SSR): app/dashboard/page.tsx
import { cookies } from 'next/headers';

export default async function DashboardPage() {
  const cookieStore = await cookies();           // Dynamic API → per-request rendering
  const theme = cookieStore.get('theme')?.value ?? 'light';
  const res = await fetch('https://api.example.com/stats', { cache: 'no-store' });
  const stats: { visits: number } = await res.json();
  return <h1 data-theme={theme}>Visits today: {stats.visits}</h1>;
}
```

```tsx
// 3) CSR inside a pre-rendered page: app/weather/live-weather.tsx
'use client';

import { useEffect, useState } from 'react';

export function LiveWeather() {
  const [temp, setTemp] = useState<number | null>(null);

  useEffect(() => {
    navigator.geolocation.getCurrentPosition(async ({ coords }) => {
      const res = await fetch(`/api/weather?lat=${coords.latitude}&lon=${coords.longitude}`);
      const data: { temp: number } = await res.json();
      setTemp(data.temp);
    });
  }, []);

  return <p>{temp === null ? 'Detecting your location…' : `${temp}°C near you`}</p>;
}
```

### 6. Code Explanation

1. **About page**: No data and no dynamic APIs, so `next build` outputs static HTML marked `○`.
2. **Dashboard**: `await cookies()` signals that the output depends on the request, so the route is marked `ƒ` (Dynamic) and rendered per request. `cache: 'no-store'` makes sure the stats are never cached.
3. **LiveWeather**: Needs a browser-only API (`navigator.geolocation`), so it must render on the client. Note that the page around it can still be static. This is a **hybrid** page: a static shell with a client-rendered island.

### 7. Best Practices

- **Default to static**, and add dynamic behavior only where needed.
- Use **ISR / revalidation** for content that changes periodically (see the ISR question).
- Keep CSR for truly client-only needs (browser APIs, heavy interactivity, frequently polled data).
- Push dynamic parts down into small components wrapped in `<Suspense>` so the rest of the page renders fast.
- Check the `next build` output to confirm which routes are static and which are dynamic.

### 8. Common Mistakes

- Making an entire route dynamic by reading `cookies()` in the root layout.
- Assuming a `fetch` is cached by default. That was true in Next.js 14 and is **not** true in 15/16.
- Confusing SSR with React Server Components. RSCs can run at build time (static) or at request time (dynamic). "Server Component" says where the component runs, not when.
- Using CSR for data that could be fetched on the server, which creates slower pages and loading spinners.

### 9. Interview Tip

Frame the answer around **"when and where is the HTML generated?"** Then mention that in the App Router the strategy is **inferred** from API usage, and that Next.js 16's Cache Components let you mix static and dynamic at the component level. This shows you know both the classic and the modern models.

## Key Takeaways

- Pre-rendering generates HTML on the server, at build time (static) or per request (dynamic).
- SSG is fastest and cheapest; SSR is fresh and personalized; CSR runs in the browser.
- The App Router infers static or dynamic rendering from Dynamic APIs and cache settings.
- Modern pages are hybrid: static shells with dynamic or client-rendered parts.

## References

- [Next.js Docs: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js Docs: Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
- [Next.js Docs: Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Next.js Learn: Static and Dynamic Rendering](https://nextjs.org/learn/dashboard-app/static-and-dynamic-rendering)
