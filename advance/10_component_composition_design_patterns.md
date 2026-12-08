# Question 10: Which Component Design Patterns Do You Use in Next.js, and How Do They Change with Server Components?

## Interview Question

Explain these component-level patterns in the context of the Next.js App Router, with production-ready TypeScript examples: Server Component Composition, the Server/Client Boundary pattern, Container and Presentation, Composition over Inheritance, Compound Components, the Provider pattern, Custom Hooks, the Error Boundary pattern, and the Streaming and Suspense pattern. When should you *not* use them?

## Answer

### 1. Short Answer

Server Components change classic React patterns because **data fetching moves to the server** and **interactivity is isolated in Client Components**:

| Pattern | Problem it solves | RSC-era twist |
|---|---|---|
| **Server Component Composition** | Assembling pages from self-fetching parts | Async components fetch their own data; memoization removes duplication |
| **Server/Client Boundary** | Minimizing client JS | `'use client'` at leaves; pass server content via `children`/slots |
| **Container/Presentation** | Separating data from UI | The **Server Component is the container**; presentation can be server or client |
| **Composition over Inheritance** | Reuse without class hierarchies | Slots (`children`, named props) also allow server content inside client shells |
| **Compound Components** | Flexible, cohesive component APIs (`<Tabs.List>`) | Shared state via context, so the root must be a Client Component |
| **Provider** | Sharing client state/services | Thin client providers that accept server-rendered `children` |
| **Custom Hooks** | Reusing stateful client logic | Client-only; server logic lives in DAL functions instead |
| **Error Boundary** | Isolating failures | `error.tsx` per segment + granular boundaries for widgets |
| **Streaming and Suspense** | Progressive rendering | Boundaries around slow server sections; promises passed to clients |

### 2. Pattern-by-Pattern

---

#### Pattern 1: Server Component Composition

**What and why:** Each section of a page is an async Server Component that owns its data. Pages become compositions rather than mega-loaders.

```tsx
// app/(app)/projects/[id]/page.tsx
import { Suspense } from 'react';
import { ProjectHeader } from './_components/project-header';
import { TaskSummary } from './_components/task-summary';
import { ActivityLog } from './_components/activity-log';

export default async function ProjectPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  return (
    <>
      <ProjectHeader projectId={id} />
      <div className="grid gap-6 lg:grid-cols-3">
        <Suspense fallback={<CardSkeleton />}><TaskSummary projectId={id} /></Suspense>
        <Suspense fallback={<CardSkeleton />}><ActivityLog projectId={id} /></Suspense>
      </div>
    </>
  );
}

function CardSkeleton() {
  return <div className="h-48 animate-pulse rounded-lg bg-gray-100" aria-busy="true" />;
}
```

```tsx
// app/(app)/projects/[id]/_components/project-header.tsx
import { getProject } from '@/features/projects/server/queries'; // React.cache-wrapped

export async function ProjectHeader({ projectId }: { projectId: string }) {
  const project = await getProject(projectId);
  return <h1 className="text-2xl font-semibold">{project.name}</h1>;
}
```

**Trade-off:** Many components calling the same query is fine with `React.cache`, but be careful about N+1 patterns in lists. Batch with a DataLoader-style loader or fetch at the list level.

---

#### Pattern 2: Server/Client Boundary + Pattern 4: Composition over Inheritance (slots)

```tsx
// components/collapsible-panel.tsx
'use client';

import { useState, useId, type ReactNode } from 'react';

type Props = { title: ReactNode; actions?: ReactNode; children: ReactNode; defaultOpen?: boolean };

export function CollapsiblePanel({ title, actions, children, defaultOpen = true }: Props) {
  const [open, setOpen] = useState(defaultOpen);
  const contentId = useId();
  return (
    <section className="rounded-lg border">
      <header className="flex items-center justify-between p-3">
        <button aria-expanded={open} aria-controls={contentId} onClick={() => setOpen((o) => !o)}>
          {title}
        </button>
        {actions}
      </header>
      <div id={contentId} hidden={!open} className="p-3">
        {children}
      </div>
    </section>
  );
}
```

```tsx
// Server Component usage: heavy content stays on the server
<CollapsiblePanel title="Audit log" actions={<ExportButton />}>
  <AuditLogTable projectId={id} />   {/* async Server Component */}
</CollapsiblePanel>
```

**Why:** The panel's toggle state needs the client; the table doesn't. **Slots** (`title`, `actions`, `children`) compose behavior without inheritance or prop explosions.

---

