# Question 3: How Do Server and Client Components Work Together?

## Interview Question

Can a Server Component import a Client Component? Can a Client Component import a Server Component? How do you render a Server Component inside a Client Component, for example inside a modal or a tab panel?

## Answer

### 1. Short Answer

- **Server → Client import: Yes.** A Server Component can import and render a Client Component, passing serializable props.
- **Client → Server import: No (not as a server component).** If a `'use client'` module imports a component file, that component is pulled into the client bundle and runs as a Client Component. If it uses server-only features (async DB access, `server-only`), it breaks.
- **Solution: composition.** Pass Server Components to Client Components **as props**, usually `children` or named "slot" props. The Server Component is rendered on the server first, and the Client Component receives the **already-rendered result** and decides *where* to place it.

### 2. Detailed Explanation

The rule comes from how the module graph is split:

- Client modules are bundled for the browser. Anything they `import` must be browser-compatible code.
- A JSX **element** created by a Server Component (`<ServerThing />`) is a **value** in the RSC Payload, not code. It can be passed anywhere, including into Client Components, as long as it's created on the server side of the boundary.

| Pattern | Works? | Why |
|---|---|---|
| Server imports Client, renders `<Client prop="x" />` | Yes | Server emits a client reference |
| Client imports a Server Component module | No* | The module becomes client code |
| Server renders `<Client><Server /></Client>` | Yes | `<Server />` is rendered on the server and passed as `children` |
| Server renders `<Client sidebar={<Server />} />` | Yes | Same, using named slot props |
| Server passes a function prop to Client | No | Functions aren't serializable (except Server Actions) |
| Client calls a Server Action | Yes | Actions are referenced by ID and invoked over HTTP |

\* It "works" only if the imported component happens to be client-compatible, in which case it is simply a Client Component.

### 3. Why Does This Matter?

Many UI wrappers need interactivity (a modal's open state, tabs, accordions, theme providers, animation wrappers), but their **contents** are often static or data-heavy. Composition lets you keep the content on the server (zero JS, direct data access) while the wrapper handles interactivity.

### 4. How Does It Work?

```mermaid
sequenceDiagram
    participant RSC as Server renderer
    participant Payload as RSC Payload
    participant Browser as Browser React

    RSC->>RSC: Render Page, a Server Component
    RSC->>RSC: Render ProductReviews, async, query DB
    RSC->>Payload: Emit Tabs as client reference
    RSC->>Payload: Emit reviews as already-rendered elements in props
    Payload->>Browser: Stream payload
    Browser->>Browser: Load Tabs JS chunk
    Browser->>Browser: Tabs renders children slot where it chooses
    Note over Browser: Switching tabs is client state, reviews content is not re-fetched
```

**Explanation:** The server renders the Server Component content first and places the result inside the props of the client reference. In the browser, `Tabs` receives that pre-rendered content as ordinary React nodes and only decides which tab to show.

### 5. Practical Example — Tabs with Server-Rendered Panels

```tsx
// components/tabs.tsx
'use client';

import { useState, type ReactNode } from 'react';

type Tab = { id: string; label: string; content: ReactNode };

export function Tabs({ tabs }: { tabs: Tab[] }) {
  const [active, setActive] = useState(tabs[0]?.id);

  return (
    <div>
      <div role="tablist" aria-label="Product information">
        {tabs.map((t) => (
          <button
            key={t.id}
            role="tab"
            id={`tab-${t.id}`}
            aria-selected={active === t.id}
            aria-controls={`panel-${t.id}`}
            onClick={() => setActive(t.id)}
          >
            {t.label}
          </button>
        ))}
      </div>
      {tabs.map((t) => (
        <div
          key={t.id}
          role="tabpanel"
          id={`panel-${t.id}`}
          aria-labelledby={`tab-${t.id}`}
          hidden={active !== t.id}
        >
          {t.content}
        </div>
      ))}
    </div>
  );
}
```

```tsx
// app/products/[id]/page.tsx — Server Component
import { Suspense } from 'react';
import { Tabs } from '@/components/tabs';
import { ProductSpecs } from './product-specs';     // async Server Component
import { ProductReviews } from './product-reviews'; // async Server Component

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  return (
    <Tabs
      tabs={[
        { id: 'specs', label: 'Specifications', content: <ProductSpecs productId={id} /> },
        {
          id: 'reviews',
          label: 'Reviews',
          content: (
            <Suspense fallback={<p>Loading reviews…</p>}>
              <ProductReviews productId={id} />
            </Suspense>
          ),
        },
      ]}
    />
  );
}
```

**Modal pattern using `children`:**

```tsx
// components/modal.tsx
'use client';

import { useRef } from 'react';

export function Modal({ trigger, children }: { trigger: string; children: React.ReactNode }) {
  const dialogRef = useRef<HTMLDialogElement>(null);
  return (
    <>
      <button onClick={() => dialogRef.current?.showModal()}>{trigger}</button>
      <dialog ref={dialogRef} aria-label={trigger}>
        {children}
        <button onClick={() => dialogRef.current?.close()}>Close</button>
      </dialog>
    </>
  );
}

// In a Server Component:
// <Modal trigger="Size guide"><SizeGuide /></Modal>   ← SizeGuide stays a Server Component
```

**Anti-pattern (don't do this):**

```tsx
'use client';
import { ProductReviews } from './product-reviews'; // async + DB access → breaks in the client bundle
```

### 6. Code Explanation

- **`Tabs`** owns only UI state (`active`). It receives `content` as `ReactNode`, which is pre-rendered server output, so it never needs to know how reviews are fetched.
- **ARIA roles** (`tablist`, `tab`, `tabpanel`, `aria-selected`) make the tabs accessible to screen readers.
- **`ProductSpecs` and `ProductReviews`** are async Server Components that query the database. They're instantiated **in the Server Component page**, which is why this works.
- **`<Suspense>` inside the tab content** lets reviews stream independently. The tabs are interactive while reviews are still loading.
- **`hidden`** keeps all panels in the DOM (rendered on the server once). Switching tabs is instant and needs no network.
- **`Modal`** uses the native `<dialog>` element for focus management and the Escape key, and `children` keeps the content server-rendered.

### 7. Best Practices

- Use `children` and named slot props (`sidebar`, `footer`, `content`) to compose server content into client wrappers.
- Keep context providers as thin client wrappers that accept `children`.
- Wrap slow server content in `<Suspense>` inside the client wrapper's slots.
- Name client wrapper files clearly (`*-client.tsx` or a `client/` folder) in large codebases.

### 8. Common Mistakes

- Importing Server Components into Client Components and then adding `'use client'` everywhere to silence errors.
- Expecting server-rendered `children` to re-fetch when client state changes. They re-render only on a server request.
- Passing event handler props from a Server Component (`<Button onClick={...}>`). Use a Server Action, or move the handler into the Client Component.
- Making a provider wrap the entire app when only one subtree needs it.

### 9. Interview Tip

Answer the two import questions directly ("Server→Client yes, Client→Server no"), then explain the **"pass it as children"** solution and **why** it works: the element is rendered on the server and serialized as a value, not imported as code.

## Key Takeaways

- Server Components can import Client Components; the reverse pulls code into the client bundle.
- Use `children` or slot props to render Server Components inside Client Components.
- The client wrapper controls *where* content appears; the server controls *what* it is.
- Server-rendered children don't re-render from client state changes.

## References

- [Next.js Docs: Interleaving Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components#interleaving-server-and-client-components)
- [React: 'use client'](https://react.dev/reference/rsc/use-client)
- [MDN: The dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog)
