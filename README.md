# Next.js Interview Questions & Answers

A Next.js interview preparation library for **Junior, Mid-Level, and Senior** Frontend and Full-Stack Engineer interviews.

This library aims to do more than list questions with one-line answers. Each question has its own file with a full explanation: what the concept is, why it exists, how Next.js implements it internally, realistic TypeScript code with line-by-line explanations, Mermaid architecture diagrams, best practices, common mistakes, and tips for answering confidently in an interview.

> **Version baseline:** Content targets the **Next.js 16** line (latest stable at the time of writing: 16.5) with the **App Router** and **React 19.2**. Version-specific behavior is called out explicitly throughout, including the Next.js 14 → 15 → 16 caching changes, `middleware.ts` → `proxy.ts`, async `params`, Cache Components / `'use cache'` (opt-in in 16 and announced as the default for Next.js 17), `revalidateTag(tag, profile)` and `updateTag`, `next/image` `priority` → `preload`, and Turbopack as the default bundler. Experimental APIs are labeled as such. Always check the official docs for your exact version.

---

## PDF Downloads

- [Basic — Junior Developer](./pdf/basic.pdf)
- [Intermediate — Mid-Level Developer](./pdf/intermediate.pdf)
- [Advanced — Senior Developer](./pdf/advanced.pdf)

Each book contains every question of its level, complete and unabridged, with syntax-highlighted code, rendered diagrams, a clickable table of contents, and PDF bookmarks.

To regenerate them after editing the Markdown (requires Node.js 20+):

```bash
npm install
npx playwright install chromium   # first time only
npm run pdf:all                   # or pdf:basic, pdf:intermediate, pdf:advanced
```

The generator lives in `scripts/` and is built on Playwright (Chromium), markdown-it, Shiki and Mermaid. Every run checks that all questions, code blocks, diagrams, links and source text lines made it into the PDF, and exits with an error if anything is missing.

---

## Learning Objectives

After working through this library you should be able to:

- Explain **what Next.js is**, how it differs from React, and how the **App Router** works.
- Choose the right **rendering strategy** (static, ISR, dynamic, streaming, Partial Prerendering, CSR) for each part of a page.
- Use **React Server Components** and **Client Components** correctly, and explain the **RSC Payload / Flight protocol**, **hydration**, and **streaming** internals.
- Fetch, cache, and revalidate data correctly across **Request Memoization, the Data Cache, the Full Route Cache, the Router Cache, CDN, and Redis**.
- Build secure mutations and APIs with **Server Actions** and **Route Handlers**.
- Design **authentication and authorization** (sessions, JWT, OAuth/OIDC, RBAC, multi-tenancy) and defend against **CSRF, XSS, SQL injection, SSRF**, and abuse.
- Apply **design patterns** (DAL, Repository, Service, BFF, Adapter, Factory, DI, feature-based architecture, compound components, providers).
- Optimize **performance** (Core Web Vitals, bundles, images, runtimes, connection pooling) and run Next.js **at scale** with observability.
- Answer **system design** questions about SaaS, e-commerce, real-time features, and backend integration.

---

## Folder Structure

```text
.
├── basic/          # 23 questions — Junior level
├── intermediate/   # 24 questions — Mid-level
├── advance/        # 27 questions — Senior level
├── pdf/            # Generated PDF books (basic, intermediate, advanced)
├── scripts/        # PDF generator (npm run pdf:all)
└── README.md       # You are here
```

Each file contains **exactly one interview question** and follows a consistent structure:

1. Short Answer
2. Detailed Explanation
3. Why Do We Need It? / What Problem Does It Solve?
4. How Does It Work? (internals where relevant)
5. Practical Example (TypeScript, App Router)
6. Code Explanation
7. Visual Explanation (Mermaid diagrams)
8. Best Practices
9. Common Mistakes
10. Interview Tip
11. Key Takeaways and References

---

## Difficulty Levels

