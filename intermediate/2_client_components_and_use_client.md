# Question 2: What Are Client Components, and What Does `'use client'` Actually Do?

## Interview Question

What exactly does the `'use client'` directive do? Does it mean the component only runs in the browser? What should and shouldn't be placed in Client Components?

## Answer

### 1. Short Answer

`'use client'` marks a **module boundary** between server and client code. It tells the bundler: *"this file and everything it imports belong to the client module graph; when a Server Component renders an export of this file, send a reference to it instead of executing it."* Client Components **do** render on the server for the initial HTML (SSR), and they are then **hydrated and re-rendered in the browser**. You need `'use client'` for state, effects, event handlers, context, and browser APIs.

### 2. Detailed Explanation

#### What the directive really means

- It is placed at the **top of a file**, before imports.
- It marks the module's exports as **entry points** into the client bundle.
- You only need it at the **boundary**. Components imported *by* a Client Component are automatically client code, so they don't need their own directive.
- It is **not** "client-side rendering only." To skip SSR for a component, use `next/dynamic` with `ssr: false`.

#### What happens to a Client Component

1. **Server (initial request)**: React SSR runs the component to produce HTML (effects don't run; `window` is unavailable).
2. **Browser**: Its JS chunk is downloaded and React hydrates it, attaching event listeners and running effects.
3. **Afterwards**: It re-renders in the browser when state or props change.

#### What to put in Client Components

| Put in Client Components | Keep in Server Components |
|---|---|
| `onClick`, `onChange`, form interactivity | Data fetching and DB access |
| `useState`, `useReducer`, `useEffect` | Access to secrets / env vars |
| Context providers and consumers | Large dependencies used only for rendering |
| Browser APIs (localStorage, geolocation, IntersectionObserver) | Static content: text, layout, lists |
| Libraries that rely on the above (charts, maps, animation libraries) | SEO-critical content |
| Custom hooks | Authorization checks |

### 3. Why Is It a Boundary and Not a Per-Component Flag?

Because **imports are transitive**. If `Button.tsx` is client code, everything it imports must be bundled for the browser too. React made the boundary explicit at the module level so the bundler can deterministically split the module graph, and so developers can see where code crosses the network.

### 4. How Does It Work?

```mermaid
flowchart TB
    subgraph ServerGraph["Server module graph"]
        Page["page.tsx - Server"]
        Header["header.tsx - Server"]
    end

    subgraph ClientGraph["Client module graph"]
        Search["search.tsx - use client boundary"]
        Input["input.tsx - imported by search, client automatically"]
        Lib["date-picker library - client automatically"]
    end

    Page --> Header
    Header -->|"renders, emits client reference"| Search
    Search --> Input
    Search --> Lib
```

**Explanation:** `header.tsx` is a Server Component that renders `<Search />`. Because `search.tsx` starts with `'use client'`, the server does not execute it as server code. It emits a **reference** (module ID, export name, props) in the RSC Payload, and `search.tsx` plus everything it imports goes into the client bundle.

### 5. Practical Example — Pushing the Boundary Down

**Bad: the whole page becomes client code**

```tsx
// app/products/page.tsx
'use client'; // pulls ProductGrid, filters, formatting libs, etc. into the client bundle

import { useState } from 'react';
// …cannot be async, cannot query the DB, must fetch via API from the browser
```

**Good: only the interactive part is client code**

```tsx
// app/products/page.tsx — Server Component
import { getProducts } from '@/lib/data/products';
import { ProductGrid } from './product-grid';
import { SortSelect } from './sort-select';

export default async function ProductsPage({
  searchParams,
}: {
  searchParams: Promise<{ sort?: 'price' | 'rating' }>;
}) {
  const { sort = 'rating' } = await searchParams;
  const products = await getProducts({ sort });

  return (
    <>
      <SortSelect current={sort} />         {/* client: interactive */}
      <ProductGrid products={products} />   {/* server: just markup */}
    </>
  );
}
```

```tsx
// app/products/sort-select.tsx
'use client';

import { useRouter, useSearchParams, usePathname } from 'next/navigation';
import { useTransition } from 'react';

export function SortSelect({ current }: { current: string }) {
  const router = useRouter();
  const pathname = usePathname();
  const searchParams = useSearchParams();
  const [isPending, startTransition] = useTransition();

  function onChange(e: React.ChangeEvent<HTMLSelectElement>) {
    const params = new URLSearchParams(searchParams);
    params.set('sort', e.target.value);
    startTransition(() => router.replace(`${pathname}?${params.toString()}`));
  }

  return (
    <label>
      Sort by{' '}
      <select value={current} onChange={onChange} disabled={isPending}>
        <option value="rating">Rating</option>
        <option value="price">Price</option>
      </select>
      {isPending && <span role="status"> Updating…</span>}
    </label>
  );
}
```

**Wrapping a third-party component that lacks `'use client'`:**

```tsx
// components/ui/carousel.tsx
'use client';
export { Carousel } from 'some-carousel-library'; // re-export creates the boundary
```

### 6. Code Explanation

- **`ProductsPage`** stays a Server Component. It reads `searchParams`, queries data on the server, and renders the grid as plain HTML.
- **`SortSelect`** is the only client boundary. It uses hooks (`useRouter`, `useSearchParams`, `useTransition`) and an `onChange` handler.
- **`router.replace`** updates the URL, which triggers a server re-render of the page with the new `searchParams`. The server sends a new RSC Payload, and the grid updates without the grid itself ever being client code.
- **`useTransition`** keeps the current UI visible during the server round trip and exposes `isPending` for feedback.
- **Re-export wrapper**: Some libraries use hooks but don't ship a `'use client'` directive. Re-exporting them from your own `'use client'` file lets Server Components render them.

### 7. Best Practices

- Place `'use client'` at the **leaves**: buttons, inputs, interactive widgets.
- Keep client props small and serializable.
- Wrap third-party interactive libraries in your own client modules.
- Use `import 'client-only'` for modules that must never run on the server (for example ones that touch `window` at import time).
- Use the `children` pattern to place Server Components inside client wrappers (see the next question).

### 8. Common Mistakes

- Adding `'use client'` to every file "to be safe."
- Adding `'use client'` to `layout.tsx` or `page.tsx`, which converts the entire subtree.
- Assuming `useEffect` runs on the server. It doesn't, but the component's render body does.
- Accessing `window` in the render body of a Client Component, which crashes during SSR.
- Exporting non-serializable props from Server to Client (callbacks, class instances).

### 9. Interview Tip

Correct the most common misconception: **"`'use client'` doesn't mean client-only rendering. It marks a module-graph boundary, and those components still SSR."** Then show how pushing the boundary down reduces bundle size.

## Key Takeaways

- `'use client'` marks a module boundary into the client bundle, not "browser-only rendering."
- Client Components SSR for initial HTML and then hydrate.
- Everything imported by a client module becomes client code.
- Keep the boundary at the leaves of the component tree.

## References

- [React: 'use client'](https://react.dev/reference/rsc/use-client)
- [Next.js Docs: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js Docs: Lazy Loading (ssr: false)](https://nextjs.org/docs/app/guides/lazy-loading)
