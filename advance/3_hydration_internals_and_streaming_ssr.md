# Question 3: How Do Streaming SSR, Suspense, and Hydration Work Internally?

## Interview Question

Explain how streaming SSR works in React 18/19 and Next.js at the HTTP and DOM level. How does Suspense integrate with streaming, how does selective hydration prioritize work, and how does hydration differ from consuming the RSC Payload?

## Answer

### 1. Short Answer

**Streaming SSR** uses React's streaming server renderer (`renderToReadableStream` / `renderToPipeableStream`) to send HTML over a **chunked HTTP response**. React renders until it hits a **Suspense boundary** whose content isn't ready, emits the boundary's **fallback** with a marker comment, continues with the rest of the tree, and **flushes the shell**. When pending content resolves, React writes it in a hidden `<div>`, followed by an **inline script** (`$RC`) that moves it into place and removes the fallback.

**Hydration** then happens **selectively**: each Suspense boundary is an independent hydration unit. React hydrates boundaries as their code and data arrive, prioritizes boundaries the user interacts with, and **replays** discrete events that occurred before hydration.

**Hydration vs RSC Payload:** hydration attaches event handlers and state to **existing DOM** for **Client Components**. The RSC Payload is the **data structure** describing the whole tree (including Server Component output) that React uses to know what the tree is, both during hydration and on later navigations (where no hydration happens, only reconciliation).

### 2. Detailed Explanation

#### 2.1 HTML stream anatomy

```html
<!-- Chunk 1: shell (sent immediately) -->
<html><body>
<header>…</header>
<!--$?--><template id="B:0"></template>
<div class="skeleton">Loading orders…</div>
<!--/$-->
<footer>…</footer>
<script>self.__next_f.push([1,"0:[…shell flight rows…]"])</script>

<!-- Chunk 2: later, when the boundary resolves -->
<div hidden id="S:0"><ul><li>Order A</li><li>Order B</li></ul></div>
<script>$RC("B:0","S:0")</script>
<script>self.__next_f.push([1,"3:[…boundary flight rows…]"])</script>
```

- `<!--$?-->` marks a **pending** Suspense boundary, and `template#B:0` is its anchor.
- `$RC` ("reveal completed boundary") swaps the hidden segment `S:0` into the boundary and removes the fallback.
- `self.__next_f.push` (Next.js) appends RSC Payload rows that the Flight client consumes.
- All markers and function names are internal details, but understanding them explains the behavior.

#### 2.2 Shell and boundaries

- The **shell** = everything not inside a pending Suspense boundary. If something in the shell suspends, the whole response waits for it, so **don't await slow data in layouts above boundaries**.
- Errors inside a boundary **after** the shell is sent are handled client-side: React renders the nearest error boundary on the client. The HTTP status remains 200.
- `onShellReady` (Node) or the resolved stream (Web) determines when headers and status are committed.

#### 2.3 Selective hydration

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant R as React

    B->>R: hydrateRoot starts with shell
    R->>R: Hydrate shell components
    Note over R: Boundary A comments code loaded, Boundary B reviews still streaming
    U->>B: Clicks inside Boundary A before it is hydrated
    B->>R: Event captured at root
    R->>R: Raise priority of Boundary A, hydrate it synchronously
    R->>B: Replay the click on the hydrated component
    B-->>R: Boundary B HTML and payload arrive
    R->>R: Hydrate Boundary B at normal priority
```

**Explanation:** React attaches one listener at the root, so it can see interactions on not-yet-hydrated parts. When a user clicks inside an unhydrated boundary, React hydrates that boundary first and then replays the event. Other boundaries hydrate when their HTML, code, and data are available, without blocking each other.

#### 2.4 Hydration vs RSC Payload vs Reconciliation

| | Hydration | RSC Payload consumption | Client reconciliation |
|---|---|---|---|
| When | First page load | First load and every navigation/refresh | Navigations, state updates |
| Input | Existing server HTML + client code | Flight stream | New element tree |
| Applies to | Client Components only | Whole tree (Server output + client refs) | Whole client tree |
| DOM | Reuses existing nodes | n/a (data) | Creates/updates nodes |
| Failure mode | Hydration mismatch | Payload/manifest errors (e.g. version skew) | Normal React errors |

### 3. Full Streaming Flow

```mermaid
flowchart TB
    subgraph Server["Server"]
        R1["Render shell"] --> F1["Flush shell HTML + fallbacks + initial payload rows"]
        R2["Pending boundary resolves"] --> F2["Flush hidden segment + RC swap script + payload rows"]
    end

    subgraph Browser["Browser"]
        P1["Paint shell with skeletons"]
        P2["Swap script reveals content"]
        H1["Hydrate shell"]
        H2["Hydrate boundary independently"]
    end

    F1 --> P1 --> H1
    F2 --> P2 --> H2
