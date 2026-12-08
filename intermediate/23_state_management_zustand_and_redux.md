# Question 23: How Do You Manage Client State with Zustand or Redux in the Next.js App Router?

## Interview Question

How do you integrate Zustand or Redux Toolkit with the App Router? What is the difference between server state and client state, and what pitfalls arise with global stores during server rendering?

## Answer

### 1. Short Answer

First, separate **server state** (data owned by the backend: products, orders, users) from **client state** (UI-only data: open modals, selected tabs, wizard steps, theme, unsaved form drafts). In the App Router, **server state** belongs in Server Components (and TanStack Query for interactive cases), and the **URL** holds shareable state (filters, pagination). Global stores like **Zustand** or **Redux Toolkit** are for **complex, cross-component client state**.

The critical SSR pitfall: a store created at **module scope** is a **singleton on the server, shared across all requests and users**. Create the store **per request** (inside a Client Component provider, using `useRef` or `useState`), never as a global on the server, and don't read or write a store from Server Components.

### 2. Detailed Explanation

#### Where should each kind of state live?

| State | Best home |
|---|---|
| Data from DB/API for rendering | Server Components |
| Interactive server data (polling, infinite lists) | TanStack Query / SWR |
| Shareable UI state (filters, sort, page, tab) | URL search params |
| Local component UI state | `useState` / `useReducer` |
| Cross-component client state (cart drawer, multi-step wizard, editor state) | Zustand / Redux Toolkit / Context |
| Theme, locale | Cookie (readable by server) + context |
| Form state | React Hook Form / `useActionState` |

#### Why module-level stores are dangerous

```ts
// store.ts — WRONG for SSR
export const useCartStore = create(() => ({ items: [] as Item[] }));
```

On the server, this module is evaluated **once per server process**. If you hydrate it with user A's cart during SSR, user B's request on the same process may render user A's items. In the browser it's fine (one user per tab), but SSR makes it a cross-request data leak.

#### Rules for App Router stores (from the Redux and Zustand docs)

1. **No global stores**: create them per request via a provider.
2. **Server Components must not read or write the store**; they can't use hooks or context.
3. Initialize the store from server data **through props** into the provider.
4. Treat store data that came from the server as a **snapshot**. If the server data changes (after `router.refresh()`), re-sync deliberately.

### 3. Practical Example — Zustand with a Per-Request Store

```ts
// stores/cart-store.ts
import { createStore } from 'zustand/vanilla';

export type CartItem = { productId: string; name: string; qty: number; priceCents: number };

export type CartState = {
  items: CartItem[];
  isOpen: boolean;
};

export type CartActions = {
  add: (item: Omit<CartItem, 'qty'>) => void;
  remove: (productId: string) => void;
  toggle: () => void;
};

export type CartStore = CartState & CartActions;

export const createCartStore = (initState: CartState = { items: [], isOpen: false }) =>
  createStore<CartStore>()((set) => ({
    ...initState,
    add: (item) =>
      set((s) => {
        const existing = s.items.find((i) => i.productId === item.productId);
        return {
          items: existing
            ? s.items.map((i) => (i.productId === item.productId ? { ...i, qty: i.qty + 1 } : i))
            : [...s.items, { ...item, qty: 1 }],
        };
      }),
    remove: (productId) => set((s) => ({ items: s.items.filter((i) => i.productId !== productId) })),
    toggle: () => set((s) => ({ isOpen: !s.isOpen })),
  }));
```

```tsx
// providers/cart-store-provider.tsx
'use client';

import { createContext, useContext, useState, type ReactNode } from 'react';
import { useStore } from 'zustand';
import { createCartStore, type CartStore, type CartState } from '@/stores/cart-store';

type CartStoreApi = ReturnType<typeof createCartStore>;
const CartStoreContext = createContext<CartStoreApi | null>(null);

export function CartStoreProvider({ initialState, children }: { initialState: CartState; children: ReactNode }) {
  // Created once per provider instance (per request on the server, once per tab in the browser)
  const [store] = useState(() => createCartStore(initialState));
  return <CartStoreContext.Provider value={store}>{children}</CartStoreContext.Provider>;
}

export function useCartStore<T>(selector: (s: CartStore) => T): T {
  const store = useContext(CartStoreContext);
  if (!store) throw new Error('useCartStore must be used within CartStoreProvider');
  return useStore(store, selector);
}
```

```tsx
// app/(shop)/layout.tsx — Server Component
import { CartStoreProvider } from '@/providers/cart-store-provider';
import { getCartForCurrentUser } from '@/lib/dal/cart';

export default async function ShopLayout({ children }: { children: React.ReactNode }) {
  const cart = await getCartForCurrentUser(); // server state snapshot
  return (
    <CartStoreProvider initialState={{ items: cart.items, isOpen: false }}>
      {children}
    </CartStoreProvider>
  );
}
```

