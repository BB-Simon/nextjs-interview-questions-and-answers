# Question 24: System Design — How Would You Implement Real-Time Notifications in a Next.js Application?

## Interview Question

Design real-time notifications (in-app bell with unread count, toast on new events, and optional live updates to lists) for a Next.js app deployed on serverless or autoscaled containers. Compare polling, Server-Sent Events (SSE), and WebSockets, explain how to scale fan-out across instances, keep the UI consistent with Server Components, and handle reconnection and missed messages.

## Answer

### 1. Short Answer

- **Persist first, push second**: Every notification is written to a **notifications table** (source of truth). Real-time delivery is just an optimization, so clients can always resync.
- **Transport**:
  - **Polling** (TanStack Query `refetchInterval`): simplest; good for low-frequency updates.
  - **SSE** (one-way server → client over HTTP): ideal for notifications. It's simple and auto-reconnects with `Last-Event-ID`. It can be served from a **Route Handler** in a long-running Node.js server, but long-lived connections on serverless are limited by function timeouts and cost.
  - **WebSockets** (bidirectional): needed for chat, collaboration, and presence. Run them in a **dedicated realtime service** (Node/Go with Redis pub/sub, or a managed provider such as Ably, Pusher, Liveblocks, or Supabase Realtime), not in Next.js serverless functions.
- **Fan-out across instances**: Producers publish events to **Redis pub/sub / Streams, NATS, or Kafka**. Each realtime node subscribes and forwards to its connected users.
- **UI consistency**: Initial notifications are **server-rendered**; live events update client state (TanStack cache) and, when server-rendered data is affected, trigger `router.refresh()` or a query invalidation.
- **Reliability**: Event IDs, `Last-Event-ID`/cursor resync on reconnect, idempotent client handling, heartbeats, and auth on connection.

### 2. Transport Comparison

| | Polling | SSE | WebSocket |
|---|---|---|---|
| Direction | Client pulls | Server → client | Bidirectional |
| Latency | Interval-bound | Near-instant | Near-instant |
| Infrastructure | Any HTTP | HTTP, long-lived responses | Upgrade-capable LB, sticky or stateless gateway |
| Reconnect | n/a | Built-in (`EventSource`), `Last-Event-ID` | Manual |
| Serverless-friendly | Yes | Limited (timeouts) | No (use managed or dedicated) |
| Best for | Low-frequency counters | Notifications, feeds, progress | Chat, collaboration, games |

### 3. Architecture

```mermaid
flowchart TB
    subgraph Producers["Producers"]
        SA["Server Actions: comment added, task assigned"]
        Workers["Background workers"]
    end

    subgraph Persistence["Source of truth"]
        PG[("PostgreSQL: notifications table")]
        Outbox["Outbox relay"]
    end

    Bus["Redis Streams or pub/sub, NATS, Kafka"]

    subgraph RT["Realtime tier - long-running"]
        GW1["Realtime node 1: SSE or WS connections"]
        GW2["Realtime node N"]
    end

    subgraph Next["Next.js"]
        RSC["Server Component: initial list + unread count"]
        Token["Route Handler: short-lived realtime token"]
    end

    subgraph Browser["Browser"]
        Bell["Bell + toasts: Client Component"]
        Cache["TanStack Query cache"]
    end

    SA -->|"INSERT notification + outbox row in one transaction"| PG
    Workers --> PG
    PG --> Outbox --> Bus
    Bus --> GW1
    Bus --> GW2
    RSC --> PG
    RSC -->|"initial data"| Bell
    Bell -->|"get token"| Token
    Bell -->|"connect with token, last event id"| GW1
    GW1 -->|"push event"| Bell
    Bell --> Cache
```

**Explanation:** Notifications are stored with the business write (transactional outbox), then published to a bus. Every realtime node subscribes and pushes events to its connected users. The page's initial state comes from a Server Component, and the client connects to the realtime tier using a short-lived token from Next.js. On reconnect, the client passes its last event ID to fetch anything it missed from the database.

### 4. Practical Example

