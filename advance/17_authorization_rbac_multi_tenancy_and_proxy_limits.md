# Question 17: How Do You Design Authorization for a Multi-Tenant Next.js Application, and Why Isn't Proxy Enough?

## Interview Question

Design authorization for a B2B SaaS built with Next.js where users can belong to multiple organizations with different roles. How do you implement RBAC and permission-based authorization, tenant isolation, and protection against authorization bypass (IDOR, Server Action abuse)? Why is `proxy.ts`/middleware insufficient, and how do you secure database access from Server Components?

## Answer

### 1. Short Answer

Authorization must be **enforced at the data boundary**, on every read and write, with **tenant context derived from the server-side session**, never from client input alone:

- **Model**: `User ↔ Membership(orgId, role) ↔ Organization`. Roles map to **permissions** (`invoice:read`, `member:invite`). Optionally add **attribute/relationship checks** (ownership, project membership) for finer control (ABAC/ReBAC).
- **Tenant resolution**: From the URL (`/org/[orgSlug]/…` or subdomain), validated against the user's memberships on the server.
- **Enforcement**: A **DAL** function `authorize(permission, resource?)` called by every Server Component query, Server Action, and Route Handler. **All queries include `org_id`**, and optionally **Postgres Row-Level Security (RLS)** acts as a second line of defense.
- **Proxy** is only an optimistic gate (redirect if logged out, rewrite subdomains). It can't be the authority because it runs before routing, can be bypassed through other entry points (Server Actions, Route Handlers, misconfigured matchers, framework bugs such as CVE-2025-29927), and doesn't know which data is being accessed.

### 2. Detailed Explanation

#### Authorization models

| Model | Description | Use |
|---|---|---|
| RBAC | Role → permissions | Most B2B apps (owner, admin, member, viewer) |
| Permission-based | Check fine-grained permissions, not role names | Allows adding roles without code changes |
| ABAC | Rules on attributes (`invoice.amount < approvalLimit`) | Approval flows, compliance |
| ReBAC | Relationships graph (`user is editor of doc`) | Docs/projects sharing (Zanzibar-style; e.g. OpenFGA, SpiceDB) |

#### Common bypass vectors in Next.js

1. **IDOR**: `deleteInvoice(invoiceId)` without checking that the invoice belongs to the caller's org.
2. **Server Action abuse**: Actions are public POST endpoints. Hiding a button doesn't protect the action.
3. **Trusting client-sent `orgId`**: Clients can send any org ID.
4. **Layout-only checks**: Layouts don't re-render on navigation; actions don't run layouts at all.
5. **Proxy-only checks**: Matcher gaps, other entry points, and framework-level bypass bugs.
6. **Data leaks via props**: Returning full records to Client Components.
7. **Cache leaks**: Tenant data in shared caches keyed without the tenant ID.

### 3. Architecture

```mermaid
flowchart TB
    Req["Request /org/acme/invoices or Server Action POST"] --> Proxy["proxy.ts: session cookie present? subdomain rewrite"]
    Proxy --> Entry["Server Component, Server Action, or Route Handler"]
    Entry --> Ctx["getTenantContext orgSlug: load membership from session user"]
    Ctx -->|"not a member"| Deny404["notFound: hide org existence"]
    Ctx --> Authz{"can role, permission, resource?"}
    Authz -->|"deny"| Deny403["forbidden or error result"]
    Authz -->|"allow"| Repo["Repository query WHERE org_id = ctx.orgId"]
    Repo --> RLS[("PostgreSQL with RLS: app.org_id session variable")]
    Repo --> DTO["Map to DTO"]
    DTO --> Entry
```

**Explanation:** Whatever the entry point, the code resolves the tenant from the **session's memberships**, checks the permission (and resource attributes), and only then runs queries that are **always scoped by `org_id`**. RLS in the database enforces the same rule again, so even a forgotten `WHERE` clause can't leak another tenant's rows.

### 4. Practical Example

#### Permission model

