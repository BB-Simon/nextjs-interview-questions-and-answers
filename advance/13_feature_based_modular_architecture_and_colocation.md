# Question 13: How Do You Structure a Large Next.js Application with Multiple Business Domains?

## Interview Question

A Next.js codebase has grown to 200+ routes and 15 developers across several business domains (catalog, checkout, accounts, admin). How would you structure it? Explain feature-based architecture, modular boundaries, the colocation pattern, and how to enforce boundaries. Would you consider a monorepo or multi-zones?

## Answer

### 1. Short Answer

Organize the code **by business feature (domain), not by technical type**. Keep `app/` as a **thin routing layer** that composes features. Each feature module (`src/features/checkout`) owns its components, server queries/commands, actions, schemas, hooks, and tests, and exposes a **small public API** (`index.ts` / `server.ts`). **Colocate** code with the route or feature that uses it; promote it to shared packages only when it's truly reused. **Enforce boundaries** with lint rules (`eslint-plugin-boundaries` or `import/no-restricted-paths`), `server-only` / `client-only` guards, and CODEOWNERS. At larger scale, use a **monorepo** (Turborepo/Nx with pnpm workspaces) for shared packages and, if teams need independent deployments, **Next.js Multi-Zones** to split the site into separately deployed apps under one domain.

### 2. Detailed Explanation

#### Type-based vs feature-based

```text
# Type-based (doesn't scale)          # Feature-based (scales)
src/components/  (500 files)          src/features/checkout/...
src/hooks/                            src/features/catalog/...
src/services/                         src/features/accounts/...
src/utils/                            src/shared/ui, src/shared/lib
```

Type-based structures scatter a single feature across many folders, which hurts ownership, makes deletion risky, and causes tangled imports.

#### Recommended structure

```text
src/
├── app/                                   # ROUTING ONLY: pages compose features
│   ├── (storefront)/
│   │   ├── layout.tsx
│   │   ├── products/[slug]/page.tsx       # imports from @/features/catalog
│   │   └── checkout/page.tsx              # imports from @/features/checkout
│   ├── (account)/account/orders/page.tsx
│   ├── (admin)/admin/...
│   └── api/webhooks/stripe/route.ts       # thin → features/checkout/server
├── features/
│   ├── catalog/
│   │   ├── components/                    # ProductCard, ProductGallery (server + client)
│   │   ├── server/
│   │   │   ├── queries.ts                 # DAL reads (server-only)
│   │   │   └── repository.ts
│   │   ├── actions.ts                     # 'use server'
│   │   ├── schemas.ts                     # Zod (shared)
│   │   ├── types.ts                       # DTOs
│   │   ├── index.ts                       # PUBLIC client-safe API
│   │   └── server.ts                      # PUBLIC server API
│   ├── checkout/ ...
│   └── accounts/ ...
├── shared/
│   ├── ui/                                # design system primitives (Button, Dialog)
│   ├── lib/                               # framework-agnostic utils (formatMoney)
│   └── server/                            # db client, auth/dal, logger, cache
└── proxy.ts
```

#### Colocation within routes

Route-specific code that isn't reused lives **next to the route** in private folders:

```text
app/(admin)/admin/reports/
├── page.tsx
├── _components/report-filters.tsx   # only used here
└── _lib/build-csv.ts
```

**Rule of three:** Keep code colocated; move it to `features/` when a second route in the same domain needs it, and to `shared/` when multiple domains need it.

### 3. Dependency Rules

```mermaid
flowchart TB
    App["app/ routes: composition only"] --> Features["features/*: public APIs only"]
    App --> Shared["shared/*"]
    Features --> Shared
    Features -.->|"forbidden: deep imports into another feature"| Other["features/other/internal"]
    Shared -.->|"forbidden"| Features
    subgraph FeatureInternals["Inside a feature"]
        Comp["components"] --> Types["types + schemas"]
        Actions["actions.ts"] --> ServerQ["server/*"]
        ServerQ --> Types
    end
```

**Explanation:** Dependencies point **downward only**: routes → features → shared. Features may use other features **only through their public API** (or better, through events or shared contracts), never by importing internals. Shared code never imports from features. Inside a feature, server code is isolated in `server/` and guarded by `server-only`.

### 4. Practical Example — Enforcing Boundaries

```ts
// src/features/catalog/index.ts — client-safe public API
export { ProductCard } from './components/product-card';
export { AddToCartButton } from './components/add-to-cart-button';
export type { ProductDTO } from './types';
```

```ts
// src/features/catalog/server.ts — server-only public API
import 'server-only';
export { getProductBySlug, listProductsByCategory } from './server/queries';
```