#### A) Initial render (Server Component)

```tsx
// src/app/(app)/layout.tsx (excerpt)
import { getNotificationSummary } from '@/features/notifications/server';
import { NotificationBell } from '@/features/notifications/components/notification-bell';

export default async function AppLayout({ children }: { children: React.ReactNode }) {
  const summary = await getNotificationSummary(); // { unread, latest: [...], cursor }
  return (
    <>
      <header><NotificationBell initial={summary} /></header>
      {children}
    </>
  );
}
```

#### B) Realtime token (short-lived, scoped)

```ts
// src/app/api/realtime/token/route.ts
import { SignJWT } from 'jose';
import { verifySession } from '@/shared/server/auth/session';

const secret = new TextEncoder().encode(process.env.REALTIME_JWT_SECRET!);

export async function POST() {
  const session = await verifySession();
  const token = await new SignJWT({ sub: session.userId, channels: [`user:${session.userId}`] })
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('2m')
    .sign(secret);
  return Response.json({ token }, { headers: { 'Cache-Control': 'no-store' } });
}
```

#### C) SSE endpoint (for long-running Node deployments or a dedicated realtime service)

```ts
// realtime-service/src/sse.ts (Node.js, e.g. Fastify/Express or a Next.js Route Handler on a long-running server)
import { jwtVerify } from 'jose';
import { Redis } from 'ioredis';
import { db } from './db';

const secret = new TextEncoder().encode(process.env.REALTIME_JWT_SECRET!);

export async function handleSse(req: Request): Promise<Response> {
  const url = new URL(req.url);
  const { payload } = await jwtVerify(url.searchParams.get('token') ?? '', secret);
  const userId = String(payload.sub);
  const lastEventId = req.headers.get('last-event-id') ?? url.searchParams.get('since');

  const sub = new Redis(process.env.REDIS_URL!);
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      const send = (id: string, event: string, data: unknown) =>
        controller.enqueue(encoder.encode(`id: ${id}\nevent: ${event}\ndata: ${JSON.stringify(data)}\n\n`));

      // 1) Replay missed notifications from the source of truth
      if (lastEventId) {
        const missed = await db.notificationsAfter(userId, lastEventId, 100);
        missed.forEach((n) => send(n.id, 'notification', n));
      }

      // 2) Live events
      await sub.subscribe(`user:${userId}`);
      sub.on('message', (_ch, msg) => {
        const n = JSON.parse(msg) as { id: string };
        send(n.id, 'notification', n);
      });

      // 3) Heartbeat keeps proxies from closing idle connections
      const hb = setInterval(() => controller.enqueue(encoder.encode(': ping\n\n')), 25_000);
      req.signal.addEventListener('abort', () => {
        clearInterval(hb);
        sub.disconnect();
        controller.close();
      });
    },
  });

  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache, no-transform',
      Connection: 'keep-alive',
      'X-Accel-Buffering': 'no',
    },
  });
}
```

#### D) Client bell

