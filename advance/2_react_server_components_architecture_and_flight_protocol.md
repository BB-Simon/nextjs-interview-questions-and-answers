# Question 2: How Does the React Server Components Architecture and the Flight Protocol Work?

## Interview Question

Explain the React Server Components architecture in depth. How are client references created by the bundler, how is the RSC Payload (Flight) generated and consumed, what can be serialized, and how do Server Components and Client Components cooperate at runtime?

## Answer

### 1. Short Answer

RSC splits an application into **two module graphs** resolved under different conditions: the **server graph** (`react-server` condition) and the **client graph**. At build time, the bundler replaces each `'use client'` module, as seen from the server graph, with a **client reference proxy** (module ID + export name + chunk list) and records it in a **client manifest**. Each `'use server'` function, as seen from the client graph, is replaced with a **server reference** (action ID) recorded in a **server manifest**.

At runtime, React's **Flight serializer** (`react-server-dom-*`) walks the Server Component tree, **executes** Server Components (awaiting async ones), and emits a **streamed, row-based payload**: elements, text, client references, serialized props, promises/Suspense placeholders, and server references. The **Flight client** in the browser (and in the SSR renderer) parses these rows, resolves client references to real modules by loading their chunks, and reconstructs a React element tree. Rows can arrive **out of order**, which is what enables streaming.

### 2. Detailed Explanation

#### 2.1 Build time: module graph split

```mermaid
flowchart LR
    subgraph Source["Source modules"]
        P["page.tsx - server"]
        C["counter.tsx - use client"]
        A["actions.ts - use server"]
    end

    subgraph ServerBundle["Server bundle - react-server condition"]
        P2["page.tsx compiled"]
        CRef["Client reference proxy for counter.tsx: id + export + chunks"]
        A2["actions.ts real implementation + registered action IDs"]
    end

    subgraph ClientBundle["Client bundle"]
        C2["counter.tsx real implementation chunk"]
        ARef["Server reference stub: callServer with action ID"]
    end

    Manifests["client-reference-manifest + server-reference-manifest"]

    P --> P2
    P2 --> CRef
    C --> C2
    A --> A2
    C -->|"imports action"| ARef
    CRef --> Manifests
    ARef --> Manifests
```

**Explanation:** The server never runs `counter.tsx`'s code as a server component. It holds a proxy object that knows where to find it in the client bundle. The client never sees the action's body; it holds a stub that POSTs the action ID. The manifests map IDs to chunks and implementations.

#### 2.2 Runtime: Flight serialization

When React renders `<Page />` on the server:

- **Host elements** (`<div>`, `<h1>`) are serialized as `["$","div",key,props]`.
- **Server Components** are **called** and their output is serialized recursively, so they never appear in the payload as components.
- **Client Components** become a **module reference row** (`I` row) plus an element referring to it lazily (`$L<id>`), with **serialized props**.
- **Async values / Suspense**: If a Server Component is still pending, the serializer emits a placeholder that references a future row and keeps going. When the promise resolves, the row is written later in the stream.
- **Server Actions** passed as props become server references (`$F` / `$h` style tags) that the client turns into callable stubs.

A simplified stream (format is internal and changes across React versions):

```text
1:I["app/counter.tsx",["static/chunks/counter-abc.js"],"Counter"]
2:"$Sreact.suspense"
0:["$","main",null,{"children":[["$","h1",null,{"children":"Dashboard"}],["$","$L1",null,{"initial":5}],["$","$2",null,{"fallback":"Loading…","children":"$L3"}]]}]
3:["$","ul",null,{"children":[["$","li","a",{"children":"Order A"}]]}]
```

Row `3` (the resolved async content inside the Suspense boundary) arrives **after** row `0`, possibly seconds later. The client patches it in when it arrives.

#### 2.3 Serializable types across the boundary

| Supported (props from Server → Client) | Not supported |
|---|---|
| Primitives, `bigint`, `undefined` | Functions (except Server Actions) |
| Plain objects, arrays, `Map`, `Set`, `Date` | Class instances (custom prototypes) |
| `TypedArray`, `ArrayBuffer`, `FormData` | Symbols not in the global registry |
| Promises (consumed with `use()`) | Non-serializable resources (sockets, DB handles) |
| React elements / JSX (including Server Component output) | Closures over server state (except actions, whose closures are encrypted) |
| Server Function references | |
| `ReadableStream`, async iterables (React 19) | |

### 3. Runtime Cooperation

```mermaid
sequenceDiagram
    participant RS as RSC renderer, server graph
    participant FS as Flight stream
    participant SSR as SSR renderer, client graph on server
    participant FC as Flight client in browser
    participant DOM as Browser DOM

    RS->>RS: Execute Server Components, await data
    RS->>FS: Emit rows: elements, client refs, placeholders
    FS->>SSR: Consume stream on the server
    SSR->>SSR: Resolve client refs via manifest, execute Client Components
    SSR->>DOM: Stream HTML
    FS->>FC: Same rows inlined into HTML script tags
    FC->>FC: Parse rows, load client chunks for references
    FC->>DOM: hydrateRoot with reconstructed tree
    Note over FC,DOM: On navigation, FC consumes a fresh Flight stream and React reconciles it
```

