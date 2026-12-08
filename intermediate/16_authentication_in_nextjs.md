# Question 16: How Do You Implement Authentication in Next.js?

## Interview Question

What is the difference between authentication and authorization? How would you implement authentication in a Next.js App Router application, and how do sessions, cookies, and JWTs fit in?

## Answer

### 1. Short Answer

- **Authentication** answers *"Who are you?"* (verifying identity: password, OAuth, passkey, magic link).
- **Authorization** answers *"What are you allowed to do?"* (permissions: roles, ownership, tenant membership).

In Next.js, authentication typically involves:

1. A **sign-in flow** (Server Action or OAuth callback Route Handler) that verifies credentials.
2. **Session management**: the server stores session state in a **database** (session ID in a cookie) or in a **signed/encrypted JWT** in an **HttpOnly, Secure, SameSite** cookie.
3. **Reading the session on the server** (`cookies()`) in a **Data Access Layer** used by Server Components, Server Actions, and Route Handlers.
4. **Optimistic checks in `proxy.ts`** for fast redirects, with real authorization checks close to the data.

In practice, most teams use a library such as **Auth.js (NextAuth)**, **Better Auth**, **Clerk**, **WorkOS**, or **Supabase Auth**, but you must understand the underlying model.

### 2. Detailed Explanation

#### Session strategies

| | Database sessions | Stateless JWT sessions |
|---|---|---|
| Cookie contains | Random session ID | Signed (and ideally encrypted) token with claims |
| Server lookup per request | Yes (DB/Redis) | No (verify signature) |
| Revocation (logout everywhere, ban user) | Easy: delete row | Hard: needs short expiry + denylist/refresh tokens |
| Data freshness (role changes) | Immediate | Stale until token refresh |
| Scaling | Needs a shared session store | Stateless, easy |
| Typical choice | Most web apps (with Redis for speed) | Edge-heavy apps, service-to-service |

#### Cookie security attributes

| Attribute | Purpose |
|---|---|
| `HttpOnly` | JS can't read the cookie, which mitigates token theft via XSS |
| `Secure` | Only sent over HTTPS |
| `SameSite=Lax` | Not sent on cross-site subresource/POST requests, which mitigates CSRF |
| `Path=/` | Sent for all routes |
| `Max-Age` / `Expires` | Session lifetime |

**Never** store session tokens in `localStorage`: any XSS can read them.

### 3. Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser"]
        Form["Login form"]
        Cookie["HttpOnly session cookie"]
    end

    subgraph Next["Next.js Server"]
        Proxy["proxy.ts - optimistic check: cookie present? redirect to /login"]
        Login["Server Action: login"]
        DAL["Data Access Layer: verifySession + authorization"]
        Pages["Server Components"]
        Actions["Server Actions"]
        API["Route Handlers"]
    end

    subgraph Stores["Storage"]
        Users[("Users table: password hashes")]
        Sessions[("Session store: DB or Redis")]
    end

    Form -->|"email + password"| Login
    Login -->|"verify hash"| Users
    Login -->|"create session"| Sessions
    Login -->|"Set-Cookie HttpOnly Secure SameSite"| Cookie
    Cookie -->|"sent with every request"| Proxy
    Proxy --> Pages
    Pages --> DAL
    Actions --> DAL
    API --> DAL
    DAL -->|"validate session"| Sessions
```

**Explanation:** The login action verifies credentials and creates a session, then sets an HttpOnly cookie. On every later request, `proxy.ts` can do a cheap "is there a session cookie?" check for redirects. The authoritative check happens in the Data Access Layer, which every Server Component, Server Action, and Route Handler calls before touching data.

### 4. Practical Example — Database Sessions from Scratch

```ts
// lib/auth/session.ts
import 'server-only';
import { cookies } from 'next/headers';
import { randomBytes, createHash } from 'node:crypto';
import { db } from '@/lib/db';

const COOKIE = 'session';
const MAX_AGE_SEC = 60 * 60 * 24 * 7; // 7 days

function hashToken(token: string) {
  return createHash('sha256').update(token).digest('hex'); // store only the hash in DB
}

export async function createSession(userId: string) {
  const token = randomBytes(32).toString('base64url');
  const expiresAt = new Date(Date.now() + MAX_AGE_SEC * 1000);

  await db.session.create({ data: { id: hashToken(token), userId, expiresAt } });

  (await cookies()).set(COOKIE, token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    path: '/',
    expires: expiresAt,
  });
}

export async function getSessionUser() {
  const token = (await cookies()).get(COOKIE)?.value;
  if (!token) return null;

  const session = await db.session.findUnique({
    where: { id: hashToken(token) },
    select: { expiresAt: true, user: { select: { id: true, email: true, role: true } } },
  });
  if (!session || session.expiresAt < new Date()) return null;
  return session.user;
}