| Level | Audience | Focus | Questions |
|---|---|---|---:|
| [Basic](./basic/) | Junior developers | Fundamentals: routing, layouts, rendering basics, built-in components, environment variables, styling, basic data fetching | 23 |
| [Intermediate](./intermediate/) | Mid-level developers | Server/Client Components in depth, Server Actions, Route Handlers, data-fetching approaches, caching and revalidation, auth, performance, advanced routing, state management, TypeScript | 24 |
| [Advanced](./advance/) | Senior developers | Internal architecture (Flight, streaming, router, build), caching architecture, Cache Components and PPR, design patterns, security, runtimes and scaling, observability, system design | 27 |
| **Total** | | | **74** |

---

## Table of Contents

### Basic — Junior Developer

| # | Question |
|---:|---|
| 1 | [What is Next.js?](./basic/1_what_is_nextjs.md) |
| 2 | [Next.js vs React — What Is the Difference?](./basic/2_nextjs_vs_react.md) |
| 3 | [Understanding the Next.js Project Structure](./basic/3_nextjs_project_structure.md) |
| 4 | [What Is the App Router, and How Is It Different from the Pages Router?](./basic/4_app_router_vs_pages_router.md) |
| 5 | [How Does File-Based Routing and Nested Routing Work in Next.js?](./basic/5_file_based_routing_and_nested_routes.md) |
| 6 | [What Are Dynamic Routes in Next.js?](./basic/6_dynamic_routes.md) |
| 7 | [What Are Layouts and Templates in Next.js?](./basic/7_layouts_and_templates.md) |
| 8 | [What Are `loading.tsx`, `error.tsx`, and `not-found.tsx`?](./basic/8_loading_error_and_not_found_files.md) |
| 9 | [How Do the Link Component and Navigation Work in Next.js?](./basic/9_link_component_and_navigation.md) |
| 10 | [What Are SSR, SSG, and CSR? What Is Pre-rendering?](./basic/10_ssr_ssg_csr_and_prerendering.md) |
| 11 | [What Is Incremental Static Regeneration (ISR)?](./basic/11_incremental_static_regeneration.md) |
| 12 | [What Is Hydration?](./basic/12_what_is_hydration.md) |
| 13 | [What Is the Difference Between Server-Side and Client-Side Execution in Next.js?](./basic/13_server_side_vs_client_side_execution.md) |
| 14 | [What Is the Next.js Image Component?](./basic/14_image_component.md) |
| 15 | [How Does Font Optimization Work in Next.js?](./basic/15_font_optimization.md) |
| 16 | [How Does the Metadata API Work?](./basic/16_metadata_api_and_seo.md) |
| 17 | [What Is the `public` Folder, and How Are Static Assets Served?](./basic/17_public_folder_and_static_assets.md) |
| 18 | [How Do Environment Variables Work in Next.js?](./basic/18_environment_variables.md) |
| 19 | [How Do You Style a Next.js Application?](./basic/19_styling_css_modules_global_styles_and_libraries.md) |
| 20 | [How Do You Fetch Data in a Server Component?](./basic/20_fetching_data_in_server_components.md) |
| 21 | [How Do You Fetch Data in a Client Component?](./basic/21_fetching_data_in_client_components.md) |
| 22 | [How Do You Pass Fetched Data Between Components in Next.js?](./basic/22_passing_data_between_components.md) |
| 23 | [What Do `next dev`, `next build`, and `next start` Do, and What Is `next.config`?](./basic/23_next_config_cli_and_build_output.md) |

### Intermediate — Mid-Level Developer

