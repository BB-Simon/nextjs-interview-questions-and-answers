# Question 9: How Do the Link Component and Navigation Work in Next.js?

## Interview Question

What is the `<Link>` component? How does navigation work in the App Router, and when would you use `useRouter` or `redirect` instead?

## Answer

### 1. Short Answer

`<Link>` (from `next/link`) is a React component that extends the HTML `<a>` tag to provide **client-side navigation** and **prefetching**. Instead of a full page reload, clicking a Link fetches only the parts of the new route that changed (the RSC Payload for those segments) and updates the UI while preserving shared layouts and client state. For programmatic navigation in Client Components, use `useRouter()` from `next/navigation`. On the server (Server Components, Server Actions, Route Handlers), use `redirect()` or `permanentRedirect()`.

### 2. Detailed Explanation

There are four ways to navigate in the App Router:

| Method | Where | Use case |
|---|---|---|
| `<Link href="…">` | Server or Client Components | Default for user-clickable navigation |
| `useRouter()` → `router.push/replace/back/refresh/prefetch` | Client Components only | Navigate after an event (for example after a form succeeds) |
| `redirect()` / `permanentRedirect()` | Server Components, Server Actions, Route Handlers | Server-side redirects (auth, moved content) |
| Native History API (`window.history.pushState`) | Client | Update the URL (for example for filters) without a server round trip; integrates with `useSearchParams` |

#### Prefetching

- In production, `<Link>`s that enter the **viewport** are prefetched automatically.
- For **static** routes, the full route payload is prefetched.
- For **dynamic** routes, only the shared layout down to the first `loading.tsx` boundary is prefetched, which makes navigation feel instant (the loading UI shows right away).
- `prefetch={false}` disables it (useful for very long lists). `prefetch={true}` forces a full prefetch even for dynamic routes.
- Prefetching is disabled in development.

> **Version note:** Next.js 16 reworked prefetching: shared layouts are deduplicated across prefetches (downloaded once instead of once per link), and prefetching is incremental (only parts not already in the cache are requested).

### 3. Why Do We Need It?

A plain `<a>` causes a **full document reload**: the browser discards the page, re-downloads HTML, re-executes JS, and loses all client state. `<Link>`:

