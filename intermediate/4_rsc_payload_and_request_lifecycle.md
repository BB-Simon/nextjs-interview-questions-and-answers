# Question 4: What Is the RSC Payload, and What Happens When a User Requests a Page vs Navigates Between Routes?

## Interview Question

What is the React Server Component Payload? Walk me through what happens when a user first requests a Next.js page, and what is different during client-side navigation.

## Answer

### 1. Short Answer

The **RSC Payload** is a compact, streamable, serialized representation of the rendered Server Component tree. It contains:

- the rendered output of Server Components (elements and text),
- **references** to Client Components (which JS module and export to load) plus their serialized props,
- placeholders for Suspense boundaries that will be filled in later in the stream.

On the **initial request**, the server sends **HTML** (for an instant paint) **plus the RSC Payload** (inlined in `<script>` tags) so React can hydrate. During **client-side navigation**, the browser requests **only the RSC Payload** for the changed route segments, with no HTML and no full reload, and React merges it into the existing tree, preserving shared layouts and client state.

### 2. Detailed Explanation

#### Why not just send HTML?

HTML is good for the first paint but is a poor format for **updating** an existing React tree: React would lose state and can't tell where Client Components are. The RSC Payload is designed for React: it describes the tree in React's own terms, so React can **reconcile** it with what's on screen.

#### What the payload looks like (simplified)

It's a line-based format (internally called **"Flight"**), where each row has an ID and a value:

```text
1:I["(app-pages-browser)/./app/like-button.tsx",["chunks/like-button.js"],"LikeButton"]
0:["$","article",null,{"children":[["$","h1",null,{"children":"Hello RSC"}],["$","$L1",null,{"postId":"42","initialCount":7}]]}]
```

- Row `1` is an **import** (`I`): a client reference to the `LikeButton` export and the chunk that contains it.
- Row `0` is the tree: an `<article>` with an `<h1>`, and a **lazy reference** `$L1` to the Client Component with its props.

You don't need to memorize the format. Understand that it carries **rendered server output + client component references + props**. (The format is an internal implementation detail and changes between React versions.)

### 3. What Happens on the Initial Request?

```mermaid
sequenceDiagram
    participant B as Browser
    participant CDN as CDN
    participant P as proxy.ts
    participant R as App Router
    participant RSC as RSC Renderer
    participant HTML as HTML Renderer

    B->>CDN: GET /blog/hello
    alt Static page cached at CDN
        CDN-->>B: Cached HTML
    else Miss or dynamic
        CDN->>P: Forward request
        P->>R: Continue, or redirect or rewrite
        R->>R: Match segments: root layout, blog layout, slug page
        R->>RSC: Render Server Component tree
        RSC->>RSC: Fetch data, render, emit RSC Payload stream
        RSC->>HTML: Payload + Client Components
        HTML-->>B: Stream HTML shell, then Suspense chunks
        HTML-->>B: Inline RSC Payload in script tags
    end
    B->>B: Paint HTML, load client JS chunks
    B->>B: Hydrate Client Components using RSC Payload
```

**Step by step:**

1. **CDN / cache**: Static routes may be served directly from a CDN or the Full Route Cache.
2. **`proxy.ts`** (middleware before v16) runs first for redirects, rewrites, and headers.
3. **Routing**: The App Router matches the URL to segments and collects layouts, pages, and loading/error boundaries.
4. **RSC render**: Server Components execute (fetching data) and produce the RSC Payload as a **stream**.
5. **HTML render**: React DOM server consumes the payload and pre-renders Client Components to HTML, streaming the shell first and Suspense chunks as they resolve.
6. **Browser**: Paints HTML immediately, downloads the JS chunks referenced in the payload, and **hydrates** the Client Components.

### 4. What Happens During Client-Side Navigation?

