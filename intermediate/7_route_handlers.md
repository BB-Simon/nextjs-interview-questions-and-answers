# Question 7: What Are Route Handlers, and How Do You Build APIs with Them?

## Interview Question

What are Route Handlers in the App Router? How do you handle different HTTP methods, cookies, headers, file uploads, and webhooks? How do they differ from Pages Router API Routes?

## Answer

### 1. Short Answer

**Route Handlers** are files named `route.ts` inside `app/` that export functions named after HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`). They use the **Web standard `Request` and `Response` APIs** (with Next.js extensions `NextRequest`/`NextResponse`) to create custom HTTP endpoints for webhooks, public or mobile APIs, file downloads, OAuth callbacks, and anything a non-React client needs. They replace `pages/api/*` API Routes, which used Node-style `req`/`res` objects.

### 2. Detailed Explanation

```text
app/
└── api/
    ├── products/
    │   ├── route.ts          → GET /api/products, POST /api/products
    │   └── [id]/route.ts     → GET/PATCH/DELETE /api/products/:id
    ├── upload/route.ts       → POST /api/upload
    └── webhooks/stripe/route.ts
```

| | Pages Router API Routes | App Router Route Handlers |
|---|---|---|
| File | `pages/api/products.ts` | `app/api/products/route.ts` |
| Signature | `export default (req, res) => {}` | `export async function GET(request) {}` |
| Request/Response | Node `IncomingMessage` / `ServerResponse` | Web `Request` / `Response` |
| Method routing | Manual `if (req.method === 'POST')` | One export per method; others return 405 automatically |
| Body parsing | Built-in `bodyParser` config | `await request.json()`, `formData()`, `text()`, `arrayBuffer()` |
| Streaming | Limited | Native (`ReadableStream`) |
| Runtime | Node.js | Node.js (default) or Edge |

#### Caching (version-specific)

- **Next.js 14**: `GET` handlers without dynamic APIs were **cached (static) by default**.
- **Next.js 15+**: `GET` handlers are **not cached by default**. Opt in with `export const dynamic = 'force-static'` or, with Cache Components, by calling a `'use cache'` function inside.
- Other methods (`POST`, etc.) are never cached.

#### Rules

- `route.ts` **cannot** exist in the same folder as `page.tsx`.
- Dynamic segments work: `params` is a Promise (`{ params }: { params: Promise<{ id: string }> }`). Next.js 15.5+ also provides a generated `RouteContext<'/api/products/[id]'>` helper type.
- Route Handlers don't participate in layouts or client navigation; they only return HTTP responses.

### 3. Why Do They Exist?

Not every consumer is your React UI:

- Mobile apps or third parties need a **stable HTTP API**.
- **Webhooks** (Stripe, GitHub, CMS) POST to a URL you provide.
- **OAuth callbacks** redirect to a URL.
- Some responses aren't React: CSV exports, RSS feeds, images, file downloads, server-sent events.

### 4. How Does It Work?

```mermaid
flowchart LR
    Client["Any HTTP client: browser, mobile, webhook provider"] --> Proxy["proxy.ts optional"]
    Proxy --> Router["App Router matches app/api/products/route.ts"]
    Router --> Method{"HTTP method export?"}
    Method -->|"GET"| GET["GET handler"]
    Method -->|"POST"| POST["POST handler"]
    Method -->|"not exported"| E405["405 Method Not Allowed"]
    GET --> Svc["Service or DAL layer"]
    POST --> Svc
    Svc --> DB[("Database")]
    GET --> Resp["Web Response: JSON, stream, file"]
    POST --> Resp
```

**Explanation:** The router maps the path to a `route.ts` file and dispatches to the exported function matching the HTTP method. Handlers should delegate business logic to a service or data-access layer that Server Components and Server Actions can also use.

### 5. Practical Examples

#### A) CRUD with validation, query params, and status codes

```ts
// app/api/products/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { listProducts, createProduct } from '@/lib/services/products';
import { requireApiUser } from '@/lib/auth/api';

const QuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
});

export async function GET(request: NextRequest) {
  const parsed = QuerySchema.safeParse(Object.fromEntries(request.nextUrl.searchParams));
  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }
  const data = await listProducts(parsed.data);
  return NextResponse.json(data, {
    headers: { 'Cache-Control': 'public, s-maxage=60, stale-while-revalidate=300' },
  });
}

const CreateSchema = z.object({
  name: z.string().min(2),
  priceCents: z.number().int().positive(),
});

export async function POST(request: NextRequest) {
  const user = await requireApiUser(request); // checks session cookie or Bearer token
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  if (user.role !== 'admin') return NextResponse.json({ error: 'Forbidden' }, { status: 403 });

  const body = await request.json().catch(() => null);
  const parsed = CreateSchema.safeParse(body);
  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 422 });
  }

  const product = await createProduct(parsed.data, user.id);
  return NextResponse.json(product, { status: 201 });
}
```

```ts
// app/api/products/[id]/route.ts
import { NextResponse } from 'next/server';
import { getProduct, deleteProduct } from '@/lib/services/products';

export async function GET(_req: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id);
  return product
    ? NextResponse.json(product)
    : NextResponse.json({ error: 'Not found' }, { status: 404 });
}

export async function DELETE(_req: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  await deleteProduct(id); // the service performs the authorization check
  return new Response(null, { status: 204 });
}
```

#### B) Cookies and headers

```ts
// app/api/preferences/route.ts
import { cookies, headers } from 'next/headers';

export async function POST(request: Request) {
  const { theme } = (await request.json()) as { theme: 'light' | 'dark' };
  const cookieStore = await cookies();
  cookieStore.set('theme', theme === 'dark' ? 'dark' : 'light', {
    httpOnly: false,         // readable by client JS for theming
    sameSite: 'lax',
    secure: true,
    path: '/',
    maxAge: 60 * 60 * 24 * 365,
  });
  const ua = (await headers()).get('user-agent');
  return Response.json({ ok: true, ua });
}
```

#### C) File upload

```ts
// app/api/upload/route.ts
import { NextResponse } from 'next/server';
import { putObject } from '@/lib/storage'; // S3/R2 wrapper
import { requireApiUser } from '@/lib/auth/api';

const MAX_BYTES = 5 * 1024 * 1024;
const ALLOWED = new Set(['image/png', 'image/jpeg', 'image/webp']);

export async function POST(request: Request) {
  const user = await requireApiUser(request);
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

  const form = await request.formData();
  const file = form.get('file');
  if (!(file instanceof File)) return NextResponse.json({ error: 'No file' }, { status: 400 });
  if (file.size > MAX_BYTES) return NextResponse.json({ error: 'Too large' }, { status: 413 });
  if (!ALLOWED.has(file.type)) return NextResponse.json({ error: 'Unsupported type' }, { status: 415 });

  const key = `avatars/${user.id}/${crypto.randomUUID()}`;
  await putObject(key, Buffer.from(await file.arrayBuffer()), file.type);
  return NextResponse.json({ key }, { status: 201 });
}
```

#### D) Webhook with signature verification

```ts
// app/api/webhooks/stripe/route.ts
import Stripe from 'stripe';
import { revalidateTag } from 'next/cache';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(request: Request) {
  const signature = request.headers.get('stripe-signature');
  const rawBody = await request.text(); // raw body required for signature check

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(rawBody, signature!, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch {
    return new Response('Invalid signature', { status: 400 });
  }

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object as Stripe.Checkout.Session;
    await markOrderPaid(session.id); // must be idempotent: webhooks can be retried
    revalidateTag('orders', 'max');
  }

  return new Response('ok', { status: 200 });
}

async function markOrderPaid(_checkoutSessionId: string) {
  /* UPDATE orders SET status='paid' WHERE checkout_session_id=$1 AND status <> 'paid' */
}
```

### 6. Code Explanation

- **`NextRequest.nextUrl.searchParams`**: Parsed query string. `z.coerce.number()` converts strings and applies bounds, which prevents `limit=1000000` abuse.
- **`NextResponse.json(data, { status, headers })`**: Shorthand for a JSON response. Plain `Response.json()` also works.
- **`Cache-Control: s-maxage`**: Lets a CDN cache public responses. Never set it on user-specific responses.
- **Status codes**: 400 for bad query, 401 unauthenticated, 403 unauthorized, 404, 413 too large, 415 wrong type, 422 invalid body, 201 created, 204 no content.
- **`cookies()` / `headers()`**: Async in Next.js 15+. `cookies().set` is allowed in Route Handlers and Server Actions (not during Server Component rendering).
- **Upload**: Validates size and MIME type, generates a random key (never trust the uploaded file name), and stores the file in object storage rather than on the local disk. For large files, prefer **presigned URLs** so the browser uploads directly to storage.
- **Webhook**: Reads the **raw body** with `request.text()`, because signature verification fails on re-serialized JSON. The handler is **idempotent**, since providers retry deliveries.

### 7. Best Practices

- Keep handlers thin; put logic in a shared service or DAL.
- Validate every input (query, params, body, headers).
- Return consistent error shapes and correct status codes.
- Authenticate with cookies (same-site browser usage) or Bearer tokens (external clients).
- Add CORS headers explicitly only for origins that need them (`OPTIONS` handler).
- Rate-limit public endpoints.

### 8. Common Mistakes

- Calling your own Route Handlers from Server Components (an unnecessary network hop; call the service directly).
- Assuming `GET` handlers are cached (Next.js 14 behavior) or uncached (15+) without checking your version.
- Parsing JSON for webhooks that need raw-body signature checks.
- Trusting `file.name` or `file.type` without additional checks, or storing uploads in `public/`.
- Forgetting authorization on `DELETE`/`PATCH` endpoints.

### 9. Interview Tip

Explain **when** you'd choose a Route Handler (external clients, webhooks, non-React responses), show the **Web `Request`/`Response` model**, and mention the **Next.js 15 GET caching change**.

## Key Takeaways

- Route Handlers are `route.ts` files exporting HTTP-method functions using Web Request/Response APIs.
- Use them for webhooks, public APIs, file handling, and non-UI responses.
- GET handlers are uncached by default since Next.js 15.
- Validate, authenticate, and authorize every handler; verify webhook signatures with raw bodies.

## References

- [Next.js Docs: Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [Next.js Docs: route.js API reference](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [Next.js Docs: NextResponse](https://nextjs.org/docs/app/api-reference/functions/next-response)
- [MDN: Request](https://developer.mozilla.org/en-US/docs/Web/API/Request)
