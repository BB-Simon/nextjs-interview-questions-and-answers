# Question 4: How Do Client-Side Navigation and the App Router Work Internally?

## Interview Question

Explain how the App Router performs client-side navigation internally: the router state tree, prefetching, the client Router Cache, partial rendering, soft vs hard navigation, `router.refresh()`, and how Server Action responses update the UI.

## Answer

### 1. Short Answer

The App Router keeps, in the browser, a **router state tree** that mirrors the **segment tree** of the current URL (root layout → nested layouts → page, plus parallel slots), and a **cache of RSC Payloads per segment** (the Router Cache). On navigation, the router computes the **diff** between the current and target segment trees and requests from the server **only the segments below the deepest shared layout** (partial rendering), sending its current tree in a request header so the server knows what to skip. Prefetching fills the cache ahead of time. React applies the result inside a **transition**, so the old UI stays interactive until the new segments are ready, and shared layouts keep their state. **Soft navigation** reuses the tree; **hard navigation** (full reload) happens when root layouts differ, for external URLs, or when recovering from certain errors.

### 2. Detailed Explanation

#### 2.1 Router state tree

For `/dashboard/settings` the client holds roughly:

```text
[""]                       root layout
 └─ ["dashboard"]          dashboard layout
     └─ ["settings"]       settings segment
         └─ ["__PAGE__"]   page
```

Dynamic segments are stored with their param values (e.g. `["slug","hello","d"]`), and parallel routes add sibling branches (e.g. `children`, `@modal`).

#### 2.2 Navigation request

When navigating, the router sends a request to the target URL with headers such as:

- `RSC: 1`: Return a Flight payload, not HTML.
- `Next-Router-State-Tree`: The (encoded) current tree, so the server can skip shared segments.
- `Next-Router-Prefetch: 1` (for prefetches).
- An `_rsc` query parameter to avoid shared HTTP cache collisions between HTML and payload responses.

The server renders only the **new** segments and returns their Flight data, which the client merges into its cache and tree.

#### 2.3 Prefetching

| Route type | What `<Link>` prefetches (default) |
|---|---|
| Static | Full route payload |
| Dynamic | Shared layouts down to the first `loading.tsx` boundary (instant loading state) |
| `prefetch={true}` | Full payload even for dynamic routes |
| `prefetch={false}` | Nothing (still navigates client-side) |

**Next.js 16 changes:** **Layout deduplication**: a shared layout is downloaded once even if 50 links point to routes using it. **Incremental prefetching**: only segments not already cached are requested, and prefetches are cancelled when links leave the viewport and re-run on hover or when invalidated. More requests may be made, but total transfer is much lower.

With **Cache Components**, prefetches can include the static shell of a route (cached parts) and leave dynamic holes to stream on navigation.

#### 2.4 Router Cache lifetimes (version-specific)

- **Next.js 14**: Dynamic pages reused for 30 s, static for 5 min.
- **Next.js 15+**: `staleTimes.dynamic` default **0** for page segments (always fetched fresh on navigation); layouts and loading states still reused. Back/forward restores from cache. Configurable via `experimental.staleTimes`.

#### 2.5 Invalidation of the client cache

- `router.refresh()`: Re-fetches the current route from the root and merges it in, keeping client state.
- Server Actions calling `revalidatePath`, `revalidateTag`, `updateTag`, `refresh()`, or setting cookies: the action response includes fresh payload and the cache is invalidated.
- Hard reload: clears everything.

### 3. Visual Explanation — App Router Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser - App Router runtime"]
        Link["Link / router.push"]
        State["Router state tree"]
        RC["Router Cache: segment to payload"]
        Pref["Prefetch scheduler: viewport, hover, priority"]
        React["React transition + reconciliation"]
    end

    subgraph Server["Next.js Server"]
        Diff["Compare client tree vs target route"]
        Render["Render only changed segments"]
        Flight["Flight payload"]
    end

    Pref -->|"RSC + prefetch headers"| Diff
    Link --> State
    State -->|"lookup target segments"| RC
    RC -->|"missing or stale segments"| Diff
    Diff --> Render --> Flight
    Flight --> RC
    RC --> React
    React -->|"commit, update URL, keep shared layouts"| State
