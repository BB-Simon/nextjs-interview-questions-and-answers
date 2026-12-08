# Question 12: What Is Hydration?

## Interview Question

What is hydration in React and Next.js? What causes hydration mismatch errors, and how do you fix them?

## Answer

### 1. Short Answer

**Hydration** is the process in which React, running in the browser, takes the **HTML that was pre-rendered on the server** and makes it interactive by attaching event handlers and initializing component state, without re-creating the DOM. In Next.js, only **Client Components** are hydrated; Server Components produce HTML but no client-side JavaScript. A **hydration mismatch** happens when the HTML React renders in the browser during hydration differs from the server-rendered HTML.

### 2. Detailed Explanation

Think of server-rendered HTML as a **photo of the UI**: it looks right, but clicking a button does nothing. Hydration brings the photo to life:

1. The browser receives HTML and paints it, so the user sees content quickly (good **FCP/LCP**).
2. The browser downloads the JavaScript for Client Components.
3. React calls `hydrateRoot()`, renders the Client Components in memory, and **walks the existing DOM**, matching its virtual tree against the real nodes.
4. React attaches event listeners and runs effects (`useEffect`), and the page becomes interactive.

Between steps 1 and 4 the page is visible but not interactive. Shrinking that gap is a major goal of performance work (shipping less client JS, code splitting, Server Components).

#### Selective hydration (React 18+)

With Suspense and streaming, React hydrates **in chunks**. Parts of the page wrapped in `<Suspense>` hydrate independently, and React **prioritizes** the part the user is interacting with. A click on a not-yet-hydrated component is replayed after it hydrates.

#### What Next.js adds

- Server Components are never hydrated. They have no client code. Their output is described in the **RSC Payload**, which React uses to reconstruct the tree in the browser without needing their source code.
- Client Components are pre-rendered to HTML on the server (they **do** run on the server for the initial HTML) and then hydrated in the browser.

### 3. Why Does Hydration Exist?

Without it you'd have to choose between:

- **Pure CSR**: interactive but slow first paint and poor SEO.
- **Pure server HTML**: fast but not interactive.

Hydration gives you **both**: fast server HTML plus client-side interactivity, using the same component code.

### 4. How Does It Work? — Visual

```mermaid
sequenceDiagram
    participant S as Next.js Server
    participant B as Browser
    participant R as React in Browser

    S->>B: HTML stream for Server + Client Components
    B->>B: Parse and paint HTML, content visible
    S->>B: RSC Payload inline in script tags
    B->>B: Download JS chunks for Client Components
    B->>R: hydrateRoot on the document
    R->>R: Rebuild tree from RSC Payload
    R->>B: Match virtual tree against existing DOM
    R->>B: Attach event handlers, run effects
    Note over B,R: Page is now interactive
```

**Explanation:** The HTML provides the instant visual. The RSC Payload tells React what the Server Component parts of the tree look like and where Client Components go. The JavaScript chunks supply the Client Component code. React then "adopts" the existing DOM instead of rebuilding it.

### 5. Hydration Mismatches — Practical Examples

A mismatch happens when the server and the first client render produce **different output**. Common causes:

1. Time-dependent values: `new Date()`, `Date.now()`.
2. Randomness: `Math.random()`, random IDs.
3. Browser-only checks: `typeof window !== 'undefined'`, `localStorage`, `window.innerWidth`.
4. Locale or time-zone formatting differences between server and client.
5. Invalid HTML nesting (`<p><div/></p>`, `<a>` inside `<a>`) that the browser "fixes" during parsing.
6. Browser extensions that modify the DOM before hydration.

**Problem:**

```tsx
'use client';

export function Greeting() {
  // Server (UTC) and client (user time zone) produce different strings
  return <p>Rendered at {new Date().toLocaleTimeString()}</p>;
}
```

**Fix 1 — Render client-only values after mount:**

```tsx
'use client';

import { useEffect, useState } from 'react';

export function LocalTime() {
  const [time, setTime] = useState<string | null>(null);

  useEffect(() => {
    setTime(new Date().toLocaleTimeString()); // runs only in the browser, after hydration
  }, []);

  return <p>Local time: {time ?? '—'}</p>;
}
```

**Fix 2 — Disable SSR for a browser-only component:**

```tsx
'use client';

import dynamic from 'next/dynamic';

const MapView = dynamic(() => import('./map-view'), {
  ssr: false, // only allowed inside Client Components
  loading: () => <div className="h-96 animate-pulse bg-gray-100" />,
});

export function StoreLocator() {
  return <MapView />;
}
```

**Fix 3 — Stable IDs with `useId`:**

```tsx
'use client';

import { useId } from 'react';

export function EmailField() {
  const id = useId(); // identical on server and client
  return (
    <>
      <label htmlFor={id}>Email</label>
      <input id={id} type="email" name="email" />
    </>
  );
}
```

**Fix 4 — Intentional, unavoidable differences (last resort):**

```tsx
<time dateTime={iso} suppressHydrationWarning>
  {new Date(iso).toLocaleString()}
</time>
```

### 6. Code Explanation

- **Fix 1**: The server and the first client render both output `—`, so they match. After hydration `useEffect` runs in the browser and updates the state. This is the standard pattern for anything that depends on the browser.
- **Fix 2**: `next/dynamic` with `ssr: false` skips server rendering for that component entirely. The server sends the loading placeholder, and the browser loads and renders the component. Use it for libraries that touch `window` at import time (maps, charts, rich-text editors).
- **Fix 3**: `useId` generates deterministic IDs based on the component's position in the tree. It is safe for SSR, unlike `Math.random()`.
- **Fix 4**: `suppressHydrationWarning` silences the warning for **one level** of text content only. Use it sparingly, for things like timestamps.

### 7. Best Practices

- Keep as much UI as possible in **Server Components**: less to hydrate means faster interactivity.
- Make Client Components render **deterministically** on their first render.
- Use `useEffect` or `useSyncExternalStore` for browser-only state.
- Validate HTML nesting; React 19 prints clearer hydration diffs in the console.
- Use Suspense boundaries so large pages hydrate progressively.

### 8. Common Mistakes

- Using `if (typeof window !== 'undefined')` to branch **render output**. The server and client then render different trees.
- Reading `localStorage` during render to pick a theme. Use a cookie that the server can read, or a small inline script, instead.
- Sprinkling `suppressHydrationWarning` everywhere to hide real bugs.
- Thinking Server Components are hydrated. Only Client Components are.

### 9. Interview Tip

Define hydration in one sentence ("attaching React's interactivity to server-rendered HTML"), list **three causes of mismatches**, and give **the `useEffect` fix**. If you have time, mention selective hydration and that Server Components reduce hydration cost.

## Key Takeaways

- Hydration makes server-rendered HTML interactive without re-creating the DOM.
- In Next.js, only Client Components hydrate; Server Components ship no JS.
- Mismatches come from non-deterministic or browser-only values during the first render.
- Fix them with `useEffect`, `useId`, `dynamic(..., { ssr: false })`, or (rarely) `suppressHydrationWarning`.

## References

- [React: hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)
- [Next.js Docs: Hydration error](https://nextjs.org/docs/messages/react-hydration-error)
- [Next.js Docs: Lazy Loading](https://nextjs.org/docs/app/guides/lazy-loading)
- [React: useId](https://react.dev/reference/react/useId)