| # | Question |
|---:|---|
| 1 | [What Are React Server Components, and Why Did React Introduce Them?](./intermediate/1_react_server_components.md) |
| 2 | [What Are Client Components, and What Does `'use client'` Actually Do?](./intermediate/2_client_components_and_use_client.md) |
| 3 | [How Do Server and Client Components Work Together?](./intermediate/3_server_and_client_component_composition.md) |
| 4 | [What Is the RSC Payload, and What Happens When a User Requests a Page vs Navigates Between Routes?](./intermediate/4_rsc_payload_and_request_lifecycle.md) |
| 5 | [What Are Server Actions, and What Does `'use server'` Do?](./intermediate/5_server_actions_and_use_server.md) |
| 6 | [How Do You Handle Forms and Validation with Zod and React Hook Form in Next.js?](./intermediate/6_form_handling_validation_zod_react_hook_form.md) |
| 7 | [What Are Route Handlers, and How Do You Build APIs with Them?](./intermediate/7_route_handlers.md) |
| 8 | [Server Actions vs Route Handlers — When Should You Use Each?](./intermediate/8_server_actions_vs_route_handlers.md) |
| 9 | [What Are the Different Ways to Fetch Data in Next.js, and When Should You Use Each?](./intermediate/9_data_fetching_approaches.md) |
| 10 | [Parallel vs Sequential Data Fetching — How Do You Avoid Request Waterfalls?](./intermediate/10_parallel_vs_sequential_fetching_and_waterfalls.md) |
| 11 | [How Does Streaming with Suspense Work in Next.js?](./intermediate/11_streaming_with_suspense_and_loading_ui.md) |
| 12 | [How Do You Use TanStack Query or SWR in a Next.js App Router Project?](./intermediate/12_tanstack_query_and_swr_in_nextjs.md) |
| 13 | [How Do You Implement Pagination, Infinite Scrolling, and Optimistic Updates in Next.js?](./intermediate/13_pagination_infinite_scroll_and_optimistic_updates.md) |
| 14 | [How Does Caching Work in Next.js?](./intermediate/14_caching_mechanisms_in_nextjs.md) |
| 15 | [How Do Revalidation and Cache Invalidation Work in Next.js?](./intermediate/15_revalidation_strategies.md) |
| 16 | [How Do You Implement Authentication in Next.js?](./intermediate/16_authentication_in_nextjs.md) |
| 17 | [How Do You Protect Routes and Implement Role-Based Access Control? What Is the Role of Proxy (Middleware)?](./intermediate/17_protecting_routes_proxy_middleware_and_rbac.md) |
| 18 | [How Does Next.js Optimize Performance, and How Do You Reduce JavaScript Bundle Size?](./intermediate/18_performance_code_splitting_and_dynamic_imports.md) |
| 19 | [What Are Core Web Vitals, and How Do You Improve Them in a Next.js App?](./intermediate/19_core_web_vitals_and_lighthouse.md) |
| 20 | [How Do `generateStaticParams`, Dynamic APIs, and Route Segment Config Control Rendering?](./intermediate/20_generate_static_params_and_route_segment_config.md) |
| 21 | [What Are Route Groups, Parallel Routes, and Intercepting Routes?](./intermediate/21_route_groups_parallel_and_intercepting_routes.md) |
| 22 | [How Do You Handle Errors in a Next.js App Router Application?](./intermediate/22_error_handling_and_error_boundaries.md) |
| 23 | [How Do You Manage Client State with Zustand or Redux in the Next.js App Router?](./intermediate/23_state_management_zustand_and_redux.md) |
| 24 | [How Do You Use TypeScript Effectively in a Next.js Project?](./intermediate/24_typescript_in_nextjs.md) |

### Advanced — Senior Developer

