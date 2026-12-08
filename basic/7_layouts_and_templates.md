# Question 7: What Are Layouts and Templates in Next.js?

## Interview Question

What is a layout in the Next.js App Router? How is a template different from a layout, and when would you use each?

## Answer

### 1. Short Answer

A **layout** (`layout.tsx`) is UI that wraps a route segment and all of its children. It **persists across navigations**: it doesn't re-render or remount when you move between child pages, so its state, scroll position, and DOM are preserved. A **template** (`template.tsx`) also wraps children, but it **remounts on every navigation**, creating fresh component state and re-running effects. Use layouts for shared chrome (headers, sidebars). Use templates only when you specifically need a reset on each navigation, such as enter animations or per-page logging.

### 2. Detailed Explanation

#### Layouts

- Defined by exporting a default React component from `layout.tsx` that accepts `children`.
- The **root layout** (`app/layout.tsx`) is required and must contain `<html>` and `<body>`.
- Layouts **nest**: `app/layout.tsx` wraps `app/dashboard/layout.tsx`, which wraps `app/dashboard/page.tsx`.
- They are Server Components by default and can fetch data.
- They receive `params` (a Promise) for dynamic segments, but **not** `searchParams`.
- On navigation between sibling routes, a layout is **not re-rendered** on the server for that navigation (partial rendering).

#### Templates

- Same API as a layout: `export default function Template({ children })`.
- Rendered **between** a layout and its children: `<Layout><Template key={routeKey}>{children}</Template></Layout>`.
- Next.js gives the template a unique `key` per route, so React treats each navigation as a new instance: state resets and `useEffect` runs again.

| | Layout | Template |
|---|---|---|
| Persists across navigation | Yes | No, remounts |
| Keeps client state (e.g. input value) | Yes | No, state resets |
| `useEffect` on each navigation | No | Yes |
| Typical use | Navbars, sidebars, shells, providers | Enter/exit animations, per-page analytics, resetting forms |
| Required | Root layout is required | Optional |

### 3. Why Do Layouts Exist?

In the Pages Router, shared UI had to be re-rendered or hacked into `_app.tsx`. Persistent nested layouts bring:

- **Performance**: Shared UI isn't refetched or re-rendered, and only the changing segment is sent over the network.
- **Better UX**: A sidebar's scroll position, an open dropdown, or a playing video persist while users navigate.
- **Organization**: Each section of the app owns its shell.

Templates exist for the rare cases where persistence is not what you want.

### 4. How Does It Work?

The rendered tree for `/dashboard/settings` with a template:

```tsx
<RootLayout>
  <DashboardLayout>
    <DashboardTemplate key="/dashboard/settings">
      <SettingsPage />
    </DashboardTemplate>
  </DashboardLayout>
</RootLayout>
```

When navigating to `/dashboard/analytics`, React keeps `RootLayout` and `DashboardLayout` mounted. The template's `key` changes, so React unmounts the old template instance and mounts a new one.

### 5. Practical Example

**Layout with data fetching:**

```tsx
// app/dashboard/layout.tsx
import { getCurrentUser } from '@/lib/auth';
import { Sidebar } from './_components/sidebar';

export default async function DashboardLayout({ children }: { children: React.ReactNode }) {
  const user = await getCurrentUser(); // runs on the server

  return (
    <div className="grid grid-cols-[240px_1fr]">
      <Sidebar userName={user?.name ?? 'Guest'} />
      <main id="content">{children}</main>
    </div>
  );
}
```

**Template for a page-enter animation:**

```tsx
// app/dashboard/template.tsx
'use client';

import { useEffect } from 'react';

export default function DashboardTemplate({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    // Runs on every navigation because the template remounts
    console.log('Page view:', window.location.pathname);
  }, []);

  return <div className="animate-fade-in">{children}</div>;
}
```

### 6. Code Explanation

- **`DashboardLayout`** is an `async` Server Component. It loads the current user once and renders a sidebar that stays mounted while the user navigates inside `/dashboard`.
- `getCurrentUser` reads cookies on the server. Reading cookies makes the route dynamic, which is expected for authenticated dashboards.
- **`DashboardTemplate`** is a Client Component (`'use client'`) because it uses `useEffect`. Each navigation remounts it, so the CSS animation replays and the effect logs a page view.
- The template wraps `children` (the page) but sits inside the layout, so the sidebar is **not** animated or reset.

### 7. Visual Explanation

```mermaid
sequenceDiagram
    participant U as User
    participant L as DashboardLayout
    participant T as Template
    participant P as Page

    U->>L: Navigate to /dashboard/settings
    L->>T: Mount template instance 1
    T->>P: Render SettingsPage
    U->>L: Navigate to /dashboard/analytics
    Note over L: Layout stays mounted, state preserved
    L->>T: Unmount instance 1, mount instance 2
    T->>P: Render AnalyticsPage
```

**Explanation:** The layout keeps living between navigations. The template is destroyed and recreated, which is why its state resets and effects run again.

### 8. Best Practices

- Put **persistent UI** (navigation, shells) in layouts.
- Keep layouts lean. Heavy data fetching in a layout blocks every child page, so wrap slow parts in `<Suspense>`.
- **Don't rely on layouts for authorization checks.** Because layouts don't re-render on client navigation, a check there might not run for every page. Verify access in pages, Server Actions, and the data layer.
- Prefer layouts over templates. Reach for templates only with a clear reason.
- Use route groups to give different sections different root-level layouts.

### 9. Common Mistakes

- Expecting a layout to re-fetch data when navigating between its children. It won't.
- Trying to read `searchParams` in a layout. Use the page or `useSearchParams` in a Client Component.
- Passing data from a layout to its page via props. It is not possible. Fetch in both places; request memoization or `React.cache` deduplicates identical calls.
- Converting the whole root layout to a Client Component just to add a context provider. Instead, create a small `'use client'` `Providers` component and render it inside the Server layout.

### 10. Interview Tip

Use the phrase **"layouts persist, templates remount"** and give one example of each. Mentioning that layouts are not a safe place for authorization checks signals senior-level awareness.

## Key Takeaways

- Layouts wrap segments and persist across navigation, preserving state.
- The root layout is mandatory and defines `<html>` and `<body>`.
- Templates remount on every navigation, resetting state and re-running effects.
- Don't depend on layouts for per-page security checks.

## References

- [Next.js Docs: layout.js](https://nextjs.org/docs/app/api-reference/file-conventions/layout)
- [Next.js Docs: template.js](https://nextjs.org/docs/app/api-reference/file-conventions/template)
- [Next.js Docs: Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
