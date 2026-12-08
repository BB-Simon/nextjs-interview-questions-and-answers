# Question 17: How Do You Protect Routes and Implement Role-Based Access Control? What Is the Role of Proxy (Middleware)?

## Interview Question

What is `proxy.ts` (formerly `middleware.ts`)? How do you use it for route protection, and why isn't it sufficient on its own? How would you implement role-based access control (RBAC) in a Next.js app?

## Answer

### 1. Short Answer

**`proxy.ts`** (called **`middleware.ts`** before Next.js 16) runs **before a request is routed**. It can redirect, rewrite, set headers and cookies, or return a response early. It's ideal for **optimistic** checks such as "no session cookie → redirect to `/login`," locale detection, A/B rewrites, and security headers. It must **not** be your only authorization layer, because it runs before rendering, it can be misconfigured by matchers, and it can't safely do deep permission checks. **Real authorization belongs in the Data Access Layer**, which is called by every Server Component, Server Action, and Route Handler. RBAC is implemented as a **permission map** checked in that layer.

### 2. Detailed Explanation

#### Middleware → Proxy: version history

| Version | File | Runtime | Notes |
|---|---|---|---|
| Next.js 12–14 | `middleware.ts` | Edge only | `export function middleware()` |
| Next.js 15.5 | `middleware.ts` | Edge (default) or **Node.js** (stable) | `export const config = { runtime: 'nodejs' }` |
| **Next.js 16** | **`proxy.ts`** | **Node.js** | `export function proxy()`. `middleware.ts` is **deprecated** (still supported for Edge use cases) |

The rename to "proxy" clarifies its purpose: a network boundary in front of the app (like a reverse proxy), not general-purpose Express-style middleware.

#### Why proxy alone is not enough

1. **Matcher gaps**: A missed path pattern leaves routes unprotected.
2. **Server Actions** are POST requests to page URLs. Relying on page-path matching to protect actions is fragile.
3. **Partial rendering**: Layouts don't re-run on navigation, so checks there aren't reliable either.
4. **Defense in depth**: In 2025, CVE-2025-29927 showed that middleware could be bypassed through a crafted internal header in vulnerable versions. Apps that only checked auth in middleware were exposed. Data-layer checks would have prevented access.
5. **Performance**: Proxy runs on every matched request (including prefetches). Database lookups there add latency everywhere.

#### Layers of protection

| Layer | Check | Purpose |
|---|---|---|
| `proxy.ts` | Session cookie exists / token signature valid | Fast redirects, better UX |
| Page / layout | `verifySession()` | Prevent rendering protected UI |
| **DAL / service** | Session + role/permission + ownership | **Authoritative** security |
| Server Actions / Route Handlers | Same DAL checks | Protect mutations and APIs |
| Database | Row-level security (optional) | Last line of defense |

### 3. Architecture

```mermaid
flowchart LR
    Req["Request /admin/users"] --> Proxy{"proxy.ts: session cookie present?"}
    Proxy -->|"no"| Login["Redirect to /login?next=/admin/users"]
    Proxy -->|"yes"| Page["Server Component page"]
    Page --> DAL{"DAL: requirePermission users:read"}
    DAL -->|"no session"| Login
    DAL -->|"lacks permission"| Forbidden["403 UI or notFound"]
    DAL -->|"allowed"| Data[("Database query scoped to tenant")]
    Action["Server Action deleteUser"] --> DAL2{"DAL: requirePermission users:delete"}
    DAL2 -->|"allowed"| Data
```

**Explanation:** The proxy only does a cheap presence check so anonymous users are redirected early. The authoritative decision happens in the DAL right before the data is touched, and it applies equally to page renders and Server Actions, even if a request bypasses the proxy or the UI.

### 4. Practical Example

#### A) `proxy.ts` — optimistic redirect

```ts
// proxy.ts (project root or src/)
import { NextRequest, NextResponse } from 'next/server';

const PUBLIC_PATHS = ['/login', '/signup', '/forgot-password'];

export function proxy(request: NextRequest) {
  const { pathname, search } = request.nextUrl;
  const hasSession = request.cookies.has('session');
  const isPublic = PUBLIC_PATHS.some((p) => pathname.startsWith(p));

  if (!hasSession && !isPublic) {
    const url = new URL('/login', request.url);
    url.searchParams.set('next', pathname + search);
    return NextResponse.redirect(url);
  }

  if (hasSession && isPublic) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
  }

  return NextResponse.next();
}

export const config = {
  // Skip static files, images, and API routes (which do their own auth)
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico|.*\\.(?:png|jpg|svg|webp)$).*)'],
};
```

#### B) RBAC permission model

```ts
// lib/auth/permissions.ts
export const ROLES = ['viewer', 'editor', 'admin'] as const;
export type Role = (typeof ROLES)[number];

export type Permission =
  | 'posts:read'
  | 'posts:write'
  | 'posts:delete'
  | 'users:read'
  | 'users:manage';

const ROLE_PERMISSIONS: Record<Role, readonly Permission[]> = {
  viewer: ['posts:read'],
  editor: ['posts:read', 'posts:write'],
  admin: ['posts:read', 'posts:write', 'posts:delete', 'users:read', 'users:manage'],
};

export function hasPermission(role: Role, permission: Permission) {
  return ROLE_PERMISSIONS[role].includes(permission);
}
```