| # | Question |
|---:|---|
| 1 | [How Does Next.js Handle an Incoming HTTP Request? Explain the Rendering Architecture End to End.](./advance/1_nextjs_rendering_architecture_and_request_handling.md) |
| 2 | [How Does the React Server Components Architecture and the Flight Protocol Work?](./advance/2_react_server_components_architecture_and_flight_protocol.md) |
| 3 | [How Do Streaming SSR, Suspense, and Hydration Work Internally?](./advance/3_hydration_internals_and_streaming_ssr.md) |
| 4 | [How Do Client-Side Navigation and the App Router Work Internally?](./advance/4_client_side_navigation_and_router_internals.md) |
| 5 | [What Happens During `next build`, and How Does Next.js Decide Between Static and Dynamic Routes?](./advance/5_next_build_internals_static_vs_dynamic.md) |
| 6 | [Design a Multi-Layer Caching Architecture for a Next.js Application](./advance/6_caching_architecture_deep_dive.md) |
| 7 | [What Are Cache Components, the `'use cache'` Directive, and Partial Prerendering?](./advance/7_cache_components_use_cache_and_partial_prerendering.md) |
| 8 | [How Do You Keep Next.js Caches Consistent Across Multiple Instances?](./advance/8_cache_invalidation_in_distributed_deployments.md) |
| 9 | [How Do You Choose the Right Rendering Strategy? Server Components vs SSR, and Hybrid Rendering](./advance/9_choosing_the_right_rendering_strategy.md) |
| 10 | [Which Component Design Patterns Do You Use in Next.js, and How Do They Change with Server Components?](./advance/10_component_composition_design_patterns.md) |
| 11 | [How Do You Design a Data Access Layer with Repository and Service Patterns in Next.js?](./advance/11_data_access_layer_repository_and_service_patterns.md) |
| 12 | [How Do You Apply the BFF, Adapter, Factory, and Dependency Injection Patterns in Next.js?](./advance/12_bff_adapter_factory_and_dependency_injection.md) |
| 13 | [How Do You Structure a Large Next.js Application with Multiple Business Domains?](./advance/13_feature_based_modular_architecture_and_colocation.md) |
| 14 | [How Do You Combine TanStack Query with Server Components Using Prefetching, Dehydration, and HydrationBoundary?](./advance/14_tanstack_query_server_prefetching_and_hydration.md) |
| 15 | [How Do You Handle Large Datasets in Next.js? Cursor vs Offset Pagination, Server vs Client State, and Avoiding Duplicate Fetching](./advance/15_large_datasets_and_cursor_pagination.md) |
| 16 | [Design a Production-Grade Authentication System for Next.js (Sessions, JWT, Refresh Token Rotation, OAuth 2.0 / OIDC)](./advance/16_production_authentication_architecture.md) |
| 17 | [How Do You Design Authorization for a Multi-Tenant Next.js Application, and Why Isn't Proxy Enough?](./advance/17_authorization_rbac_multi_tenancy_and_proxy_limits.md) |
| 18 | [How Do You Secure a Next.js Application Against CSRF, XSS, SQL Injection, Insecure Uploads, and Abuse?](./advance/18_web_security_csrf_xss_sql_injection_uploads_and_rate_limiting.md) |
| 19 | [Edge Runtime vs Node.js Runtime, Serverless, Cold Starts, and Database Connection Pooling](./advance/19_edge_vs_nodejs_runtime_serverless_and_connection_pooling.md) |
| 20 | [Advanced Performance Optimization — Core Web Vitals, React Rendering, Bundles, and Image Delivery at Scale](./advance/20_advanced_performance_optimization.md) |
| 21 | [How Do You Implement Observability, Logging, Monitoring, and Production Debugging for Next.js?](./advance/21_observability_logging_monitoring_and_production_debugging.md) |
| 22 | [System Design — How Would You Architect a Large Multi-Tenant SaaS Application with Next.js?](./advance/22_system_design_large_multi_tenant_saas.md) |
| 23 | [System Design — How Would You Build a High-Traffic E-commerce Platform with Next.js?](./advance/23_system_design_high_traffic_ecommerce.md) |
| 24 | [System Design — How Would You Implement Real-Time Notifications in a Next.js Application?](./advance/24_system_design_realtime_notifications.md) |
| 25 | [How Do You Integrate Next.js with a Separate NestJS or Express Backend, and Design a Scalable API Architecture?](./advance/25_integrating_nextjs_with_nestjs_or_express_backend.md) |
| 26 | [Scenario — A Next.js Production Application Is Slow. How Do You Diagnose and Fix It?](./advance/26_optimizing_a_slow_production_application.md) |
| 27 | [How Would You Deploy and Scale a Next.js Application to Millions of Users?](./advance/27_deployment_architecture_and_scaling_to_millions_of_users.md) |

---

## Recommended Learning Path

1. **Complete all Basic questions in order.** They build on each other: project structure → routing → rendering → built-in features → data fetching.
2. **Move to Intermediate**, starting with questions 1–4 (the Server/Client Component model and RSC Payload), because almost everything else depends on them. Then study data fetching (9–13), caching (14–15), and auth (16–17).
3. **Study Advanced in three passes:**
   - *Internals:* questions 1–5 (request handling, Flight, streaming/hydration, router, build).
   - *Caching and architecture:* 6–15 (caching layers, Cache Components, distributed caches, rendering strategy, patterns, DAL, BFF, modular structure, TanStack Query, large datasets).
   - *Production:* 16–27 (security, runtimes, performance, observability, system design, deployment).
4. **Revisit the architecture and system design questions** (Advanced 22–27) right before senior interviews, and practice drawing the diagrams from memory.
5. **Build something.** Implement a small app that uses Server Components, a Server Action with Zod validation, a cached and tagged data function, and a protected route with a DAL. Hands-on experience makes answers convincing.

### Suggested study map

```mermaid
flowchart LR
    B["Basic: fundamentals"] --> I1["Intermediate: RSC model"]
    I1 --> I2["Intermediate: data, caching, actions"]
    I2 --> I3["Intermediate: auth, performance, routing"]
    I3 --> A1["Advanced: internals"]
    A1 --> A2["Advanced: caching + patterns"]
    A2 --> A3["Advanced: security, scale, system design"]
```

---

## Technologies and Concepts Covered

- **Framework:** Next.js 16 App Router (with Pages Router comparisons), Turbopack, `next.config.ts`
- **React:** React 19.2, Server Components, Client Components, Suspense, `use()`, `useActionState`, `useOptimistic`, `useTransition`, `useDeferredValue`, React Compiler
- **Rendering:** SSG, SSR, CSR, ISR, streaming SSR, selective hydration, Partial Prerendering, Cache Components
- **Data:** native `fetch`, Axios, TanStack Query, SWR, Server Actions, Route Handlers, direct database access, Drizzle/Prisma, PostgreSQL, Redis
- **Caching:** Request Memoization, Data Cache, Full Route Cache, Router Cache, `'use cache'`, `cacheLife`, `cacheTag`, `revalidatePath`, `revalidateTag`, `updateTag`, CDN and HTTP caching, cache handlers
- **Security:** sessions, JWT, OAuth 2.0 + PKCE, OIDC, refresh token rotation, RBAC/ABAC, multi-tenancy, RLS, CSRF, XSS/CSP, SQL injection, SSRF, uploads, rate limiting
- **Architecture:** DAL, Repository, Service Layer, BFF, Adapter, Factory, DI, feature-based/modular architecture, monorepos, Multi-Zones
- **Performance and operations:** Core Web Vitals, bundle analysis, images and fonts, Edge vs Node.js runtimes, serverless, connection pooling, OpenTelemetry, logging, Docker/Kubernetes, CI/CD, version skew
- **Validation and types:** TypeScript, Zod, React Hook Form, generated route types, typed routes

---

## Official Documentation

These are the primary references used throughout the library:

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js Learn](https://nextjs.org/learn)
- [Next.js Blog (release notes)](https://nextjs.org/blog)
- [React Documentation](https://react.dev/)
- [React Server Components reference](https://react.dev/reference/rsc/server-components)
- [web.dev — Web Vitals](https://web.dev/articles/vitals)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

## How to Use This Library in an Interview Context

- **Start with the Short Answer** of each question. It is phrased the way you'd open your answer in an interview.
- **Use the diagrams** to practice whiteboard explanations.
- **Memorize the Common Mistakes**. Interviewers often probe exactly these.
- **Note the version callouts.** Being precise about what changed in Next.js 15 and 16 is a strong signal of current, hands-on experience.
