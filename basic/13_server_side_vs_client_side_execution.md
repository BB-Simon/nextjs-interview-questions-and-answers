# Question 13: What Is the Difference Between Server-Side and Client-Side Execution in Next.js?

## Interview Question

In a Next.js App Router project, how do you know whether a piece of code runs on the server or in the browser? What can each environment do?

## Answer

### 1. Short Answer

In the App Router, **every component is a Server Component by default**. It runs only on the server (at build time or per request) and its code never reaches the browser. Adding the **`'use client'`** directive at the top of a file marks it, and everything it imports, as client code. Client Components are **pre-rendered on the server for the initial HTML** and then **hydrated and executed in the browser**. Server-only code can access databases, the file system, and secrets. Client code can use state, effects, event handlers, and browser APIs.

### 2. Detailed Explanation

| Code location | Runs on server? | Runs in browser? |
|---|---|---|
| Server Component (default) | Yes | **No** |
| Client Component (`'use client'`) | Yes, to produce the initial HTML | **Yes**, hydration and every re-render after that |
| `useEffect` / event handlers | No | Yes |
| Server Action (`'use server'`) | Yes | No (the browser calls it over HTTP) |
| Route Handler (`route.ts`) | Yes | No |
| `proxy.ts` (middleware) | Yes, before routing | No |
| `generateMetadata`, `generateStaticParams` | Yes | No |

**What each environment can do:**

| Capability | Server | Client |
|---|---|---|
| Read databases, file system | Yes | No |
| Use secret env vars (`DATABASE_URL`) | Yes | No (only `NEXT_PUBLIC_*` reach the client) |
| Read cookies/headers of the request | Yes (`cookies()`, `headers()`) | Limited (`document.cookie`, except HttpOnly cookies) |
| `useState`, `useEffect`, `useReducer` | No | Yes |
| `onClick`, `onChange` | No | Yes |
| `window`, `localStorage`, `navigator` | No | Yes |
| Context providers/consumers | No (cannot use `useContext`) | Yes |
| Async/await directly in component | Yes | No (use `use()` with a promise, or a data library) |

### 3. Why Does This Split Exist?

- **Security**: Sensitive logic and secrets stay on the server.
- **Performance**: Server code adds zero bytes to the JS bundle, and data fetching happens next to the data source.
- **Capability**: Some things are only possible in the browser (interactivity, device APIs), and some only on the server (database access).

### 4. How Does It Work?

The `'use client'` directive marks a **boundary** in the module graph:

- The bundler creates a **client bundle** that starts from every `'use client'` entry point and includes everything those files import.
- Server Components that render a Client Component don't include its code. They emit a **reference** ("render client module X here with these props"), which ends up in the RSC Payload.
- Props passed from server to client must be **serializable** (strings, numbers, plain objects, arrays, Dates, Maps, Sets, Promises, JSX, Server Actions). Regular functions and class instances can't cross the boundary.

To guarantee a module **never** ends up on the client, import the `server-only` package in it. The build fails if a Client Component imports that module. `client-only` does the reverse.

### 5. Practical Example

```ts
// lib/db/queries.ts — server-only data access
import 'server-only';
import { sql } from '@/lib/db'; // e.g. a postgres/drizzle client using DATABASE_URL

export async function getTopProducts(limit = 5) {
  return sql<{ id: string; name: string; likes: number }[]>`
    SELECT id, name, likes FROM products ORDER BY likes DESC LIMIT ${limit}
  `;
}
```

```tsx
// app/products/page.tsx — Server Component
import { getTopProducts } from '@/lib/db/queries';
import { LikeButton } from './like-button';

export default async function TopProductsPage() {
  const products = await getTopProducts();

  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>
          {p.name}
          {/* Server passes serializable props to a Client Component */}
          <LikeButton productId={p.id} initialLikes={p.likes} />
        </li>
      ))}
    </ul>
  );
}
```

```tsx
// app/products/like-button.tsx — Client Component
'use client';

import { useState } from 'react';

export function LikeButton({ productId, initialLikes }: { productId: string; initialLikes: number }) {
  const [likes, setLikes] = useState(initialLikes);

  return (
    <button
      onClick={() => setLikes((n) => n + 1)}
      aria-label={`Like product ${productId}`}
    >
      ♥ {likes}
    </button>
  );
}
```

### 6. Code Explanation

- **`import 'server-only'`**: Acts as a guard. If any Client Component accidentally imports `queries.ts`, the build fails instead of leaking database code or connection strings into the bundle.
- **`sql\`...\``**: A tagged template from a Postgres client. Values like `${limit}` are sent as **parameters**, not concatenated strings, which prevents SQL injection.
- **`TopProductsPage`**: `async` Server Component. It queries the database directly. Its code never ships to the browser.
- **`LikeButton`**: Needs `useState` and `onClick`, so it is a Client Component. It receives only serializable props (`string`, `number`).
- **Execution**: On request, the server runs the page and pre-renders `LikeButton` to HTML. In the browser, only `LikeButton`'s JS is downloaded and hydrated.
- (In a real app, the click would call a Server Action to persist the like. See the Server Actions questions.)

### 7. Visual Explanation — Server vs Client Components

```mermaid
flowchart TB
    subgraph Server["Server Environment"]
        Page["TopProductsPage - Server Component"]
        Query["getTopProducts - server-only"]
        DB[("PostgreSQL")]
        Page --> Query --> DB
    end

    subgraph Wire["Network"]
        Payload["HTML + RSC Payload, LikeButton referenced by module ID with props"]
    end

    subgraph Browser["Browser Environment"]
        LB["LikeButton - Client Component, hydrated"]
        State["useState + onClick"]
        LB --> State
    end

    Page --> Payload
    Payload --> LB
```

**Explanation:** The server owns data access and rendering of the static list. What travels over the network is HTML plus a description of the tree that includes a *reference* to the `LikeButton` module and its props. Only `LikeButton`'s code is executed and hydrated in the browser.

### 8. Best Practices

- Keep `'use client'` at the **leaves** of the tree (buttons, forms, interactive widgets).
- Protect server modules with `import 'server-only'`.
- Pass the minimum data needed to Client Components. Every prop is serialized into the page.
- Prefer server data fetching; use client fetching for interaction-driven or real-time data.

### 9. Common Mistakes

- Believing Client Components run **only** in the browser. They also run on the server for the initial HTML, so browser APIs must be used inside effects or handlers.
- Passing functions (for example `onSelect={() => ...}`) from a Server Component to a Client Component. Functions aren't serializable, unless they are Server Actions.
- Putting `'use client'` in a layout or page "to make things work," which pulls the whole subtree into the client bundle.
- Passing whole database rows (including sensitive columns) to Client Components. Everything passed is visible in the page source.

### 10. Interview Tip

Correct the common misconception up front: **"Client Components also render on the server for the initial HTML; `'use client'` means 'this code also ships to the browser.'"** That one sentence shows you understand the model better than most candidates.

## Key Takeaways

- Server Components are the default and run only on the server.
- `'use client'` creates a client boundary; those components are pre-rendered on the server *and* run in the browser.
- Props crossing the boundary must be serializable.
- Use `server-only` to prevent accidental leaks of server code.

## References

- [Next.js Docs: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React: 'use client'](https://react.dev/reference/rsc/use-client)
- [React: Server Components](https://react.dev/reference/rsc/server-components)