```ts
// src/shared/server/authz/policy.ts
export type Role = 'owner' | 'admin' | 'member' | 'viewer';
export type Permission =
  | 'invoice:read' | 'invoice:create' | 'invoice:approve' | 'invoice:delete'
  | 'member:read' | 'member:invite' | 'member:remove' | 'billing:manage';

const matrix: Record<Role, ReadonlySet<Permission>> = {
  owner: new Set(['invoice:read', 'invoice:create', 'invoice:approve', 'invoice:delete', 'member:read', 'member:invite', 'member:remove', 'billing:manage']),
  admin: new Set(['invoice:read', 'invoice:create', 'invoice:approve', 'member:read', 'member:invite']),
  member: new Set(['invoice:read', 'invoice:create', 'member:read']),
  viewer: new Set(['invoice:read', 'member:read']),
};

export function roleCan(role: Role, p: Permission) {
  return matrix[role].has(p);
}

// ABAC rule example: approval limits
export function canApproveInvoice(ctx: { role: Role; approvalLimitCents: number }, invoice: { amountCents: number; createdBy: string }, userId: string) {
  return roleCan(ctx.role, 'invoice:approve') && invoice.amountCents <= ctx.approvalLimitCents && invoice.createdBy !== userId; // no self-approval
}
```

#### Tenant context (DAL)

```ts
// src/shared/server/authz/tenant.ts
import 'server-only';
import { cache } from 'react';
import { notFound, forbidden } from 'next/navigation';
import { verifySession } from '@/shared/server/auth/session';
import { db } from '@/shared/server/db';
import { roleCan, type Permission, type Role } from './policy';

export type TenantContext = { userId: string; orgId: string; role: Role; approvalLimitCents: number };

export const getTenantContext = cache(async (orgSlug: string): Promise<TenantContext> => {
  const { userId } = await verifySession();
  const membership = await db.query.memberships.findFirst({
    where: (m, { and, eq }) => and(eq(m.userId, userId), eq(m.orgSlug, orgSlug), eq(m.status, 'active')),
    columns: { orgId: true, role: true, approvalLimitCents: true },
  });
  if (!membership) notFound(); // don't reveal that the org exists
  return { userId, ...membership } as TenantContext;
});

export async function authorize(orgSlug: string, permission: Permission) {
  const ctx = await getTenantContext(orgSlug);
  if (!roleCan(ctx.role, permission)) forbidden(); // experimental authInterrupts; or throw/notFound
  return ctx;
}
```

#### Repository always scoped + RLS defense in depth

```ts
// src/features/invoices/server/repository.ts
import 'server-only';
import { and, eq } from 'drizzle-orm';
import { withTenant } from '@/shared/server/db/with-tenant';
import { invoices } from '@/shared/server/db/schema';

export function invoiceRepo(orgId: string) {
  return {
    byId: (id: string) =>
      withTenant(orgId, (tx) =>
        tx.select().from(invoices).where(and(eq(invoices.id, id), eq(invoices.orgId, orgId))).limit(1),
      ).then((r) => r[0] ?? null),
    remove: (id: string) =>
      withTenant(orgId, (tx) => tx.delete(invoices).where(and(eq(invoices.id, id), eq(invoices.orgId, orgId)))),
  };
}
```

```ts
// src/shared/server/db/with-tenant.ts — sets the RLS context per transaction
import 'server-only';
import { sql } from 'drizzle-orm';
import { db, type Tx } from './client';

export function withTenant<T>(orgId: string, fn: (tx: Tx) => Promise<T>) {
  return db.transaction(async (tx) => {
    await tx.execute(sql`SELECT set_config('app.org_id', ${orgId}, true)`); // transaction-local
    return fn(tx);
  });
}
```

```sql
-- RLS policy (the app connects as a non-owner role without BYPASSRLS)
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoices
  USING (org_id = current_setting('app.org_id', true)::uuid)
  WITH CHECK (org_id = current_setting('app.org_id', true)::uuid);
```

#### Server Action using it