```tsx
// src/features/notifications/components/notification-bell.tsx
'use client';

import { useEffect, useRef, useState } from 'react';
import { useRouter } from 'next/navigation';
import { markAllReadAction } from '../actions';

type Notification = { id: string; text: string; href: string; affectsRoute?: boolean };
type Summary = { unread: number; latest: Notification[]; cursor: string | null };

export function NotificationBell({ initial }: { initial: Summary }) {
  const [unread, setUnread] = useState(initial.unread);
  const [items, setItems] = useState(initial.latest);
  const [toast, setToast] = useState<Notification | null>(null);
  const seen = useRef(new Set(initial.latest.map((n) => n.id)));
  const lastId = useRef(initial.cursor);
  const router = useRouter();

  useEffect(() => {
    let es: EventSource | null = null;
    let cancelled = false;

    async function connect() {
      const { token } = await fetch('/api/realtime/token', { method: 'POST' }).then((r) => r.json());
      if (cancelled) return;
      const qs = new URLSearchParams({ token, ...(lastId.current ? { since: lastId.current } : {}) });
      es = new EventSource(`${process.env.NEXT_PUBLIC_REALTIME_URL}/sse?${qs}`);

      es.addEventListener('notification', (e) => {
        const n = JSON.parse((e as MessageEvent).data) as Notification;
        if (seen.current.has(n.id)) return; // idempotent: replay + live may overlap
        seen.current.add(n.id);
        lastId.current = n.id;
        setItems((prev) => [n, ...prev].slice(0, 20));
        setUnread((u) => u + 1);
        setToast(n);
        if (n.affectsRoute) router.refresh(); // re-sync server-rendered data on the page
      });

      es.onerror = () => {
        es?.close();
        if (!cancelled) setTimeout(connect, 2_000 + Math.random() * 3_000); // jittered reconnect, new token
      };
    }

    connect();
    return () => {
      cancelled = true;
      es?.close();
    };
  }, [router]);

  return (
    <div>
      <button aria-label={`Notifications, ${unread} unread`} onClick={async () => { await markAllReadAction(); setUnread(0); }}>
        🔔 {unread > 0 && <span>{unread}</span>}
      </button>
      <div role="status" aria-live="polite">{toast?.text}</div>
      <ul hidden>{items.map((n) => <li key={n.id}><a href={n.href}>{n.text}</a></li>)}</ul>
    </div>
  );
}
```

### 5. Code Explanation

- **Server-rendered initial state**: The unread count and latest items are correct on first paint (no flicker), and the cursor marks where live updates begin.
- **Short-lived JWT** scoped to the user's channel: The realtime service doesn't need access to the session store, and stolen tokens expire quickly.
- **SSE handler**: Replays missed events from the DB using `Last-Event-ID`/`since`, subscribes to the user's Redis channel, and sends heartbeats. `X-Accel-Buffering: no` prevents Nginx from buffering the stream. Disconnect cleans up the subscription.
- **Client**: Deduplicates by ID (replay and live can overlap), reconnects with jitter and a **fresh token**, announces toasts via `aria-live`, and calls `router.refresh()` when an event affects server-rendered content on the page.
- **Mark all read**: A Server Action that updates the DB. Other tabs/devices can be notified with a `notifications.read` event.

### 6. Scaling Considerations

- **Connections per node**: Tens of thousands of SSE/WS connections per Node process are possible with tuning (file descriptors, keep-alive). Scale horizontally; the bus handles fan-out.
- **Pub/sub vs Streams**: Redis pub/sub is fire-and-forget (fine because the DB is the source of truth). Redis Streams or Kafka give replay and backpressure if needed.
- **Load balancer**: SSE works over HTTP/2 (many streams per connection). WebSockets need upgrade support and idle-timeout tuning.
- **Serverless**: Prefer a **managed realtime provider** or a small dedicated service. Next.js remains the producer (Server Actions publish) and token issuer.
- **Mobile/offline**: Web Push (service worker) for notifications when the tab is closed.

### 7. Common Mistakes

- Treating the realtime channel as the source of truth (missed messages = lost notifications).
- Hosting WebSockets in serverless functions.
- Long-lived connections without heartbeats behind proxies with idle timeouts.
- Authenticating the realtime connection with the long-lived session cookie across origins without CSRF/origin checks.
- Forgetting to refresh server-rendered data when events change it.

### 8. Interview Tip

Start with **"persist first, push second,"** pick the transport by requirements (SSE for notifications, WebSockets for collaboration), and explain fan-out through a bus plus replay on reconnect. Mention why serverless Next.js shouldn't hold the connections.

## Key Takeaways

- The database is the source of truth; real-time is a delivery optimization with replay on reconnect.
- Use polling for simplicity, SSE for one-way notifications, WebSockets for bidirectional features.
- Fan out through Redis/NATS/Kafka to a dedicated or managed realtime tier.
- Server-render the initial state and resync with `router.refresh()` or query invalidation.

## References

- [MDN: Server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [MDN: WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [Next.js Docs: Route Handlers (streaming)](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [Redis: Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/)
- [microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