```

**Explanation:** Painting and hydration are decoupled per boundary. Content can become **visible** (swap script, no React needed) before it becomes **interactive** (hydration after JS loads). That is why streamed content shows quickly even on slow devices.

### 4. Practical Example — Designing for Streaming

```tsx
// app/products/[id]/page.tsx
import { Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { getProduct } from '@/lib/dal/products';
import { Reviews } from './reviews';
import { Recommendations } from './recommendations';
import { AddToCart } from './add-to-cart';

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id); // fast + cached: belongs in the shell (LCP content)

  return (
    <main>
      <h1>{product.name}</h1>
      <AddToCart productId={id} />  {/* in shell: hydrates early */}

      <ErrorBoundary fallback={<p>Reviews unavailable.</p>}>
        <Suspense fallback={<ReviewsSkeleton />}>
          <Reviews productId={id} />  {/* slow: streamed */}
        </Suspense>
      </ErrorBoundary>

      <Suspense fallback={<RecsSkeleton />}>
        <Recommendations productId={id} />  {/* slowest: streamed last */}
      </Suspense>
    </main>
  );
}

function ReviewsSkeleton() {
  return <div className="h-64 animate-pulse rounded bg-gray-100" aria-busy="true" />;
}
function RecsSkeleton() {
  return <div className="h-48 animate-pulse rounded bg-gray-100" aria-busy="true" />;
}
```

### 5. Code Explanation

- **Shell content**: The product heading and `AddToCart` are not suspended, so they are in the first chunk. They hold LCP content and the primary interaction.
- **`ErrorBoundary` around a streamed section**: If `Reviews` throws after the shell was sent, only that section shows a fallback. (`react-error-boundary` is a Client Component library; a nested `error.tsx` segment could serve the same purpose at segment level.)
- **Independent boundaries**: Reviews and recommendations reveal and hydrate independently.
- **Skeleton sizes**: Fixed heights prevent CLS when content swaps in.

### 6. Operational Concerns

- **Buffering proxies** (Nginx `proxy_buffering on`, some CDNs, compression middleware) can hold the whole response and defeat streaming. Next.js sends `X-Accel-Buffering: no` for Nginx, but verify your infrastructure.
- **Bots**: Next.js may serve fully resolved HTML (blocking) for some crawlers (`htmlLimitedBots`), so SEO content is complete.
- **Time to first byte** is now the time to **shell**, so keep layouts above boundaries fast.
- **Version skew**: Payload rows reference chunk names. Deploying a new version while old pages are open can break lazy chunk loading. Next.js mitigates this with `deploymentId` and hard-navigation fallback.

### 7. Best Practices

- Put LCP content and critical interactions in the shell; stream secondary content.
- Pair Suspense boundaries with error boundaries.
- Avoid deep chains of awaits above boundaries.
- Validate streaming end-to-end in your production infrastructure.

### 8. Common Mistakes

- Expecting `notFound()`/`redirect()` inside a streamed boundary to change the HTTP status.
- Large hydration costs from big Client Components in the shell, which hurts INP.
- Confusing "content visible" with "content interactive."
- Hiding LCP content behind a Suspense fallback.

### 9. Interview Tip

Describe the **wire format** (shell, fallbacks, hidden segments, swap scripts, payload pushes) and then **selective hydration with event replay**. Contrast **hydration (client components, existing DOM)** with **RSC Payload consumption (whole tree, also on navigation)**.

## Key Takeaways

- Streaming flushes a shell, then reveals Suspense boundaries via hidden segments and swap scripts.
- Status and headers are committed when the shell flushes.
- Selective hydration hydrates boundaries independently and prioritizes user interaction.
- Hydration applies to Client Components; the RSC Payload describes the whole tree and powers navigation.

## References

- [React: renderToReadableStream](https://react.dev/reference/react-dom/server/renderToReadableStream)
- [React: hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)
- [React 18 Working Group: New Suspense SSR Architecture](https://github.com/reactwg/react-18/discussions/37)
- [Next.js Docs: Streaming](https://nextjs.org/docs/app/getting-started/fetching-data#streaming)
