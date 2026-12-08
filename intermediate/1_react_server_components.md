# Question 1: What Are React Server Components, and Why Did React Introduce Them?

## Interview Question

What are React Server Components (RSC)? What problems do they solve, why did the React team introduce them, and how does Next.js implement them?

## Answer

### 1. Short Answer

**React Server Components** are components that render **exclusively on the server**, at build time or per request. Their code is **never sent to the browser**. They can be `async`, read databases and file systems directly, and use secrets. Their output is serialized into the **RSC Payload**, a compact description of the rendered tree that the browser uses to build the UI. Client Components can be embedded inside it as "holes" filled in by browser-side React. RSC is a **React** architecture. **Next.js** implements it in the App Router by providing the bundler integration, routing, streaming server, and caching that RSC requires.

### 2. Detailed Explanation

Before RSC, every React component had to be shipped to the browser, even if it only rendered static markdown or a table of data. Server rendering (SSR) helped with first paint, but the **same code still had to be downloaded and hydrated**.

RSC introduces a **two-environment component model**:

| | Server Component | Client Component |
|---|---|---|
| Directive | None (default in App Router) | `'use client'` at the module top |
| Runs | Server only | Server (initial HTML) + browser |
| Shipped JS | **0 bytes** | Component + its imports |
| `async/await` in component | Yes | No (use `use()` / libraries) |
| State, effects, event handlers | No | Yes |
| Direct DB / FS / secrets | Yes | No |
| Re-renders | On new request or `router.refresh()` | On state/prop changes in browser |

**Key properties:**

1. **Zero-bundle-size dependencies**: A Server Component can use a 200 KB markdown parser or syntax highlighter, and the browser receives only the resulting HTML elements.
2. **Data fetching where data lives**: Components fetch their own data on the server, and network waterfalls stay inside the data center.
3. **Automatic code splitting**: Client Components referenced from Server Components are loaded as separate chunks only when rendered.
4. **Composability**: Server and Client Components interleave in one tree.

### 3. Why Did React Introduce Them?

The React team identified tensions that existing approaches couldn't solve together:

- **Good UX vs cheap maintenance vs performance**: Fetching data at the top (`getServerSideProps`) is fast but couples components to page-level loaders. Fetching in components (`useEffect`) is modular but creates client-side waterfalls.
- **Bundle growth**: Apps grew to megabytes of JS, much of it rendering non-interactive content.
- **Security boundaries**: Accessing backends required a separate API layer.

RSC lets **components own their data** (modularity) while **running next to the data** (performance) and **shipping no code for non-interactive UI** (bundle size).

### 4. How Does Next.js Implement Them?

1. **Bundler split**: Turbopack builds a **server module graph** and a **client module graph**. `'use client'` files are entry points into the client graph, and server files reference them through **client references** (module ID + export name).
2. **Render**: On a request (or at build time), React's server renderer (`react-server-dom-*`) executes the Server Component tree and produces the **RSC Payload** (the "Flight" format).
3. **HTML generation**: Next.js uses that payload together with the Client Components to render **HTML** via React DOM server, for fast first paint.
4. **Client**: The browser receives HTML plus the inlined RSC Payload, reconstructs the React tree, and hydrates the Client Components.
5. **Navigation**: Later navigations request **only the RSC Payload** for changed segments (no HTML), which React reconciles into the existing tree.

```mermaid
flowchart TB
    subgraph Server["Next.js Server"]
        SC["Server Components execute: async, DB access"]
        Flight["React serializer produces RSC Payload"]
        SSR["React DOM server renders HTML using payload + Client Components"]
        SC --> Flight --> SSR
    end

    subgraph Browser["Browser"]
        Paint["Paint HTML immediately"]
        Rebuild["React rebuilds tree from RSC Payload"]
        Hydrate["Hydrate Client Components only"]
        Paint --> Rebuild --> Hydrate
    end

    DB[("Database or APIs")] --> SC
    SSR -->|"HTML stream + inlined payload"| Paint
    Flight -.->|"on client navigation: payload only"| Rebuild
```