```mermaid
sequenceDiagram
    participant U as User
    participant RC as Router Cache
    participant S as Next.js Server
    participant React as React in Browser

    U->>React: Click Link to /blog/other-post
    React->>RC: Prefetched segments available?
    alt Prefetched and fresh
        RC-->>React: Payload for changed segments
    else Not available
        React->>S: GET /blog/other-post with RSC header
        S->>S: Render only segments below the shared layout
        S-->>React: RSC Payload stream, no HTML
    end
    React->>React: Reconcile new segments into existing tree in a transition
    React->>U: Update URL, layouts and client state preserved
```

**Key differences:**

| | Initial request | Client navigation |
|---|---|---|
| Response format | HTML + inlined RSC Payload | **RSC Payload only** (`RSC: 1` request header) |
| What is rendered on server | All segments | Only segments that changed (shared layouts skipped) |
| Hydration | Yes | No, React reconciles into the live tree |
| Client state | Created fresh | Preserved in shared layouts |
| Caching | CDN / Full Route Cache | Client Router Cache + prefetching |
| Page reload | Full document | None (SPA-like) |

### 5. Practical Example — Observing It Yourself

1. Run `next build && next start`.
2. Open DevTools → Network, and load `/blog/hello`: you'll see a **document** request returning HTML with `self.__next_f.push(...)` script tags (the inlined payload).
3. Click a `<Link>` to `/blog/other-post`: you'll see a **fetch** request with the `RSC: 1` header (and an `_rsc=...` query param for cache busting) returning `text/x-component`.

```tsx
// app/blog/layout.tsx — shared, NOT re-rendered when moving between posts
export default function BlogLayout({ children }: { children: React.ReactNode }) {
  console.log('BlogLayout rendered'); // appears on initial load, not on post→post navigation
  return (
    <div className="mx-auto max-w-3xl">
      <aside>Blog navigation</aside>
      {children}
    </div>
  );
}
```

### 6. Code Explanation

- The `console.log` runs on the server. It prints for the first request but **not** when navigating between `/blog/a` and `/blog/b`, because the router only requests the changed segment (the page). This is **partial rendering**.
- If you call `router.refresh()`, Next.js re-requests the payload for the current route from the root, and layouts re-render on the server too, while client state is still preserved.

### 7. Why the Payload Matters for Performance

- **Smaller navigations**: Only changed segments are transferred.
- **Streaming**: Payload rows arrive as Suspense boundaries resolve.
- **No duplicate client code**: Server Component code never ships, only its output.
- **Payload size is a cost**: Every prop passed to a Client Component is serialized into the payload, and on first load it is effectively sent twice (in HTML and in the inlined payload). Large props can significantly increase page weight.

### 8. Best Practices

- Pass minimal props to Client Components (IDs and small DTOs, not full records).
- Keep shared UI in layouts so navigations transfer less.
- Add `loading.tsx` to dynamic routes so prefetching can include an instant fallback.
- Use the Network panel to inspect RSC requests when debugging navigation.

### 9. Common Mistakes

- Thinking navigation fetches HTML. It fetches the RSC Payload.
- Assuming layouts re-run data fetching on every navigation.
- Serializing huge arrays into Client Components and wondering why HTML is large.
- Believing the RSC Payload is "JSON." It's a React-specific streaming format.

### 10. Interview Tip

Draw the two flows and highlight one sentence: **"First load = HTML + payload, then hydrate. Navigation = payload only for changed segments, then reconcile."** Mentioning the `RSC: 1` header or partial rendering shows hands-on knowledge.

## Key Takeaways

- The RSC Payload is a streamable serialization of Server Component output plus client references and props.
- First load sends HTML for paint and the payload for hydration.
- Client navigation fetches only the payload for changed segments and preserves layouts and state.
- Payload size grows with props passed to Client Components.

## References

- [Next.js Docs: Server and Client Components — How they work](https://nextjs.org/docs/app/getting-started/server-and-client-components#how-do-server-and-client-components-work-in-nextjs)
- [Next.js Docs: Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [React: Server Components](https://react.dev/reference/rsc/server-components)