#### Pattern 3: Container and Presentation

```tsx
// features/billing/components/invoice-table.tsx — presentation (pure, server-safe)
import type { InvoiceDTO } from '../types';

export function InvoiceTable({ invoices }: { invoices: InvoiceDTO[] }) {
  if (invoices.length === 0) return <p>No invoices yet.</p>;
  return (
    <table>
      <thead><tr><th scope="col">Number</th><th scope="col">Amount</th><th scope="col">Status</th></tr></thead>
      <tbody>
        {invoices.map((i) => (
          <tr key={i.id}><td>{i.number}</td><td>{i.amountFormatted}</td><td>{i.status}</td></tr>
        ))}
      </tbody>
    </table>
  );
}
```

```tsx
// features/billing/components/invoice-table-container.tsx — container (server)
import { listInvoices } from '../server/queries';
import { InvoiceTable } from './invoice-table';

export async function InvoiceTableContainer({ customerId }: { customerId: string }) {
  const invoices = await listInvoices(customerId); // auth + DTO mapping inside
  return <InvoiceTable invoices={invoices} />;
}
```

**Why:** Presentation components are easy to test, document in Storybook, and reuse. **When not to:** For small, one-off components, splitting adds indirection with no benefit.

---

#### Pattern 5: Compound Components

```tsx
// components/ui/tabs.tsx
'use client';

import { createContext, useContext, useId, useState, type ReactNode } from 'react';

type TabsCtx = { active: string; setActive: (v: string) => void; baseId: string };
const Ctx = createContext<TabsCtx | null>(null);
const useTabs = () => {
  const c = useContext(Ctx);
  if (!c) throw new Error('Tabs.* must be used inside <Tabs>');
  return c;
};

function Root({ defaultValue, children }: { defaultValue: string; children: ReactNode }) {
  const [active, setActive] = useState(defaultValue);
  const baseId = useId();
  return <Ctx.Provider value={{ active, setActive, baseId }}>{children}</Ctx.Provider>;
}

function List({ children, label }: { children: ReactNode; label: string }) {
  return <div role="tablist" aria-label={label}>{children}</div>;
}

function Trigger({ value, children }: { value: string; children: ReactNode }) {
  const { active, setActive, baseId } = useTabs();
  return (
    <button
      role="tab"
      id={`${baseId}-tab-${value}`}
      aria-selected={active === value}
      aria-controls={`${baseId}-panel-${value}`}
      onClick={() => setActive(value)}
    >
      {children}
    </button>
  );
}

function Panel({ value, children }: { value: string; children: ReactNode }) {
  const { active, baseId } = useTabs();
  return (
    <div role="tabpanel" id={`${baseId}-panel-${value}`} aria-labelledby={`${baseId}-tab-${value}`} hidden={active !== value}>
      {children}
    </div>
  );
}

// Separate named exports: each one is its own client reference
export { Root as Tabs, List as TabsList, Trigger as TabsTrigger, Panel as TabsPanel };
```

```tsx
// Server Component usage — panels can contain Server Components
import { Tabs, TabsList, TabsTrigger, TabsPanel } from '@/components/ui/tabs';

<Tabs defaultValue="overview">
  <TabsList label="Project sections">
    <TabsTrigger value="overview">Overview</TabsTrigger>
    <TabsTrigger value="members">Members</TabsTrigger>
  </TabsList>
  <TabsPanel value="overview"><ProjectOverview id={id} /></TabsPanel>
  <TabsPanel value="members"><MemberList id={id} /></TabsPanel>
</Tabs>
```

**Note:** The classic `Tabs.List` dot-notation API (`Object.assign(Root, { List, ... })`) does **not** work from Server Components. A Server Component only sees a client reference proxy for each export, and React throws if you "dot into" a client module on the server. Export each part separately (this is how shadcn/ui and Radix-based design systems do it), or keep dot-notation only for use inside other Client Components.

---

#### Pattern 6: Provider Pattern

```tsx
// app/providers.tsx
'use client';

import { ThemeProvider } from 'next-themes';
import { QueryClientProvider } from '@tanstack/react-query';
import { getQueryClient } from '@/lib/query-client';

export function Providers({ children }: { children: React.ReactNode }) {
  const queryClient = getQueryClient();
  return (
    <QueryClientProvider client={queryClient}>
      <ThemeProvider attribute="class" defaultTheme="system">{children}</ThemeProvider>
    </QueryClientProvider>
  );
}
```