```

**Explanation:** The router is a cache-backed state machine. Prefetching and navigation both ask the server for **segment-level** payloads based on the client's current tree. React merges the new segments in a transition, which is why layouts persist and the UI never goes blank.

### 4. Navigation Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant L as Link
    participant R as Client Router
    participant C as Router Cache
    participant S as Server

    L->>R: Link enters viewport
    R->>S: Prefetch /shop/shoes up to loading boundary
    S-->>C: Layout + loading payload
    U->>L: Click
    R->>C: Get target segments
    C-->>R: Layout + loading available, page missing
    R->>R: startTransition: render loading state inside shop layout
    R->>S: GET /shop/shoes with RSC header and current tree
    S-->>R: Stream page segment payload
    R->>C: Store segment
    R->>U: Commit page, history.pushState, scroll handling
```

**Explanation:** Because the loading boundary was prefetched, the click produces **instant feedback**. The page segment streams in afterward. Only `/shop/shoes`'s page segment is rendered on the server; the shared `shop` layout is not re-rendered.

### 5. Practical Example — Controlling Navigation Behavior

```tsx
// components/product-links.tsx
'use client';

import Link from 'next/link';
import { useRouter } from 'next/navigation';

export function ProductLinks({ ids }: { ids: string[] }) {
  const router = useRouter();

  return (
    <ul>
      {ids.map((id) => (
        <li key={id}>
          <Link
            href={`/products/${id}`}
            prefetch={false}                                     // huge list: avoid viewport prefetch storms
            onMouseEnter={() => router.prefetch(`/products/${id}`)} // prefetch on intent instead
          >
            Product {id}
          </Link>
        </li>
      ))}
    </ul>
  );
}
```

```ts
// next.config.ts — tune Router Cache staleness (experimental)
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  experimental: {
    staleTimes: { dynamic: 30, static: 180 }, // seconds
  },
};
export default nextConfig;
```

```tsx
// After a mutation done outside Server Actions (e.g., third-party SDK)
'use client';
import { useRouter } from 'next/navigation';
import { useTransition } from 'react';

export function SyncButton() {
  const router = useRouter();
  const [pending, start] = useTransition();
  return (
    <button
      disabled={pending}
      onClick={() =>
        start(async () => {
          await fetch('/api/sync', { method: 'POST' });
          router.refresh(); // re-fetch server payload, keep client state
        })
      }
    >
      Sync now
    </button>
  );
}
```

### 6. Code Explanation

- **`prefetch={false}` + hover prefetch**: Long lists can trigger hundreds of prefetches. Prefetching on intent (hover/focus) balances speed and bandwidth.
- **`staleTimes`**: Restores some reuse of dynamic page segments in the client cache (Next.js 15+ defaults to 0). Use it when slight staleness is acceptable for faster navigations.
- **`router.refresh()`**: Required when data changed through a path that Next.js doesn't know about. Server Actions with revalidation handle this automatically.

### 7. Soft vs Hard Navigation

| Situation | Result |
|---|---|
| `<Link>`/`router.push` within the same root layout | Soft (client-side) |
| Navigating between different root layouts (multiple root layouts via route groups) | Hard (full reload) |
| External URL / `<a>` without Link | Hard |
| Version skew (new deployment, missing chunks) | Next.js falls back to hard navigation |
| Intercepting routes | Soft: intercepted view. Hard: full page |

### 8. Best Practices

- Add `loading.tsx` to dynamic routes so prefetch yields instant feedback.
- Keep shared UI in layouts to maximize partial rendering.
- Use Server Actions for mutations so cache invalidation and UI refresh happen automatically.
- Tune prefetching for very long link lists.
- Configure `deploymentId` (or the platform's skew protection) to handle version skew gracefully.

### 9. Common Mistakes

- Expecting stale-time behavior from Next.js 14 in 15/16, or vice versa.
- Doing mutations via `fetch` and forgetting `router.refresh()`.
- Placing frequently changing data in layouts and expecting it to update on navigation.
- Building navigation with `<a>` tags, which loses all router benefits.

### 10. Interview Tip

Mention the **router state tree header**, **segment-level payload fetching (partial rendering)**, **prefetch-to-loading-boundary for dynamic routes**, and the **Next.js 15 staleTimes default change** plus the **Next.js 16 layout deduplication**.

## Key Takeaways

- The client keeps a segment tree and a per-segment payload cache.
- Navigations fetch only segments below the shared layout, rendered on the server with knowledge of the client tree.
- Prefetching fills the cache; dynamic routes prefetch up to the loading boundary.
- Server Actions and `router.refresh()` invalidate and refresh client cache entries.

## References

- [Next.js Docs: Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Next.js Docs: staleTimes](https://nextjs.org/docs/app/api-reference/config/next-config-js/staleTimes)
- [Next.js 16 release blog (routing and prefetching)](https://nextjs.org/blog/next-16)
- [Next.js Docs: useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router)