```tsx
// src/app/(storefront)/products/[slug]/page.tsx
import { notFound } from 'next/navigation';
import { getProductBySlug } from '@/features/catalog/server';
import { ProductCard } from '@/features/catalog';
import { RecommendedProducts } from '@/features/recommendations';

export default async function ProductPage(props: PageProps<'/products/[slug]'>) {
  const { slug } = await props.params;
  const product = await getProductBySlug(slug);
  if (!product) notFound();
  return (
    <>
      <ProductCard product={product} />
      <RecommendedProducts productId={product.id} />
    </>
  );
}
```

```js
// eslint.config.mjs (excerpt) — forbid deep imports across features
import boundaries from 'eslint-plugin-boundaries';

export default [
  {
    plugins: { boundaries },
    settings: {
      'boundaries/elements': [
        { type: 'app', pattern: 'src/app/**' },
        { type: 'feature', pattern: 'src/features/*', capture: ['feature'] },
        { type: 'shared', pattern: 'src/shared/**' },
      ],
    },
    rules: {
      'boundaries/element-types': ['error', {
        default: 'disallow',
        rules: [
          { from: 'app', allow: ['feature', 'shared'] },
          { from: 'feature', allow: ['shared', ['feature', { feature: '${from.feature}' }]] },
          { from: 'shared', allow: ['shared'] },
        ],
      }],
      'boundaries/entry-point': ['error', {
        default: 'disallow',
        rules: [{ target: ['feature'], allow: ['index.ts', 'server.ts'] }],
      }],
    },
  },
];
```

```text
# .github/CODEOWNERS
/src/features/checkout/   @acme/checkout-team
/src/features/catalog/    @acme/catalog-team
/src/shared/ui/           @acme/design-system
```

### 5. Code Explanation

- **Two public entry points** per feature: `index.ts` (client-safe exports) and `server.ts` (server-only). This prevents accidentally pulling server code into client bundles through a shared barrel.
- **Route file** composes features without knowing their internals.
- **ESLint boundaries**: `app` can use features and shared code; features can use shared code and **their own** internals; cross-feature imports must go through entry points (or are disallowed entirely, depending on policy).
- **CODEOWNERS**: Pull requests touching a feature require review from the owning team.

### 6. Scaling Further: Monorepo and Multi-Zones

```mermaid
flowchart TB
    subgraph Mono["Monorepo: pnpm + Turborepo"]
        Web["apps/storefront: Next.js"]
        Admin["apps/admin: Next.js"]
        Docs["apps/docs: Next.js"]
        UI["packages/ui"]
        Cfg["packages/config: eslint, tsconfig"]
        Contracts["packages/contracts: Zod schemas, API types"]
    end
    Web --> UI
    Admin --> UI
    Web --> Contracts
    Admin --> Contracts

    Domain["shop.example.com"] --> RW{"Multi-Zones routing"}
    RW -->|"/"| Web
    RW -->|"/admin/*"| Admin
    RW -->|"/docs/*"| Docs
```

**Explanation:** A monorepo lets several Next.js apps share UI, configuration, and contracts with cached builds (Turborepo/Nx). **Multi-Zones** serve them under a single domain: each app owns a path prefix (`basePath`/`assetPrefix`) and they're stitched together with rewrites. Teams deploy independently. Navigating **between zones** is a hard navigation, so split along natural boundaries (storefront vs admin), not inside a single user flow.

**When to split into zones:** independent release cadence, very large build times, different scaling or security profiles (admin behind VPN). **When not to:** a single team, or tightly coupled flows that need client-side navigation.

### 7. Best Practices

- Feature folders mirror **business capabilities** and team ownership.
- `app/` stays thin; avoid business logic in `page.tsx`.
- Colocate first, extract later (rule of three).
- Separate client-safe and server-only public APIs.
- Automate boundary enforcement in CI; documentation alone doesn't hold.
- Track build time and bundle size per feature as the app grows.

### 8. Common Mistakes

- Giant `components/` and `utils/` folders with no ownership.
- Barrel files that re-export server and client code together (bundle bloat, `server-only` errors).
- Cross-feature imports of internals, creating hidden coupling.
- Premature micro-frontends or multi-zones that add operational complexity without team need.

### 9. Interview Tip

Present **feature-based structure + thin `app/` + enforced boundaries** as the default, and **monorepo / multi-zones** as scaling options with clear triggers (team autonomy, build time, deployment independence). Mention the hard-navigation cost between zones.

## Key Takeaways

- Organize by business feature; keep `app/` as composition and routing.
- Colocate code with its route or feature; extract only when reused.
- Enforce boundaries with lint rules, `server-only`, and CODEOWNERS.
- Use monorepos for shared packages and Multi-Zones for independently deployed sections.

## References

- [Next.js Docs: Project Structure and Colocation](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js Docs: Multi-Zones](https://nextjs.org/docs/app/guides/multi-zones)
- [Turborepo: Next.js guide](https://turborepo.com/docs/guides/frameworks/nextjs)
- [eslint-plugin-boundaries](https://github.com/javierbrea/eslint-plugin-boundaries)