**Explanation:** Server Components run once on the server and turn into a serialized tree (the RSC Payload). For the first visit, Next.js also turns that tree into HTML. In the browser, React uses the payload to know what the server parts look like and where Client Components go, then hydrates only those. Subsequent navigations skip HTML and fetch just the payload.

### 5. Practical Example

```tsx
// app/blog/[slug]/page.tsx — Server Component
import { notFound } from 'next/navigation';
import { codeToHtml } from 'shiki';            // heavy highlighter, stays on the server
import { getPostBySlug } from '@/lib/posts';    // reads from DB/filesystem
import { LikeButton } from './like-button';     // Client Component
import { Comments } from './comments';          // Server Component

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPostBySlug(slug);
  if (!post) notFound();

  const highlighted = await codeToHtml(post.codeSample, { lang: 'ts', theme: 'github-dark' });

  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: highlighted }} />
      <LikeButton postId={post.id} initialCount={post.likes} />
      <Comments postId={post.id} />
    </article>
  );
}
```

```tsx
// app/blog/[slug]/comments.tsx — Server Component
import { db } from '@/lib/db';

export async function Comments({ postId }: { postId: string }) {
  const comments = await db.comment.findMany({
    where: { postId, approved: true },
    orderBy: { createdAt: 'desc' },
    take: 20,
    select: { id: true, author: true, body: true },
  });

  return (
    <section aria-labelledby="comments-heading">
      <h2 id="comments-heading">Comments ({comments.length})</h2>
      <ul>{comments.map((c) => <li key={c.id}><b>{c.author}</b>: {c.body}</li>)}</ul>
    </section>
  );
}
```

### 6. Code Explanation

- **`shiki`** is a large library. Because it runs in a Server Component, **none of it is downloaded by users**; only the generated HTML is.
- **`getPostBySlug`** and **`db.comment.findMany`** run on the server, so there is no API layer and no secrets on the client.
- **`Comments`** is an independent async Server Component that fetches its own data. That is modular design without client waterfalls.
- **`LikeButton`** is the only interactive piece; it is the only JS shipped for this page (plus framework runtime).
- **`dangerouslySetInnerHTML`** is safe here because Shiki generates the HTML from code, not from user-submitted HTML.

### 7. Limitations of Server Components

- No `useState`, `useEffect`, `useReducer`, `useContext`, or event handlers.
- No browser APIs (`window`, `localStorage`).
- Can't be imported **into** Client Component modules (but can be passed as `children`/props).
- Props passed to Client Components must be serializable.
- They re-render only on a new server request (navigation, `router.refresh()`, revalidation), not in response to client state.

### 8. Best Practices

- Keep components as Server Components by default; add `'use client'` at interactive leaves.
- Move heavy, non-interactive dependencies (markdown, date formatting, syntax highlighting) into Server Components.
- Use `import 'server-only'` in data-access modules.
- Use Suspense around slow Server Components to stream.

### 9. Common Mistakes

- Equating RSC with SSR. SSR produces HTML; RSC produces a serializable component tree. Next.js uses both, and RSC can also run at build time.
- Assuming Server Components re-render when client state changes.
- Passing large datasets into Client Components and inflating the payload.
- Using Server Components for UI that needs instant interactivity (filters with local state).

### 10. Interview Tip

Give a three-part answer: **what** (server-only components that send zero JS), **why** (bundle size, data locality, security, modular data fetching), and **how** (RSC Payload + client references + hydration of Client Components only). Explicitly distinguish RSC from SSR.

## Key Takeaways

- RSCs render only on the server and contribute no JavaScript to the client bundle.
- They can be async and access data sources directly and securely.
- Next.js implements RSC with bundler integration, the RSC Payload, streaming, and routing.
- RSC is not SSR; SSR turns a component tree into HTML, and RSC defines where components execute.

## References

- [React: Server Components](https://react.dev/reference/rsc/server-components)
- [Next.js Docs: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React Blog: React 19](https://react.dev/blog/2024/12/05/react-19)
