# Question 22: How Do You Pass Fetched Data Between Components in Next.js?

## Interview Question

You fetched data in a Server Component. How do you share it with child components, sibling components, layouts, and Client Components? Can a layout pass data to its page?

## Answer

### 1. Short Answer

In the App Router there are four main techniques:

1. **Props**: Pass data from a Server Component to its children (Server or Client). Props to Client Components must be **serializable**.
2. **Fetch where needed + memoization**: Instead of prop-drilling, each component calls the same data function. Next.js **deduplicates identical `fetch` calls** within a request, and `React.cache()` deduplicates other functions (for example DB queries).
3. **Passing promises**: Start a fetch in a Server Component and pass the **unresolved promise** to a Client Component that reads it with `use()`.
4. **React Context (client-side only)**: Wrap client subtrees in a provider that receives server-fetched data as a prop.

A layout **cannot pass props to its page**. `children` is rendered by the router, not by you. Use technique 2 instead.

### 2. Detailed Explanation

#### Why can't layouts pass props to pages?

Layouts and pages are rendered as separate segments, and layouts are **not re-rendered** on navigation between their children. If a page relied on props from a layout, those props could be stale or unavailable during client navigation. Next.js therefore treats each segment as independent, and shared data is fetched where it is needed, with caching avoiding duplicate work.

#### Serialization rules for Server → Client props

| Allowed | Not allowed |
|---|---|
| string, number, bigint, boolean, null, undefined | Regular functions (except Server Actions) |
| Plain objects, arrays, Map, Set, Date, typed arrays | Class instances (e.g. ORM entities with methods) |
| Promises (resolved via `use()`) | Symbols (except global registered ones) |
| JSX / Server Component elements (as `children`) | DOM nodes, streams of non-serializable data |
| Server Actions (`'use server'` functions) | Circular structures that aren't supported |

### 3. Practical Example

**Technique 2 — `React.cache` instead of prop drilling:**

```ts
// lib/data/user.ts
import 'server-only';
import { cache } from 'react';
import { cookies } from 'next/headers';
import { db } from '@/lib/db';

export const getCurrentUser = cache(async () => {
  const sessionId = (await cookies()).get('session')?.value;
  if (!sessionId) return null;
  return db.user.findFirst({
    where: { sessions: { some: { id: sessionId } } },
    select: { id: true, name: true, avatarUrl: true, plan: true },
  });
});
```

```tsx
// app/(app)/layout.tsx
import { getCurrentUser } from '@/lib/data/user';
import { UserMenu } from '@/components/user-menu';

export default async function AppLayout({ children }: { children: React.ReactNode }) {
  const user = await getCurrentUser(); // query #1 (executes)
  return (
    <>
      <header>{user && <UserMenu name={user.name} avatarUrl={user.avatarUrl} />}</header>
      {children}
    </>
  );
}
```

```tsx
// app/(app)/billing/page.tsx
import { getCurrentUser } from '@/lib/data/user';
import { redirect } from 'next/navigation';

export default async function BillingPage() {
  const user = await getCurrentUser(); // same request → cached result, no 2nd query
  if (!user) redirect('/login');
  return <h1>Your plan: {user.plan}</h1>;
}
```

**Technique 1 + 4 — Props into a Client Context provider:**

```tsx
// components/cart-provider.tsx
'use client';

import { createContext, useContext, useState } from 'react';

type CartItem = { productId: string; qty: number };
type CartContextValue = { items: CartItem[]; add: (id: string) => void };

const CartContext = createContext<CartContextValue | null>(null);

export function CartProvider({
  initialItems,
  children,
}: {
  initialItems: CartItem[];
  children: React.ReactNode;
}) {
  const [items, setItems] = useState(initialItems);
  const add = (productId: string) =>
    setItems((prev) => {
      const found = prev.find((i) => i.productId === productId);
      return found
        ? prev.map((i) => (i.productId === productId ? { ...i, qty: i.qty + 1 } : i))
        : [...prev, { productId, qty: 1 }];
    });

  return <CartContext.Provider value={{ items, add }}>{children}</CartContext.Provider>;
}

export function useCart() {
  const ctx = useContext(CartContext);
  if (!ctx) throw new Error('useCart must be used inside <CartProvider>');
  return ctx;
}
```

```tsx
// app/(shop)/layout.tsx (Server Component)
import { CartProvider } from '@/components/cart-provider';
import { getCart } from '@/lib/data/cart';

export default async function ShopLayout({ children }: { children: React.ReactNode }) {
  const cart = await getCart(); // fetched on the server
  return <CartProvider initialItems={cart.items}>{children}</CartProvider>;
}
```

### 4. Code Explanation

- **`cache()` from React**: Memoizes the function's result for the duration of a single server request. The layout and page both call `getCurrentUser()`, but the database is queried once. The cache is **per request**, so users never see each other's data.
- **`select`**: Returns only non-sensitive fields. That matters because `name` and `avatarUrl` are passed to a Client Component and end up in the HTML payload.
- **`CartProvider`**: A Client Component (Context requires client React). It receives server-fetched `initialItems` as a **serializable** prop.
- **`children` passing through a Client Component**: The `{children}` given to `CartProvider` can still be **Server Components**. They are rendered on the server and passed as already-rendered output. Wrapping in a client provider does **not** turn the whole app into client code.
- **`useCart` guard**: Throws a clear error if used outside the provider.

### 5. Visual Explanation

```mermaid
flowchart TD
    subgraph Request["One server request"]
        L["Layout calls getCurrentUser"] --> C{"React.cache"}
        P["Page calls getCurrentUser"] --> C
        M["generateMetadata calls getCurrentUser"] --> C
        C -->|"first call only"| DB[("Database")]
    end

    L -->|"serializable props"| Prov["CartProvider - Client"]
    Prov --> Kids["children: Server Components rendered on server"]
    Kids --> Btn["AddToCart button - Client, useCart"]
```

**Explanation:** Several segments ask for the same data, but `React.cache` makes them share one database call per request. Server data enters the client world through props on a Client provider, and the Server Components passed as its `children` stay server-rendered.

### 6. Best Practices

- Prefer **"fetch where you need it"** with memoization over deep prop drilling.
- Wrap DB/ORM data functions in `React.cache`; `fetch` GET calls are memoized automatically.
- Pass **minimal, serializable** data into Client Components. Use DTOs, not raw database rows.
- Place Context providers as **deep** as possible, not around the whole `<html>`, unless they're needed globally.
- For server-state shared across many Client Components, consider TanStack Query with server prefetching (covered in the advanced section).

### 7. Common Mistakes

- Trying to pass props from a layout to `children`, or using `React.cloneElement` on it.
- Passing class instances or functions to Client Components, which causes serialization errors.
- Using a module-level variable (`let cachedUser`) as a cache. It is **shared across all users' requests** on the server, which is a serious data leak.
- Putting every provider in the root layout "just in case."

### 8. Interview Tip

Explain **why** layouts can't pass props to pages (independent segments and partial rendering), then present `React.cache`/fetch memoization as the idiomatic replacement. Warning about module-level caches leaking data between users is a strong senior signal.

## Key Takeaways

- Pass serializable props from Server to Client Components.
- Layouts can't pass props to pages; fetch in both and rely on memoization.
- `React.cache` deduplicates non-fetch data functions per request.
- Client Context providers can receive server data and still wrap Server Component children.

## References

- [Next.js Docs: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React: cache](https://react.dev/reference/react/cache)
- [React: 'use client' serializable types](https://react.dev/reference/rsc/use-client#serializable-types)
