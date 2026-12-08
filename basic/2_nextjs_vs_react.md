# Question 2: Next.js vs React — What Is the Difference?

## Interview Question

What is the difference between React and Next.js? When would you choose plain React over Next.js?

## Answer

### 1. Short Answer

**React** is a JavaScript **library** for building user interfaces with components. **Next.js** is a **framework built on top of React** that adds routing, server rendering, data fetching, caching, API endpoints, and build optimizations. You always write React when you use Next.js. Next.js decides *where* and *when* your React components render and supplies the infrastructure around them.

### 2. Detailed Explanation

Think of React as an engine and Next.js as a complete car. The engine is essential, but you also need wheels, steering, brakes, and a dashboard.

| Concern | Plain React (e.g., Vite SPA) | Next.js (App Router) |
|---|---|---|
| Routing | Add a library (React Router, TanStack Router) | Built-in, file-system based |
| Rendering | Client-side by default | Server Components, static and dynamic rendering, streaming |
| Data fetching | `useEffect`, TanStack Query, SWR in the browser | `async` Server Components, `fetch` with caching, plus client libraries |
| Backend code | Separate server (Express, NestJS, etc.) | Server Actions and Route Handlers in the same project |
| SEO | Weak without extra SSR setup | HTML is rendered on the server out of the box |
| Code splitting | Manual (`React.lazy`) | Automatic per route, plus `next/dynamic` |
| Images and fonts | Manual optimization | `next/image`, `next/font` |
| Deployment | Static files on any host or CDN | Node.js server, serverless, static export, or Docker |

React **defines** features like Server Components, Suspense, and Server Functions (`'use server'`), but a framework must **implement** the bundling, routing, and server infrastructure needed to use them. Next.js is the most widely used implementation.

### 3. Why Do We Need Next.js on Top of React?

React's own documentation recommends starting new apps with a framework. The reasons:

- **Performance**: Server rendering and streaming give users meaningful content sooner.
- **SEO**: Search engines receive complete HTML.
- **Less glue code**: No need to choose and integrate a router, SSR server, and bundler.
- **Full-stack in one codebase**: Mutations, APIs, and UI live together with end-to-end TypeScript types.
- **Security**: Server-only code (DB queries, secret keys) never reaches the browser.

### 4. How Does It Work?

In a plain React SPA:

1. The server returns `index.html` with an empty `<div id="root">`.
2. The browser downloads the whole JS bundle.
3. React renders everything in the browser and starts fetching data.

In Next.js:

1. The server runs Server Components, fetches data, and produces HTML plus an RSC Payload.
2. The browser shows the HTML immediately.
3. React hydrates only the Client Components so they become interactive.
4. Later navigations fetch only the RSC Payload for changed segments.

### 5. Practical Example

The same "user profile" feature in both approaches.

**Plain React (client-side fetching):**

```tsx
// src/pages/Profile.tsx (Vite + React Router)
import { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';

type User = { id: string; name: string; email: string };

export function Profile() {
  const { id } = useParams();
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetch(`/api/users/${id}`)
      .then((r) => (r.ok ? r.json() : Promise.reject(r.statusText)))
      .then(setUser)
      .catch((e) => setError(String(e)));
  }, [id]);

  if (error) return <p>Error: {error}</p>;
  if (!user) return <p>Loading…</p>;
  return <h1>{user.name}</h1>;
}
```

**Next.js (Server Component):**

```tsx
// app/users/[id]/page.tsx
import { notFound } from 'next/navigation';
import { db } from '@/lib/db'; // server-only database client

export default async function ProfilePage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const user = await db.user.findUnique({ where: { id } });

  if (!user) notFound(); // renders app/users/[id]/not-found.tsx or the root one

  return <h1>{user.name}</h1>;
}
```

### 6. Code Explanation

- **React version**: Requires state for data, loading, and errors. The request is made from the browser **after** JavaScript loads, and it needs a separate `/api/users/:id` backend.
- **Next.js version**:
  - `app/users/[id]/page.tsx` defines a dynamic route; `[id]` captures the URL segment.
  - `params` is a **Promise** in Next.js 15+ (it was a plain object in 14), so you `await` it.
  - The component queries the database **directly**. That is safe because Server Components never run in the browser.
  - `notFound()` throws a special error that renders the not-found UI with a 404 status.
  - Loading UI can be added with a `loading.tsx` file instead of manual state.

### 7. Visual Explanation

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant API as API or Database

    Note over B,API: Plain React SPA
    B->>S: GET /users/42
    S-->>B: Empty index.html + JS bundle
    B->>B: Download and execute JS
    B->>API: fetch user data
    API-->>B: JSON
    B->>B: Render UI

    Note over B,API: Next.js Server Component
    B->>S: GET /users/42
    S->>API: Query user, server to DB
    API-->>S: User row
    S-->>B: Complete HTML + RSC Payload
    B->>B: Display immediately, hydrate client parts
```

**Explanation:** In the SPA, the browser makes two sequential network trips before showing content. In Next.js, the server does the data work close to the database and sends ready-to-display HTML, which removes a round trip from the user's device.

### 8. When to Choose Plain React

Plain React (Vite) can be a better fit when:

- Building a **purely client-side app behind a login** where SEO doesn't matter (for example an internal dashboard) and you already have a separate backend.
- The app must be hosted as **static files only** with no server. Next.js can also do this with `output: 'export'`, but it loses server features.
- Embedding widgets into other sites, building browser extensions, or using React Native.
- The team wants complete control over every architectural decision.

### 9. Common Mistakes

- Saying "Next.js replaces React." It doesn't; it uses React.
- Thinking Next.js is only for SEO. Its performance and full-stack features matter even for apps behind a login.
- Porting SPA habits (fetching everything in `useEffect`) into Next.js.
- Assuming React Server Components are a Next.js invention. They are a React feature that Next.js implements.

### 10. Interview Tip

Use a crisp contrast: **"React handles the view layer; Next.js handles routing, rendering location, data, and optimization."** Then give a balanced view by naming a case where plain React is enough. Interviewers value nuance over hype.

## Key Takeaways

- React is a UI library; Next.js is a full-stack React framework.
- Next.js adds routing, server rendering, data fetching, caching, and APIs.
- React specifies Server Components; Next.js implements them.
- Plain React remains valid for client-only apps without SEO or server requirements.

## References

- [React: Creating a React App](https://react.dev/learn/creating-a-react-app)
- [Next.js Docs: Getting Started](https://nextjs.org/docs/app/getting-started)
- [React: Server Components](https://react.dev/reference/rsc/server-components)
