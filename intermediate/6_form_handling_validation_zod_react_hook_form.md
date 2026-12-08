# Question 6: How Do You Handle Forms and Validation with Zod and React Hook Form in Next.js?

## Interview Question

How would you build a production-ready form in the App Router with client-side and server-side validation? How do Zod, React Hook Form, and Server Actions fit together?

## Answer

### 1. Short Answer

Use **one Zod schema shared by client and server**:

- **Client side**: React Hook Form (RHF) with `zodResolver` gives instant field-level feedback and avoids unnecessary submissions. This is for **user experience**.
- **Server side**: The Server Action validates **again** with the same schema, because client validation can be bypassed. This is for **security and data integrity**.
- The action returns **typed field errors** and a status object, which the client maps back onto the form.

For simple forms, `useActionState` + native HTML validation + server-side Zod is enough. Reach for React Hook Form when you need complex client behavior (dynamic field arrays, dependent fields, multi-step wizards, fine-grained re-render control).

### 2. Detailed Explanation

| Layer | Tool | Purpose |
|---|---|---|
| Schema | **Zod** | Single source of truth for shape, rules, and TypeScript types (`z.infer`) |
| Client state | **React Hook Form** | Uncontrolled inputs (fast), validation on blur/change, error display |
| Transport | **Server Action** | Typed RPC; no manual API route |
| Server validation | **Zod `safeParse`** | Never trust the client |
| Result | `{ ok, fieldErrors, message }` | Structured response the UI can render |

**Validation responsibilities:**

- **Client**: format checks, required fields, password confirmation. These are fast UX checks.
- **Server**: everything the client checks **plus** business rules that need data (email uniqueness, stock availability, permissions).

### 3. Why Validate Twice?

- Client validation can be disabled with DevTools, curl, or a modified bundle.
- A Server Action is a public endpoint: attackers can POST arbitrary payloads.
- Only the server can check against the database (for example "email already registered").

### 4. How Does It Work?

```mermaid
flowchart LR
    Schema["shared Zod schema"] --> RHF["Client: React Hook Form + zodResolver"]
    Schema --> SA["Server Action: safeParse"]
    RHF -->|"valid input only"| SA
    SA -->|"business rules, e.g. unique email"| DB[("Database")]
    SA -->|"ok or fieldErrors"| RHF
    RHF --> UI["Show field errors or success"]
```

**Explanation:** The same schema powers both sides. The client stops obviously invalid submissions early, the server re-validates and applies data-dependent rules, and any server errors flow back into the same form fields.

### 5. Practical Example — Signup Form

```ts
// lib/validation/signup.ts — shared (no server-only imports!)
import { z } from 'zod';

export const signupSchema = z
  .object({
    name: z.string().trim().min(2, 'Name is too short').max(80),
    email: z.string().trim().toLowerCase().email('Enter a valid email'),
    password: z
      .string()
      .min(12, 'Use at least 12 characters')
      .regex(/[A-Z]/, 'Include an uppercase letter')
      .regex(/[0-9]/, 'Include a number'),
    confirmPassword: z.string(),
  })
  .refine((d) => d.password === d.confirmPassword, {
    message: 'Passwords do not match',
    path: ['confirmPassword'],
  });

export type SignupInput = z.infer<typeof signupSchema>;

export type ActionResult =
  | { ok: true }
  | { ok: false; message?: string; fieldErrors?: Partial<Record<keyof SignupInput, string[]>> };
```

```ts
// app/signup/actions.ts
'use server';

import { hash } from '@node-rs/argon2';
import { signupSchema, type ActionResult, type SignupInput } from '@/lib/validation/signup';
import { db } from '@/lib/db';
import { createSession } from '@/lib/auth/session';
import { rateLimit } from '@/lib/rate-limit';
import { headers } from 'next/headers';

export async function signup(input: SignupInput): Promise<ActionResult> {
  const ip = (await headers()).get('x-forwarded-for')?.split(',')[0] ?? 'unknown';
  if (!(await rateLimit(`signup:${ip}`, { limit: 5, windowSec: 60 }))) {
    return { ok: false, message: 'Too many attempts. Please wait a minute.' };
  }

  const parsed = signupSchema.safeParse(input); // re-validate on the server
  if (!parsed.success) {
    return { ok: false, fieldErrors: parsed.error.flatten().fieldErrors };
  }

  const { name, email, password } = parsed.data;

  const existing = await db.user.findUnique({ where: { email }, select: { id: true } });
  if (existing) {
    return { ok: false, fieldErrors: { email: ['An account with this email already exists'] } };
  }

  const passwordHash = await hash(password);
  const user = await db.user.create({ data: { name, email, passwordHash }, select: { id: true } });
  await createSession(user.id);

  return { ok: true };
}
```