```ts
// lib/auth/dal.ts
import 'server-only';
import { cache } from 'react';
import { redirect, forbidden } from 'next/navigation';
import { getSessionUser } from './session';
import { hasPermission, type Permission, type Role } from './permissions';

export const verifySession = cache(async () => {
  const user = await getSessionUser();
  if (!user) redirect('/login');
  return { userId: user.id, role: user.role as Role, tenantId: user.tenantId };
});

export async function requirePermission(permission: Permission) {
  const session = await verifySession();
  if (!hasPermission(session.role, permission)) {
    forbidden(); // experimental (authInterrupts); alternatively notFound() or throw
  }
  return session;
}
```

```ts
// lib/services/posts.ts
import 'server-only';
import { db } from '@/lib/db';
import { requirePermission } from '@/lib/auth/dal';

export async function deletePost(postId: string) {
  const session = await requirePermission('posts:delete');
  // Ownership/tenant scoping: never trust the ID alone
  const result = await db.post.deleteMany({ where: { id: postId, tenantId: session.tenantId } });
  if (result.count === 0) throw new Error('Post not found');
}
```

```ts
// app/admin/posts/actions.ts
'use server';
import { revalidatePath } from 'next/cache';
import { deletePost } from '@/lib/services/posts';

export async function deletePostAction(postId: string) {
  await deletePost(postId);  // authorization enforced inside the service
  revalidatePath('/admin/posts');
}
```

#### C) Role-aware UI (convenience only, not security)

```tsx
// app/admin/posts/page.tsx
import { requirePermission } from '@/lib/auth/dal';
import { hasPermission } from '@/lib/auth/permissions';
import { listPosts } from '@/lib/services/posts';
import { DeleteButton } from './delete-button';

export default async function AdminPostsPage() {
  const session = await requirePermission('posts:read');
  const posts = await listPosts(session.tenantId);
  const canDelete = hasPermission(session.role, 'posts:delete');

  return (
    <ul>
      {posts.map((p) => (
        <li key={p.id}>
          {p.title} {canDelete && <DeleteButton postId={p.id} />}
        </li>
      ))}
    </ul>
  );
}
```

### 5. Code Explanation

- **`proxy` function**: Uses only `request.cookies.has('session')`, with no DB lookup, so it stays fast. It preserves the original destination in `next` (validate this on the login page to avoid **open redirects**: only allow relative paths).
- **`matcher`**: Excludes static assets and API routes. Route Handlers perform their own auth because they return JSON, not redirects.
- **Permission map**: Roles map to granular permissions. Code checks **permissions**, not role names, so adding a role doesn't require code changes everywhere.
- **`requirePermission`**: Single entry point for authorization. `forbidden()` renders `forbidden.tsx` with a 403 (experimental; requires `experimental.authInterrupts`). Without it, use `notFound()` (hides existence) or throw.
- **Service-level enforcement**: `deletePost` checks the permission **and** scopes by `tenantId`. Even an admin can't delete another tenant's post via a crafted ID (this prevents IDOR).
- **UI hiding**: `canDelete` hides the button for UX only; the action is still protected server-side.

### 6. Best Practices

- Use `proxy.ts` for **optimistic** redirects, headers, rewrites, and i18n, and keep it fast (no heavy DB calls).
- Enforce authorization in the **DAL/service layer** for every read and write.
- Check **ownership/tenancy**, not just role.
- Use permission-based checks over role-name checks.
- Keep Next.js updated for security patches.

### 7. Common Mistakes

- Treating the proxy matcher as the security boundary.
- Hiding admin buttons without protecting the action.
- Checking auth in `layout.tsx` only.
- Using `middleware.ts` in a new Next.js 16 project (deprecated) or expecting `proxy.ts` to run on the Edge runtime.
- Open redirects via an unvalidated `next` parameter.

### 8. Interview Tip

Say clearly: **"Proxy is for optimistic checks and routing; authorization lives in the data layer."** Mention the Next.js 16 rename and the 2025 middleware bypass CVE as a real-world reason for defense in depth.

## Key Takeaways

- `proxy.ts` (Next.js 16) replaces `middleware.ts` and runs before routing on the Node.js runtime.
- Use it for fast redirects, rewrites, and headers, not as the only authorization layer.
- Implement RBAC as permission maps checked in a server-only DAL.
- Always scope data access by ownership or tenant to prevent IDOR.

## References

- [Next.js Docs: proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [Next.js Docs: Authentication — Authorization](https://nextjs.org/docs/app/guides/authentication#authorization)
- [Next.js Docs: forbidden](https://nextjs.org/docs/app/api-reference/functions/forbidden)
- [Next.js Blog: CVE-2025-29927 postmortem](https://nextjs.org/blog/cve-2025-29927)
- [OWASP: Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