**Best practice:** Keep providers thin and scoped (place feature providers in the feature's layout, not the root). **Avoid:** Using context for server data that Server Components can just fetch.

---

#### Pattern 7: Custom Hooks

```ts
// hooks/use-debounced-search-param.ts
'use client';

import { usePathname, useRouter, useSearchParams } from 'next/navigation';
import { useCallback, useRef, useTransition } from 'react';

export function useDebouncedSearchParam(key: string, delay = 300) {
  const router = useRouter();
  const pathname = usePathname();
  const searchParams = useSearchParams();
  const [isPending, startTransition] = useTransition();
  const timer = useRef<ReturnType<typeof setTimeout>>(undefined);

  const setValue = useCallback(
    (value: string) => {
      clearTimeout(timer.current);
      timer.current = setTimeout(() => {
        const params = new URLSearchParams(searchParams);
        if (value) params.set(key, value); else params.delete(key);
        params.delete('page');
        startTransition(() => router.replace(`${pathname}?${params}`));
      }, delay);
    },
    [delay, key, pathname, router, searchParams],
  );

  return { value: searchParams.get(key) ?? '', setValue, isPending };
}
```

**Why:** It encapsulates URL-state logic reused by every searchable list. **Rule:** Hooks are client-only. The server-side equivalent is a plain async function in the DAL.

---

#### Pattern 8: Error Boundary Pattern

```tsx
// components/widget-boundary.tsx
'use client';

import { ErrorBoundary, type FallbackProps } from 'react-error-boundary';

function WidgetError({ resetErrorBoundary }: FallbackProps) {
  return (
    <div role="alert" className="rounded border border-red-200 p-3">
      This widget failed to load. <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  );
}

export function WidgetBoundary({ children }: { children: React.ReactNode }) {
  return <ErrorBoundary FallbackComponent={WidgetError}>{children}</ErrorBoundary>;
}
```

Use `error.tsx` for segment-level failures, and `WidgetBoundary` around independent widgets so one failure doesn't take down the page.

---

#### Pattern 9: Streaming and Suspense Pattern

```tsx
// Combine: boundary isolation + streaming
<WidgetBoundary>
  <Suspense fallback={<CardSkeleton />}>
    <RevenueWidget />   {/* async Server Component */}
  </Suspense>
</WidgetBoundary>
```

Plus the **promise-passing** variant: start a fetch in a Server Component, pass the promise to a Client Component that calls `use(promise)` inside Suspense.

### 3. Visual Explanation

```mermaid
flowchart TB
    Page["Page: Server Composition"] --> Header["ProjectHeader: Server container"]
    Page --> Boundary["WidgetBoundary: Client error boundary"]
    Boundary --> Susp["Suspense: streaming"]
    Susp --> Revenue["RevenueWidget: Server container"]
    Revenue --> Chart["Chart: Client presentation"]
    Page --> Panel["CollapsiblePanel: Client shell with slots"]
    Panel --> Audit["AuditLogTable: Server content in children slot"]
    Page --> Tabs["Tabs compound: Client root + context"]
    Tabs --> Members["MemberList: Server content in Panel"]
```

**Explanation:** Server containers fetch data. Client shells (panels, tabs, boundaries) provide interactivity and isolation, and receive server-rendered content through slots. Streaming boundaries wrap slow sections. The result keeps almost all heavy work and code on the server.

### 4. Best Practices

- Default to **Server Component composition**; add client shells only for interaction.
- Use **slots** instead of configuration props for flexible layouts.
- Prefer **separate named exports** for compound components used across the server/client boundary.
- Keep **providers scoped** and **hooks client-only**.
- Pair **Suspense with error boundaries**.

### 5. When Not to Use These Patterns

- **Container/Presentation** for tiny components: extra files, no benefit.
- **Compound components** for simple, fixed UIs: a props API is clearer.
- **Providers** for data that Server Components can pass or fetch directly.
- **Custom hooks** wrapping a single `useState`: indirection without reuse.

### 6. Interview Tip

Explain each pattern's **RSC-era adaptation**, especially **"the Server Component is the container"** and **"client shells with server slots."** Saying when *not* to use a pattern shows engineering judgment.

## Key Takeaways

- Server Components become natural containers; presentation can stay server-side.
- Client shells with slots keep interactivity small while preserving server content.
- Compound components and providers need client roots; keep them thin and scoped.
- Combine error boundaries with Suspense for resilient streaming UIs.

## References

- [Next.js Docs: Server and Client Components (composition patterns)](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React: Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [React: Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [react-error-boundary](https://github.com/bvaughn/react-error-boundary)
