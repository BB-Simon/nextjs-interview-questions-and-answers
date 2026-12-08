# Question 5: How Does File-Based Routing and Nested Routing Work in Next.js?

## Interview Question

What is file-based routing? How do you create nested routes in the Next.js App Router?

## Answer

### 1. Short Answer

In **file-based routing**, the folder structure inside `app/` *is* the routing configuration. Each folder represents a **URL segment**, and a `page.tsx` file inside it makes that segment publicly accessible. **Nested routes** are created simply by nesting folders: `app/dashboard/settings/page.tsx` serves `/dashboard/settings`. Each level can contribute its own layout, loading, and error UI.

### 2. Detailed Explanation

Key vocabulary from the Next.js docs:

- **Tree**: The hierarchy of folders.
- **Segment**: One part of the URL path (`/dashboard/settings` has segments `dashboard` and `settings`).
- **Root segment**: `app/` itself.
- **Leaf segment**: A segment with no children.

Rules:

1. A folder **without** `page.tsx` is not a route. It can still hold a layout for child routes or private files.
2. Only `page.tsx` (UI) and `route.ts` (API) are publicly exposed. Other files (`button.tsx`, `utils.ts`, `*.test.tsx`) are safely colocated.
3. Supported extensions for special files: `.js`, `.jsx`, `.ts`, `.tsx`.

```text
app/
├── page.tsx                       → /
├── about/page.tsx                 → /about
├── blog/
│   ├── page.tsx                   → /blog
│   └── [slug]/page.tsx            → /blog/:slug
├── dashboard/
│   ├── layout.tsx                 (wraps everything in /dashboard/*)
│   ├── page.tsx                   → /dashboard
│   ├── settings/page.tsx          → /dashboard/settings
│   └── analytics/
│       ├── components/chart.tsx   (NOT a route; colocated)
│       └── page.tsx               → /dashboard/analytics
├── (marketing)/pricing/page.tsx   → /pricing   (route group, no URL segment)
└── _lib/helpers.ts                (private folder, ignored by routing)
```

### 3. Why Does It Exist?

- **No route config to maintain**: Adding a page means adding a folder.
- **Predictability**: Anyone can find the code for a URL by following the path.
- **Natural nesting**: UI often nests the same way URLs do (dashboard → settings → profile), so layouts map onto the folder tree.
- **Automatic code splitting**: Each route segment becomes its own bundle chunk.

### 4. How Does It Work?

When Next.js builds the app it generates a route manifest from the file tree. At request time:

1. The router matches the URL against the manifest, preferring static segments over dynamic ones (`/blog/new` matches `blog/new/page.tsx` before `blog/[slug]/page.tsx`).
2. It collects every `layout.tsx`, `loading.tsx`, `error.tsx`, etc. on the path from root to leaf.
3. It renders them nested inside each other, with the page at the bottom.

On client-side navigation from `/dashboard/settings` to `/dashboard/analytics`, the shared `dashboard/layout.tsx` is **preserved** and keeps its state. Only the page segment below it changes. This is called **partial rendering**.

### 5. Practical Example — Nested Dashboard

```tsx
// app/dashboard/layout.tsx
import Link from 'next/link';

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen">
      <nav aria-label="Dashboard" className="w-56 border-r p-4">
        <ul className="space-y-2">
          <li><Link href="/dashboard">Overview</Link></li>
          <li><Link href="/dashboard/analytics">Analytics</Link></li>
          <li><Link href="/dashboard/settings">Settings</Link></li>
        </ul>
      </nav>
      <main className="flex-1 p-6">{children}</main>
    </div>
  );
}
```

```tsx
// app/dashboard/settings/page.tsx
export const metadata = { title: 'Settings' };

export default function SettingsPage() {
  return (
    <section>
      <h1 className="text-2xl font-semibold">Settings</h1>
      <p>Manage your account preferences.</p>
    </section>
  );
}
```

### 6. Code Explanation

- `dashboard/layout.tsx` receives `children`, which is whichever page or child layout matches below it (`/dashboard`, `/dashboard/settings`, …).
- The sidebar `<nav>` is rendered once and **persists** while moving between dashboard pages. Scroll position and any client state inside it are preserved.
- `<Link>` enables client-side navigation with prefetching.
- `settings/page.tsx` is a simple Server Component; it exports `metadata` to set the page title.
- Both files are Server Components, so no JavaScript ships for them except the small `Link` client logic.

### 7. Visual Explanation

```mermaid
flowchart TD
    Root["app/ - root segment"] --> RL["layout.tsx - Root Layout"]
    RL --> Home["page.tsx - URL /"]
    RL --> Dash["dashboard/ segment"]
    Dash --> DL["layout.tsx - Dashboard Layout"]
    DL --> DP["page.tsx - URL /dashboard"]
    DL --> Set["settings/page.tsx - URL /dashboard/settings"]
    DL --> Ana["analytics/page.tsx - URL /dashboard/analytics"]
    Ana -.-> Comp["components/chart.tsx - colocated, not routable"]
```

**Explanation:** Solid arrows show how segments nest. The dashboard layout wraps all three dashboard pages. The dashed arrow shows a colocated file: it lives in a route folder but isn't publicly accessible, because it's not named `page` or `route`.

### 8. Best Practices

- Use **route groups** `(name)` to organize sections or apply different layouts without changing URLs.
- Use **private folders** `_name` for internal helpers that should never be routable.
- Colocate route-specific components; move shared ones to `components/`.
- Keep nesting meaningful. Deep trees with many layouts can make the UI harder to reason about.

### 9. Common Mistakes

- Creating `app/about.tsx` and expecting `/about`. In the App Router you need `app/about/page.tsx`.
- Expecting a folder with only `layout.tsx` to be navigable. It returns 404 without a `page.tsx`.
- Defining the same URL in two route groups (`(a)/about` and `(b)/about`), which is a build error.
- Fetching the same data in a layout and its page and expecting the layout to re-render on navigation. Layouts don't re-render on sibling navigation.

### 10. Interview Tip

Explain the **"folders = segments, `page` = public"** rule, then mention **partial rendering**: layouts persist during navigation. That detail shows you understand runtime behavior, not just naming conventions.

## Key Takeaways

- Folders inside `app/` define URL segments; `page.tsx` makes them routable.
- Nested folders create nested routes, and layouts at each level wrap their children.
- Shared layouts persist across navigation (partial rendering).
- Route groups and private folders help organize code without affecting URLs.

## References

- [Next.js Docs: Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Next.js Docs: Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js Docs: Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups)