**Explanation:** The same Flight stream is consumed twice: once on the server, to produce HTML, and once in the browser, to produce the live React tree. The client graph exists in both places, so Client Components can run in SSR and in the browser.

### 4. Practical Example — Promises, Actions, and References Across the Boundary

```tsx
// app/dashboard/page.tsx — Server Component
import { Suspense } from 'react';
import { getStats, getActivity } from '@/lib/dal/dashboard';
import { ActivityFeed } from './activity-feed';
import { markAllRead } from './actions';

export default async function DashboardPage() {
  const stats = await getStats();          // awaited: part of the first rows
  const activityPromise = getActivity();   // not awaited: serialized as a promise

  return (
    <main>
      <h1>Revenue: {stats.revenueFormatted}</h1>
      <Suspense fallback={<p>Loading activity…</p>}>
        {/* promise + server reference passed as props */}
        <ActivityFeed activityPromise={activityPromise} onMarkAllRead={markAllRead} />
      </Suspense>
    </main>
  );
}
```

```tsx
// app/dashboard/activity-feed.tsx
'use client';

import { use, useTransition } from 'react';

type Activity = { id: string; text: string; read: boolean };

export function ActivityFeed({
  activityPromise,
  onMarkAllRead,
}: {
  activityPromise: Promise<Activity[]>;
  onMarkAllRead: () => Promise<void>;
}) {
  const activity = use(activityPromise);
  const [pending, start] = useTransition();

  return (
    <section>
      <button disabled={pending} onClick={() => start(() => onMarkAllRead())}>
        Mark all read
      </button>
      <ul>{activity.map((a) => <li key={a.id}>{a.text}</li>)}</ul>
    </section>
  );
}
```

```ts
// app/dashboard/actions.ts
'use server';
import { refresh } from 'next/cache';
import { verifySession } from '@/lib/auth/dal';
import { markActivityRead } from '@/lib/services/activity';

export async function markAllRead() {
  const { userId } = await verifySession();
  await markActivityRead(userId);
  refresh(); // Next.js 16: refresh uncached UI in the same response
}
```

### 5. Code Explanation

- **`stats`** is awaited, so it's included in the earliest rows and the heading appears in the shell.
- **`activityPromise`** is **serialized as a promise reference**. Flight streams its resolved value later in the same response. The client's `use()` suspends until that row arrives.
- **`onMarkAllRead={markAllRead}`**: A function prop is normally illegal, but a **server reference** is serializable. The client receives a stub that calls the server by action ID.
- **`refresh()`** inside the action re-renders the route's dynamic data, and the action response contains a new Flight stream that React reconciles.

### 6. Architectural Consequences

- **Security**: Anything in props is visible in the page source. Use **DTOs**; consider React's **taint APIs** (`experimental_taintObjectReference`, `experimental_taintUniqueValue`, behind `experimental.taint`) to prevent specific objects or secrets from being passed to the client.
- **Performance**: Payload size is proportional to the rendered output **plus** client props. Rendering a 10,000-row table in Server Components ships 10,000 rows of markup. Paginate or virtualize.
- **Caching**: Because Flight output is deterministic data, Next.js can cache it (Full Route Cache, Router Cache, `'use cache'` on components).
- **Ordering**: Out-of-order rows plus Suspense allow streaming without blocking on the slowest data.

### 7. Best Practices

- Pass promises to Client Components (`use()`) to start fetching early without blocking the shell.
- Keep client props small and serializable; shape data at the server boundary.
- Enable taint protection for sensitive objects in security-critical apps.
- Don't depend on the wire format; it's an internal React implementation detail.

### 8. Common Mistakes

- Equating the payload with JSON APIs and trying to consume it from non-React clients.
- Passing class instances (ORM models, `Decimal`) as props.
- Assuming that because a Server Component "isn't shipped," its **output** is free. Output is shipped as payload.

### 9. Interview Tip

Structure your answer as **build time** (graph split, references, manifests) and **runtime** (serialization rows, out-of-order streaming, dual consumption by SSR and the browser). Mentioning promises and server references as serializable props shows deep understanding.

## Key Takeaways

- The bundler splits code into server and client graphs connected by client and server references.
- Flight serializes executed Server Component output, client references, props, promises, and actions as streamed rows.
- The same stream feeds SSR (HTML) and the browser (live tree).
- Payload contents are public; shape and minimize them.

## References

- [React: Server Components](https://react.dev/reference/rsc/server-components)
- [React: 'use client' (serializable types)](https://react.dev/reference/rsc/use-client#serializable-types)
- [React: 'use server'](https://react.dev/reference/rsc/use-server)
- [React: experimental_taintObjectReference](https://react.dev/reference/react/experimental_taintObjectReference)
- [Next.js Docs: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