export async function deleteSession() {
  const store = await cookies();
  const token = store.get(COOKIE)?.value;
  if (token) await db.session.deleteMany({ where: { id: hashToken(token) } });
  store.delete(COOKIE);
}
```

```ts
// lib/auth/dal.ts — Data Access Layer entry point
import 'server-only';
import { cache } from 'react';
import { redirect } from 'next/navigation';
import { getSessionUser } from './session';

export const verifySession = cache(async () => {
  const user = await getSessionUser();
  if (!user) redirect('/login');
  return { userId: user.id, role: user.role };
});
```

```ts
// app/login/actions.ts
'use server';

import { z } from 'zod';
import { verify } from '@node-rs/argon2';
import { redirect } from 'next/navigation';
import { db } from '@/lib/db';
import { createSession, deleteSession } from '@/lib/auth/session';

const LoginSchema = z.object({ email: z.string().email(), password: z.string().min(1) });

export async function login(_: unknown, formData: FormData) {
  const parsed = LoginSchema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { error: 'Invalid email or password.' };

  const user = await db.user.findUnique({
    where: { email: parsed.data.email.toLowerCase() },
    select: { id: true, passwordHash: true },
  });

  // Same generic message for unknown email and wrong password (no user enumeration)
  const ok = user ? await verify(user.passwordHash, parsed.data.password) : false;
  if (!user || !ok) return { error: 'Invalid email or password.' };

  await createSession(user.id);
  redirect('/dashboard');
}

export async function logout() {
  await deleteSession();
  redirect('/login');
}
```

```tsx
// app/dashboard/page.tsx
import { verifySession } from '@/lib/auth/dal';
import { getDashboardData } from '@/lib/dal/dashboard';

export default async function Dashboard() {
  const { userId } = await verifySession(); // authoritative check
  const data = await getDashboardData(userId);
  return <h1>Welcome back. You have {data.openTasks} open tasks.</h1>;
}
```

### 5. Code Explanation

- **Random 256-bit token**: Unguessable session identifier. Only its **SHA-256 hash** is stored, so a database leak doesn't expose usable tokens.
- **Cookie options**: `httpOnly`, `secure`, `sameSite: 'lax'`, and an explicit expiry are the standard secure defaults.
- **`getSessionUser`**: Looks up the hashed token, checks expiry, and returns minimal user info.
- **`verifySession` with `React.cache`**: Called by many components in one request but queries the DB once. It redirects unauthenticated users.
- **Login action**: Validates input, uses a constant generic error to prevent account enumeration, verifies an **Argon2** hash, creates the session, and redirects. Add rate limiting in production.
- **Dashboard**: Calls `verifySession()` directly, not relying on `proxy.ts` or the layout.

### 6. Using a Library (Auth.js example sketch)

```ts
// auth.ts
import NextAuth from 'next-auth';
import GitHub from 'next-auth/providers/github';

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [GitHub],
  session: { strategy: 'database' }, // with an adapter (Prisma/Drizzle)
});

// app/api/auth/[...nextauth]/route.ts
// export const { GET, POST } = handlers;
```

Libraries handle OAuth flows, CSRF tokens, account linking, and session rotation. You still need DAL-level authorization.

### 7. Best Practices

- Use a **proven library** or provider unless you have strong reasons not to.
- Store sessions in **HttpOnly, Secure, SameSite** cookies, never in localStorage.
- Perform authorization checks in the **DAL**, close to the data, in every Server Component, Action, and Route Handler.
- Hash passwords with **Argon2id** or **bcrypt**; rate-limit login attempts.
- Rotate the session on privilege changes (login, role change) to prevent session fixation.

### 8. Common Mistakes

- Relying on `proxy.ts`/middleware as the **only** protection.
- Checking auth in a layout and assuming child pages and actions are protected.
- Storing JWTs in localStorage.
- Revealing whether an email exists ("user not found" vs "wrong password").
- Putting full user objects (with password hashes) into Client Component props.

### 9. Interview Tip

Start with the **authn vs authz** definitions, then describe the **cookie → DAL → data** flow and the **proxy-is-optimistic-only** principle. Mention trade-offs between DB sessions and JWTs, particularly revocation.

## Key Takeaways

- Authentication verifies identity; authorization checks permissions.
- Use HttpOnly, Secure, SameSite cookies for session tokens.
- Database sessions are easy to revoke; JWTs avoid lookups but are hard to revoke.
- Verify sessions in a Data Access Layer used by all server entry points.

## References

- [Next.js Docs: Authentication](https://nextjs.org/docs/app/guides/authentication)
- [Next.js Docs: Data Security](https://nextjs.org/docs/app/guides/data-security)
- [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [Auth.js Documentation](https://authjs.dev/)