```ts
// src/app/org/[orgSlug]/invoices/actions.ts
'use server';

import { z } from 'zod';
import { updateTag } from 'next/cache';
import { authorize } from '@/shared/server/authz/tenant';
import { invoiceRepo } from '@/features/invoices/server/repository';
import { audit } from '@/shared/server/audit';

export async function deleteInvoiceAction(orgSlug: string, invoiceId: string) {
  const ctx = await authorize(orgSlug, 'invoice:delete'); // tenant from session memberships
  const id = z.string().uuid().parse(invoiceId);

  const invoice = await invoiceRepo(ctx.orgId).byId(id);
  if (!invoice) return { ok: false as const, error: 'Not found' }; // also covers cross-tenant IDs
  if (invoice.status === 'paid') return { ok: false as const, error: 'Paid invoices cannot be deleted' };

  await invoiceRepo(ctx.orgId).remove(id);
  await audit({ orgId: ctx.orgId, actorId: ctx.userId, action: 'invoice.delete', target: id });
  updateTag(`org:${ctx.orgId}:invoices`);
  return { ok: true as const };
}
```

### 5. Code Explanation

- **Permission matrix**: Code checks permissions, not role names. `canApproveInvoice` shows an **ABAC** rule (limit + no self-approval).
- **`getTenantContext`**: Derives `orgId` from the **session user's active membership** for the requested slug. A user who isn't a member gets `notFound()`, which avoids revealing which orgs exist.
- **`authorize`**: Single choke point used by pages, actions, and route handlers.
- **Repository factory `invoiceRepo(orgId)`**: Every query is tenant-scoped by construction. Passing an ID from another org returns `null` (IDOR-safe).
- **RLS**: `set_config(..., true)` scopes the setting to the transaction, which is safe with pooled connections. `FORCE ROW LEVEL SECURITY` applies policies even to the table owner, and the app role must not have `BYPASSRLS`.
- **Action**: Validates input, checks business rules, writes an audit log, and invalidates tenant-scoped caches. Cache tags include `orgId` so tenants never share entries.

### 6. Securing Database Access from Server Components

- Server Components **can** query the DB directly. Route all queries through the DAL/repositories so authorization can't be forgotten.
- Mark data modules `server-only`; never pass the DB client or raw rows to Client Components.
- Use **least-privilege DB roles** (no DDL rights for the app user; separate migration user).
- Use **parameterized queries** only (ORM or tagged templates).
- Consider React **taint APIs** to block sensitive objects from reaching the client.
- Include tenant IDs in **all cache keys and tags**.

### 7. Why Proxy Is Not Sufficient — Summary

| Proxy limitation | Consequence |
|---|---|
| Runs before routing; doesn't know which record is accessed | Can't check ownership or tenant of a resource |
| Matchers can miss paths | Silent gaps |
| Server Actions/Route Handlers are separate entry points | Bypass if only pages are matched |
| Framework vulnerabilities (CVE-2025-29927) | Bypass of middleware-only auth |
| Must be fast (runs on every request and prefetch) | Can't afford DB-heavy authorization |

### 8. Common Mistakes

- `orgId` taken from a form field or query string without membership verification.
- Role checks in UI only.
- Missing `org_id` in a single query (prevented structurally by repository factories and RLS).
- Shared caches without tenant in key.
- Admin "impersonation" without audit logging.

### 9. Interview Tip

State the principle **"authorize at the data boundary, derive tenant from the session, scope every query,"** then show **defense in depth**: proxy (UX), DAL (authority), repository scoping (structure), RLS (database), audit logs (accountability).

## Key Takeaways

- Model users, memberships, and roles; check permissions (plus attributes) in a server-only DAL.
- Derive tenant context from the session's memberships; never trust client-supplied tenant IDs.
- Scope every query by tenant and add Postgres RLS as defense in depth.
- Proxy is an optimistic UX gate, not an authorization layer.

## References

- [Next.js Docs: Authentication — Authorization](https://nextjs.org/docs/app/guides/authentication#authorization)
- [Next.js Docs: Data Security](https://nextjs.org/docs/app/guides/data-security)
- [PostgreSQL: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [OWASP: Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Next.js Blog: CVE-2025-29927](https://nextjs.org/blog/cve-2025-29927)