```tsx
// components/cart-button.tsx
'use client';

import { useCartStore } from '@/providers/cart-store-provider';

export function CartButton() {
  const count = useCartStore((s) => s.items.reduce((n, i) => n + i.qty, 0));
  const toggle = useCartStore((s) => s.toggle);
  return (
    <button onClick={toggle} aria-label={`Open cart, ${count} items`}>
      🛒 {count}
    </button>
  );
}
```

### 4. Redux Toolkit Equivalent (Key Parts)

```ts
// lib/redux/store.ts
import { configureStore } from '@reduxjs/toolkit';
import { cartSlice } from './cart-slice';

export const makeStore = () => configureStore({ reducer: { cart: cartSlice.reducer } });
export type AppStore = ReturnType<typeof makeStore>;
export type RootState = ReturnType<AppStore['getState']>;
export type AppDispatch = AppStore['dispatch'];
```

```tsx
// app/store-provider.tsx
'use client';

import { useRef } from 'react';
import { Provider } from 'react-redux';
import { makeStore, type AppStore } from '@/lib/redux/store';
import { cartSlice } from '@/lib/redux/cart-slice';

export function StoreProvider({ initialItems, children }: { initialItems: unknown[]; children: React.ReactNode }) {
  const storeRef = useRef<AppStore | null>(null);
  if (!storeRef.current) {
    storeRef.current = makeStore();                                   // per request/tab
    storeRef.current.dispatch(cartSlice.actions.hydrate(initialItems)); // initialize once
  }
  return <Provider store={storeRef.current}>{children}</Provider>;
}
```

### 5. Code Explanation

- **`createStore` from `zustand/vanilla`**: Creates a store **instance** via a factory, instead of a global hook. Each provider gets its own.
- **`useState(() => createCartStore(...))`**: The lazy initializer runs once per component instance, so the store persists across re-renders without being recreated.
- **`useStore(store, selector)`**: Subscribes to a slice of state. Components re-render only when the selected value changes (`count`, `toggle`).
- **Server layout → provider props**: Server data enters the client store as **initial state** only. The layout itself never touches the store.
- **Redux `useRef` pattern**: The same idea. `makeStore` per request and dispatch the initial hydration once.
- **Persisting changes**: Adding to the cart should also call a Server Action to persist server-side; the store gives instant UI.

### 6. Visual Explanation

```mermaid
flowchart LR
    subgraph Server["Server, per request"]
        L["ShopLayout fetches cart snapshot"]
        P1["CartStoreProvider creates store A for user A"]
        P2["CartStoreProvider creates store B for user B"]
    end
    subgraph BrowserA["User A browser"]
        SA["Store A rehydrated on client, mutated by UI"]
    end
    L --> P1 --> SA
    L --> P2
    Bad["Module-level singleton store"] -.->|"shared across users, data leak"| P1
    Bad -.-> P2
```

**Explanation:** Each request gets its own store instance created inside the provider, so user A's data never appears in user B's response. A module-level singleton (dashed) would be shared by every request handled by that server process.

### 7. Best Practices

- Start with **Server Components + URL state + local state**; add a global store only when needed.
- Keep server state in Server Components or TanStack Query, not duplicated in Zustand/Redux.
- Use selectors to minimize re-renders.
- Place providers as low in the tree as possible.
- Persist important state (cart) on the server; use `persist` middleware (localStorage) only for non-sensitive UI preferences, and handle hydration mismatches.

### 8. Common Mistakes

- Module-level `create()` stores hydrated with per-user data during SSR.
- Fetching data in `useEffect` to fill Redux when a Server Component could render it.
- Copying server data into a store and never re-syncing after mutations.
- Wrapping the whole `<html>` in a Redux provider "for convenience."
- Reading the store in Server Components (impossible; it needs hooks and context).

### 9. Interview Tip

Lead with the **server state vs client state** distinction, then state the **"no global store on the server"** rule and why (cross-request leaks). Showing the per-request provider pattern demonstrates you've used these libraries correctly in the App Router.

## Key Takeaways

- Separate server state (Server Components / TanStack Query), URL state, and client state (Zustand/Redux).
- Create stores per request inside a Client Component provider, never at module scope.
- Server Components can't access stores; pass initial data via props.
- Use global stores only for genuinely shared, complex client state.

## References

- [Zustand: Setup with Next.js](https://zustand.docs.pmnd.rs/guides/nextjs)
- [Redux Toolkit: Usage with Next.js](https://redux.js.org/usage/nextjs)
- [Next.js Docs: Context providers](https://nextjs.org/docs/app/getting-started/server-and-client-components#context-providers)