```tsx
// app/signup/signup-form.tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
import { useTransition } from 'react';
import { signupSchema, type SignupInput } from '@/lib/validation/signup';
import { signup } from './actions';

export function SignupForm() {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();
  const {
    register,
    handleSubmit,
    setError,
    formState: { errors },
  } = useForm<SignupInput>({ resolver: zodResolver(signupSchema), mode: 'onBlur' });

  const onSubmit = (values: SignupInput) =>
    startTransition(async () => {
      const result = await signup(values);
      if (result.ok) {
        router.push('/dashboard');
        return;
      }
      // Map server-side errors back onto fields
      for (const [field, messages] of Object.entries(result.fieldErrors ?? {})) {
        setError(field as keyof SignupInput, { message: messages?.[0] });
      }
      if (result.message) setError('root', { message: result.message });
    });

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <Field label="Name" error={errors.name?.message}>
        <input id="name" autoComplete="name" {...register('name')} />
      </Field>
      <Field label="Email" error={errors.email?.message}>
        <input id="email" type="email" autoComplete="email" {...register('email')} />
      </Field>
      <Field label="Password" error={errors.password?.message}>
        <input id="password" type="password" autoComplete="new-password" {...register('password')} />
      </Field>
      <Field label="Confirm password" error={errors.confirmPassword?.message}>
        <input id="confirmPassword" type="password" autoComplete="new-password" {...register('confirmPassword')} />
      </Field>

      {errors.root && <p role="alert">{errors.root.message}</p>}

      <button type="submit" disabled={isPending}>
        {isPending ? 'Creating account…' : 'Create account'}
      </button>
    </form>
  );
}

function Field({ label, error, children }: { label: string; error?: string; children: React.ReactElement<{ id: string }> }) {
  const id = children.props.id;
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      {children}
      {error && <p id={`${id}-error`} role="alert" className="text-red-700">{error}</p>}
    </div>
  );
}
```

### 6. Code Explanation

- **Shared schema file**: Must not import server-only modules, because it is bundled for the client. `.refine` adds a cross-field rule and attaches the error to `confirmPassword`.
- **`z.infer`**: Derives the TypeScript type from the schema, so there is one source of truth.
- **Action signature `(input: SignupInput)`**: Called directly (not via `<form action>`), so it receives a typed object. The type is only a compile-time hint; at runtime the server must still `safeParse`.
- **Rate limiting**: Signup endpoints are abuse targets. Use IP or fingerprint-based limits (backed by Redis in production).
- **Uniqueness check**: A business rule only the server can check. (A unique DB index is still required to handle race conditions.)
- **Password hashing**: Argon2 via `@node-rs/argon2`. Never store plain passwords.
- **RHF `mode: 'onBlur'`**: Validates when the user leaves a field, which is less noisy than on every keystroke.
- **`setError`**: Merges server errors into the same UI as client errors. `'root'` is for form-level messages.
- **`startTransition`**: Tracks the pending state of the async action call.
- **Accessibility**: Labels tied to inputs, `role="alert"` for errors, correct `autoComplete` values for password managers.

### 7. Simpler Alternative — No React Hook Form

For small forms, `useActionState` with a `<form action>` is enough and keeps progressive enhancement:

```tsx
const [state, formAction, pending] = useActionState(signupWithFormData, { ok: false });
return <form action={formAction}>…</form>;
```

The action then parses `Object.fromEntries(formData)` with the same Zod schema.

**Trade-off:** RHF calls the action programmatically, so the form needs JavaScript. A `<form action>` works without JS but gives less control over client-side behavior.

### 8. Best Practices

- One schema, two validations (client for UX, server for security).
- Return errors as data; use exceptions only for unexpected failures.
- Normalize inputs in the schema (`trim`, `toLowerCase`).
- Add DB-level constraints (unique indexes) in addition to application checks.
- Keep accessibility in mind: labels, `aria-describedby`, focus on the first error.

### 9. Common Mistakes

- Validating only on the client.
- Importing the DB client into the shared schema file, which leaks it into the client bundle.
- Returning raw Zod error objects (large, unstable) instead of flattened field errors.
- Calling `router.push` before checking the action's result.
- Showing database error messages directly to users.

### 10. Interview Tip

Lead with **"client validation is for UX, server validation is for security,"** then describe the shared-schema architecture. Mention when you would *not* use React Hook Form; that kind of judgment is valued.

## Key Takeaways

- Share a Zod schema between client and server; validate on both sides.
- React Hook Form improves complex form UX; `useActionState` suffices for simple forms.
- Server Actions return typed results that map back onto form fields.
- Rate-limit, hash passwords, and enforce uniqueness at the database level.

## References

- [Next.js Docs: Forms](https://nextjs.org/docs/app/guides/forms)
- [React Hook Form: Documentation](https://react-hook-form.com/)
- [Zod Documentation](https://zod.dev/)
- [React: useActionState](https://react.dev/reference/react/useActionState)
