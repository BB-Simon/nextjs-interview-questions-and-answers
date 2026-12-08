# Question 21: What Are Route Groups, Parallel Routes, and Intercepting Routes?

## Interview Question

Explain route groups, parallel routes, and intercepting routes in the App Router. Give a real use case for each, such as multiple root layouts, a dashboard with independent panels, and a photo modal that becomes a full page on refresh.

## Answer

### 1. Short Answer

- **Route groups** `(folder)`: Organize routes and apply different layouts **without affecting the URL**. Example: `(marketing)` and `(app)` sections with different layouts, or multiple root layouts.
- **Parallel routes** `@slot`: Render **multiple pages in the same layout simultaneously**, each with its own loading/error states and independent navigation. Example: a dashboard with `@analytics` and `@team` panels, or conditional slots by role.
- **Intercepting routes** `(.)folder`, `(..)folder`, `(..)(..)folder`, `(...)folder`: Show a route **in the current context** (for example in a modal) during client-side navigation, while a direct visit or refresh renders the **full page**. Example: Instagram-style photo modals.

### 2. Route Groups

```text
app/
├── (marketing)/
│   ├── layout.tsx          # marketing header/footer
│   ├── page.tsx            → /
│   └── pricing/page.tsx    → /pricing
├── (app)/
│   ├── layout.tsx          # authenticated shell with sidebar
│   ├── dashboard/page.tsx  → /dashboard
│   └── settings/page.tsx   → /settings
└── layout.tsx              # root layout (or omit and define root layouts in each group)
```

- The parentheses folder name is **omitted from the URL**.
- **Multiple root layouts**: Remove `app/layout.tsx` and add a `layout.tsx` with `<html>`/`<body>` in each group. Navigating **between** different root layouts causes a full page load.
- Two groups must not resolve to the same URL (`(a)/about` and `(b)/about` is an error).

### 3. Parallel Routes

```text
app/dashboard/
├── layout.tsx            # receives children, analytics, team as props
├── page.tsx              # children slot → /dashboard
├── default.tsx           # fallback for children on unmatched sub-routes
├── @analytics/
│   ├── page.tsx
│   ├── loading.tsx       # independent loading state
│   └── default.tsx
└── @team/
    ├── page.tsx
    ├── members/page.tsx  → /dashboard/members renders here
    └── default.tsx
```

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
  analytics,
  team,
}: {
  children: React.ReactNode;
  analytics: React.ReactNode;
  team: React.ReactNode;
}) {
  return (
    <div className="grid grid-cols-2 gap-6">
      <div className="col-span-2">{children}</div>
      <section aria-label="Analytics">{analytics}</section>
      <section aria-label="Team">{team}</section>
    </div>
  );
}
```

```tsx
// app/dashboard/@analytics/default.tsx
export default function Default() {
  return null; // render nothing when this slot has no match for the current URL
}
```

**How slots resolve:**

- Slots are **not** URL segments: `@team/members` matches `/dashboard/members`.
- On **client navigation**, a slot with no match for the new URL **keeps its previous active state** (soft navigation).
- On a **hard navigation** (refresh or direct visit), Next.js can't know the previous state, so it renders `default.tsx`. **Since Next.js 16, every parallel route slot must have a `default.tsx`**, or the build fails.

**Conditional rendering by role:**

```tsx
// app/dashboard/layout.tsx (excerpt)
import { verifySession } from '@/lib/auth/dal';

export default async function Layout({ admin, user }: { admin: React.ReactNode; user: React.ReactNode }) {
  const { role } = await verifySession();
  return role === 'admin' ? admin : user;
}
```

(The data inside the `@admin` slot must still enforce authorization itself.)

### 4. Intercepting Routes — The Photo Modal Pattern

Conventions are relative to **route segments**, not file-system folders (slots and groups don't count):

| Convention | Matches |
|---|---|
| `(.)photo` | Same level |
| `(..)photo` | One level up |
| `(..)(..)photo` | Two levels up |
| `(...)photo` | From the root `app` |

```text
app/
├── layout.tsx              # renders {children} and {modal}
├── @modal/
│   ├── default.tsx         # returns null
│   └── (.)photos/[id]/page.tsx   # intercepted version → modal
├── photos/[id]/page.tsx    # full page (direct visit / refresh)
└── page.tsx                # gallery with <Link href="/photos/1">
```

```tsx
// app/layout.tsx
export default function RootLayout({ children, modal }: { children: React.ReactNode; modal: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        {children}
        {modal}
      </body>
    </html>
  );
}
```

```tsx
// app/@modal/(.)photos/[id]/page.tsx
import { Modal } from '@/components/modal';
import { getPhoto } from '@/lib/dal/photos';

