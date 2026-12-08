# Question 19: How Do You Style a Next.js Application?

## Interview Question

How do CSS Modules, global styles, and third-party CSS libraries (such as Tailwind CSS or a component library's stylesheet) work in the Next.js App Router?

## Answer

### 1. Short Answer

Next.js supports several styling approaches out of the box:

- **Global CSS**: Import a `.css` file (usually `app/globals.css`) in the **root layout**. Styles apply everywhere.
- **CSS Modules**: Files named `*.module.css` are **locally scoped**. Class names are transformed into unique names, so they never collide.
- **Tailwind CSS**: Utility-first CSS integrated via PostCSS. It is the default option in `create-next-app`.
- **Third-party CSS**: Import a package's stylesheet (for example `import 'react-datepicker/dist/react-datepicker.css'`) in any component or layout.
- **Sass**: Install `sass` and use `.scss`/`.module.scss`.
- **CSS-in-JS**: Runtime libraries such as styled-components or Emotion work only in **Client Components** and need a style registry for SSR. Zero-runtime alternatives work better with Server Components.

### 2. Detailed Explanation

| Approach | Scope | Works in Server Components | Runtime cost | Best for |
|---|---|---|---|---|
| Global CSS | Global | Yes | None | Resets, CSS variables, base typography |
| CSS Modules | Local (per file) | Yes | None | Component-specific styles without a framework |
| Tailwind CSS | Utility classes | Yes | None (classes generated at build time) | Fast, consistent UI development |
| Sass | Global or module | Yes | None | Teams using Sass features |
| Runtime CSS-in-JS | Component | **No**, client only | Yes (JS generates styles) | Legacy codebases |

#### How CSS Modules scope styles

```css
/* button.module.css */
.primary { background: navy; }
```

compiles to something like `.button_primary__x7Ab2`. The import gives you an object mapping `primary` to the generated name.

#### Ordering and bundling

- CSS is extracted into static `.css` files at build time and loaded with `<link>` tags. There is no JS required.
- CSS order follows **import order**. Unpredictable import order across routes can lead to conflicting global rules. Keep global CSS in one place.
- In production, CSS files are code-split per route and combined where possible.

### 3. Why Does It Matter?

- **Scalability**: Global class names collide in large teams; modules and utilities avoid that.
- **Performance**: Zero-runtime solutions keep JS bundles small and work with Server Components.
- **Maintainability**: A clear convention (global for tokens and resets, local for components) prevents "CSS spaghetti."

### 4. How Does It Work?

```mermaid
flowchart LR
    G["globals.css imported in root layout"] --> PC["PostCSS pipeline, incl. Tailwind"]
    M["*.module.css imported in components"] --> Scope["Class names hashed for local scope"]
    T["Third-party CSS imports"] --> PC
    PC --> Out["Optimized static CSS chunks"]
    Scope --> Out
    Out --> HTML["link tags in streamed HTML"]
```

**Explanation:** All CSS goes through the build pipeline. Tailwind generates only the utilities you use, CSS Modules rename classes to be unique, and the results are emitted as static CSS files linked from the HTML. Nothing runs in the browser at runtime.

### 5. Practical Example

**Global styles + Tailwind v4:**

```css
/* app/globals.css */
@import 'tailwindcss';

:root {
  --brand: #1d4ed8;
}

@theme inline {
  --color-brand: var(--brand);
}

body {
  @apply bg-white text-gray-900 antialiased;
}
```

```tsx
// app/layout.tsx
import './globals.css';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

**CSS Module for a component:**

```css
/* app/components/alert.module.css */
.alert {
  border-radius: 8px;
  padding: 1rem;
}
.error {
  composes: alert;
  background: #fee2e2;
  color: #991b1b;
}
.success {
  composes: alert;
  background: #dcfce7;
  color: #166534;
}
```

```tsx
// app/components/alert.tsx (Server Component)
import styles from './alert.module.css';

type AlertProps = { variant: 'error' | 'success'; children: React.ReactNode };

export function Alert({ variant, children }: AlertProps) {
  return (
    <div role={variant === 'error' ? 'alert' : 'status'} className={styles[variant]}>
      {children}
    </div>
  );
}
```

**Third-party library stylesheet:**

```tsx
// app/bookings/date-field.tsx
'use client';

import DatePicker from 'react-datepicker';
import 'react-datepicker/dist/react-datepicker.css';
import { useState } from 'react';

export function DateField() {
  const [date, setDate] = useState<Date | null>(new Date());
  return <DatePicker selected={date} onChange={setDate} aria-label="Booking date" />;
}
```

### 6. Code Explanation

- **`@import 'tailwindcss'`**: Tailwind v4's single-line setup (configured with `@tailwindcss/postcss` in `postcss.config.mjs`). Tailwind scans your source files and emits only the classes you use.
- **`@theme inline`**: Maps CSS variables to Tailwind tokens, so `bg-brand` uses `--brand`.
- **Root layout import**: Global CSS should be imported in the root layout so it applies consistently across routes.
- **`composes`**: A CSS Modules feature that reuses rules from another class.
- **`styles[variant]`**: Accesses the generated class name. TypeScript sees `styles` as a record of strings.
- **Third-party CSS**: Can be imported in the component that uses it, so the stylesheet is loaded only on routes that need it.

### 7. Best Practices

- Use **one primary approach** (Tailwind or CSS Modules) plus global CSS for tokens and resets.
- Prefer **zero-runtime** styling for Server Component compatibility and performance.
- Use CSS variables for theming (dark mode via `[data-theme='dark']` or `prefers-color-scheme`).
- Use `clsx` or `tailwind-merge` to compose conditional class names cleanly.
- Keep focus styles visible and maintain color contrast (WCAG AA) for accessibility.

### 8. Common Mistakes

- Importing global CSS in many components, which leads to ordering conflicts.
- Using styled-components in Server Components (runtime CSS-in-JS needs `'use client'` and a registry).
- Building Tailwind class names dynamically (`` `bg-${color}-500` ``). Tailwind can't detect them; use complete class strings in a lookup map.
- Removing outlines (`outline: none`) without an accessible replacement.

### 9. Interview Tip

Show that you understand the **Server Components implication**: runtime CSS-in-JS needs client-side JavaScript, so zero-runtime options (CSS Modules, Tailwind) are preferred in the App Router.

## Key Takeaways

- Global CSS goes in the root layout; CSS Modules scope styles locally.
- Tailwind CSS is built in via PostCSS and generates only the classes you use.
- Third-party stylesheets can be imported in the components that need them.
- Prefer zero-runtime styling for compatibility with Server Components.

## References

- [Next.js Docs: CSS](https://nextjs.org/docs/app/getting-started/css)
- [Next.js Docs: Tailwind CSS](https://nextjs.org/docs/app/guides/tailwind-css)
- [Next.js Docs: CSS-in-JS](https://nextjs.org/docs/app/guides/css-in-js)
- [Tailwind CSS: Install with Next.js](https://tailwindcss.com/docs/installation/framework-guides/nextjs)