- Avoids reloading shared layouts and JavaScript.
- Preserves React state (for example a sidebar's open sections).
- Makes navigation feel instant through prefetching.
- Still renders a real `<a href>`, so it works for SEO, accessibility, middle-click, and "open in new tab".

### 4. How Does It Work?

1. `<Link>` renders `<a href="/products">`.
2. When the link becomes visible, Next.js prefetches the route's RSC Payload into the client **Router Cache**.
3. On click, Next.js prevents the default browser navigation and calls the router.
4. The router uses the prefetched data, or fetches the missing segments from the server.
5. React reconciles the new segments into the existing tree inside a **transition**, so the old UI stays responsive until the new UI is ready.
6. The URL is updated with the History API, and scroll is restored or moved to the top.

### 5. Practical Example

```tsx
// app/components/main-nav.tsx (Client Component for active-link styling)
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';

const links = [
  { href: '/', label: 'Home' },
  { href: '/products', label: 'Products' },
  { href: '/cart', label: 'Cart' },
];

export function MainNav() {
  const pathname = usePathname();

  return (
    <nav aria-label="Main">
      <ul className="flex gap-4">
        {links.map(({ href, label }) => {
          const isActive = href === '/' ? pathname === '/' : pathname.startsWith(href);
          return (
            <li key={href}>
              <Link
                href={href}
                aria-current={isActive ? 'page' : undefined}
                className={isActive ? 'font-bold underline' : ''}
              >
                {label}
              </Link>
            </li>
          );
        })}
      </ul>
    </nav>
  );
}
```

Programmatic navigation after a successful action:

```tsx
'use client';

import { useRouter } from 'next/navigation';
import { useTransition } from 'react';

export function CheckoutButton({ cartId }: { cartId: string }) {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();

  async function handleCheckout() {
    const res = await fetch(`/api/checkout/${cartId}`, { method: 'POST' });
    if (!res.ok) return alert('Checkout failed');
    const { orderId } = await res.json();
    startTransition(() => router.push(`/orders/${orderId}`));
  }

  return (
    <button onClick={handleCheckout} disabled={isPending}>
      {isPending ? 'Processing…' : 'Checkout'}
    </button>
  );
}
```

Server-side redirect:

```tsx
// app/account/page.tsx
import { redirect } from 'next/navigation';
import { getSession } from '@/lib/session';

export default async function AccountPage() {
  const session = await getSession();
  if (!session) redirect('/login?next=/account');
  return <h1>Welcome back, {session.user.name}</h1>;
}
```

### 6. Code Explanation

- **`MainNav`** is a Client Component because `usePathname` reads the current URL in the browser. `aria-current="page"` tells assistive technology which link is active.
- **`Link`**: The `href` can be a string or a URL object (`{ pathname: '/products', query: { sort: 'price' } }`). Other props: `replace` (replace the history entry), `scroll={false}` (keep scroll position), `prefetch`.
- **`useRouter`** must be imported from `next/navigation` (not `next/router`). `router.push` adds a history entry, `router.replace` doesn't, and `router.refresh()` re-fetches the current route's Server Components without losing client state.
- **`startTransition`** marks the navigation as non-urgent, and `isPending` gives you a loading indicator.
- **`redirect()`** throws internally. In Server Components it returns a 307 for the initial request; in Server Actions it triggers a client-side navigation. Never wrap it in try/catch.

### 7. Visual Explanation

```mermaid
sequenceDiagram
    participant U as User
    participant L as Link component
    participant RC as Client Router Cache
    participant S as Next.js Server

    L->>S: Prefetch when link enters viewport
    S-->>RC: RSC Payload for route segments
    U->>L: Click
    L->>RC: Look up prefetched segments
    alt Cache hit
        RC-->>L: Use cached payload
    else Cache miss or stale
        L->>S: Fetch RSC Payload for changed segments
        S-->>L: Stream payload
    end
    L->>U: Update URL and render new segments, layouts preserved
```

**Explanation:** Prefetching moves network work *before* the click. On click, the router reuses cached segments where possible and only asks the server for what is missing. Because only the changed segments are rendered, shared layouts keep their state.

### 8. Best Practices

- Use `<Link>` for all internal navigation, and `<a>` for external sites.
- Add `loading.tsx` to dynamic routes so prefetching gives instant feedback.
- Use `redirect()` on the server for auth gates instead of client-side redirects (no flash of protected content).
- Disable prefetch for huge lists of links if network usage matters.
- Keep `usePathname`/`useRouter` usage in small Client Components, not entire pages.

### 9. Common Mistakes

- Importing `useRouter` from `next/router` in the App Router.
- Using `router.push` for simple links (bad for accessibility and SEO; no prefetching on hover).
- Wrapping `<a>` inside `<Link>` (needed only in Next.js 12 and earlier; now `<Link>` renders the `<a>` itself).
- Catching `redirect()` errors in try/catch, which silently cancels the redirect.
- Expecting prefetching to work in `next dev`. It only runs in production builds.

### 10. Interview Tip

Mention the three layers: **prefetching**, the **client Router Cache**, and **partial rendering**. Together they explain why App Router navigation feels like an SPA while the pages are server-rendered.

## Key Takeaways

- `<Link>` provides client-side navigation with automatic prefetching and still renders a real `<a>`.
- `useRouter` (from `next/navigation`) handles programmatic navigation in Client Components.
- `redirect()` handles server-side redirects; it throws, so never catch it.
- Navigation fetches only changed segments and preserves shared layouts.

## References

- [Next.js Docs: Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Next.js Docs: Link Component](https://nextjs.org/docs/app/api-reference/components/link)
- [Next.js Docs: useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router)
- [Next.js Docs: redirect](https://nextjs.org/docs/app/api-reference/functions/redirect)