export default async function PhotoModal({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const photo = await getPhoto(id);
  return (
    <Modal>
      <img src={photo.url} alt={photo.alt} className="max-h-[80vh]" />
    </Modal>
  );
}
```

```tsx
// components/modal.tsx
'use client';

import { useRouter } from 'next/navigation';
import { useEffect, useRef } from 'react';

export function Modal({ children }: { children: React.ReactNode }) {
  const router = useRouter();
  const ref = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    if (!ref.current?.open) ref.current?.showModal();
  }, []);

  return (
    <dialog ref={ref} onClose={() => router.back()} aria-label="Photo">
      {children}
      <button onClick={() => router.back()}>Close</button>
    </dialog>
  );
}
```

```tsx
// app/@modal/default.tsx
export default function Default() {
  return null;
}
```

### 5. Code Explanation

- **`@modal` slot in the root layout**: The modal renders on top of whatever page is in `children`.
- **`(.)photos/[id]`**: Intercepts `/photos/[id]` when navigating **from** within the app (soft navigation). `(.)` means "same segment level." The slot folder `@modal` doesn't count as a segment.
- **Full page**: Refreshing `/photos/1` or opening it in a new tab renders `app/photos/[id]/page.tsx`, so the URL is shareable.
- **`router.back()`**: Closing the modal navigates back, which restores the previous URL; the `@modal` slot then shows `default.tsx` (`null`).
- **`<dialog>`**: Native focus trapping and Escape handling; `onClose` keeps router state in sync.

### 6. Visual Explanation

```mermaid
flowchart TD
    Gallery["User on / gallery"] -->|"clicks Link /photos/1, soft navigation"| Intercept["@modal/(.)photos/[id] renders in a modal"]
    Intercept --> Behind["children slot still shows gallery"]
    Intercept -->|"router.back"| Gallery
    Direct["User refreshes or opens /photos/1 directly, hard navigation"] --> Full["photos/[id]/page.tsx full page"]
    Direct --> Def["@modal/default.tsx renders null"]
```

**Explanation:** The same URL renders differently depending on how the user arrived. Soft navigation from within the app is intercepted into the modal slot while the gallery stays in place. A hard navigation has no previous context, so the full page renders and the modal slot falls back to its default.

### 7. Best Practices

- Use route groups to separate concerns (marketing vs app vs admin) and to share layouts selectively.
- Always add `default.tsx` to every slot (required in Next.js 16).
- Give each parallel slot its own `loading.tsx` and `error.tsx` for independent streaming and failure isolation.
- Make intercepted modals accessible (focus management, Escape, labeled dialog).
- Keep authorization in the data layer even when slots are rendered conditionally.

### 8. Common Mistakes

- Forgetting `default.tsx` (Next.js 16 build error; earlier versions showed a 404 on refresh).
- Miscounting `(..)` levels by counting folders instead of route segments.
- Expecting route groups to change URLs.
- Navigating between different root layouts and expecting client-side navigation (it does a full reload).
- Fetching the same data in multiple slots without memoization.

### 9. Interview Tip

Use concrete UIs: **route groups → marketing vs app layouts**, **parallel routes → dashboard panels / role-based views**, **intercepting routes → shareable modals**. Mention the **soft vs hard navigation** difference and the **`default.tsx` requirement** in Next.js 16.

## Key Takeaways

- Route groups organize routes and layouts without changing URLs.
- Parallel routes render multiple independent pages in one layout via `@slot` props.
- Intercepting routes render a route in context (a modal) on soft navigation and as a full page on hard navigation.
- Every parallel slot needs a `default.tsx` in Next.js 16.

## References

- [Next.js Docs: Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups)
- [Next.js Docs: Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes)
- [Next.js Docs: Intercepting Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes)
- [Next.js Docs: default.js](https://nextjs.org/docs/app/api-reference/file-conventions/default)
