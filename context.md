# Context State

## 1. Languages
- TypeScript 5.9 (strict: true, no `any`, `unknown` + narrowing)
- TSX (React function components, named exports except pages)

## 2. Build Tool & Framework Wrapper
- Framework: Next.js ^16.2.4 — App Router, Turbopack (`next dev --turbopack`)
- Bundler: Turbopack (dev), Next.js default (prod)
- Package manager: npm (engines: node >=24)

## 3. Frontend Dependency Versions (exact as declared in package.json)
| Package | Declared | Installed |
|---|---|---|
| next | ^16.2.4 | (resolved from node_modules) |
| react / react-dom | ^19.2.4 | — |
| typescript | ^5.9.3 | — |
| tailwindcss | ^4.2.1 | — |
| zod | ^4.4.3 | v4.x (content-addressable at .zod-rebfOTH9) |
| react-hook-form | ^7.56.4 | — |
| @hookform/resolvers | ^5.4.0 | **3.10.0 ← MISMATCH** |
| @tanstack/react-query | ^5.80.0 | — |
| @tanstack/react-table | ^8.21.3 | — |
| @tiptap/react + starter-kit + extensions | ^3.23.1 | — |
| @microsoft/signalr | ^10.0.0 | — |
| radix-ui | ^1.4.3 | — |
| shadcn | ^4.4.0 | — |
| sonner | ^2.0.7 | — |
| next-themes | ^0.4.6 | — |
| class-variance-authority | ^0.7.1 | — |
| clsx + tailwind-merge | ^2.1.1 / ^3.5.0 | — |

## 4. Backend Dependencies (backend.csproj)
- .NET 10 / ASP.NET Core 10
- EF Core 10 + Npgsql 10.0.2 (PostgreSQL + NetTopologySuite)
- ASP.NET Core Identity 10.0.8
- JwtBearer 10.0.8
- Azure Blob Storage 12.28.0 + Azure.Identity 1.21.0
- Microsoft.Azure.Cosmos 3.60.0
- SendGrid 9.29.3
- OpenTelemetry.Api 1.15.3
- Scalar.AspNetCore 2.14.14
- HtmlSanitizer 9.0.892

## 5. Official Documentation Links (version-matched)
- Next.js 16: `node_modules/next/dist/docs/` (per AGENTS.md — read before writing code)
- React 19: https://react.dev
- Zod v4: https://zod.dev (v4 migration: https://zod.dev/v4)
- react-hook-form v7: https://react-hook-form.com/docs
- @hookform/resolvers v5: https://github.com/react-hook-form/resolvers (v5 changelog critical for zod v4 compat)
- Tailwind v4: https://tailwindcss.com/docs (v4 — breaking changes from v3)
- shadcn/ui: https://ui.shadcn.com/docs

## 6. Qodana Issues — Root Causes

### Issue A: "Referenced UMD global variable" (TypeScript)
**Affected files:**
- `frontend/components/tasks/task-status-badge.tsx:10` — `React.ComponentProps<typeof Badge>["variant"]`
- `frontend/app/(auth)/layout.tsx`, `(main)/layout.tsx`, `(admin)/layout.tsx`, `app/layout.tsx`
- `frontend/components/profile/profile-header.tsx`
- `frontend/components/profile/reputation-card.tsx`

**Root cause:** `React` namespace used (e.g. `React.ComponentProps`, `React.ReactNode`) without
`import React from "react"` or named type imports. TypeScript resolves it as the UMD
global declaration (`@types/react` provides both module + UMD), which Qodana flags.

**Fix:** Replace `React.X` with named imports:
```ts
import type { ComponentProps, ReactNode } from "react"
// React.ComponentProps<T> → ComponentProps<T>
// React.ReactNode → ReactNode
```

### Issue B: "Deprecated symbol used" (all 6 form files + chat-window)
**Root cause:** zod v4 marks `ZodString` format-check methods as `@deprecated`:
- `z.string().email()` → use `z.email()` (standalone)
- `z.string().url()` → use `z.url()`
- `z.string().uuid()` → use `z.uuid()`
- `z.ZodType._input` / `._output` → use `z.input<T>` / `z.output<T>`

Schema definitions at `frontend/lib/auth/schemas.ts` and equivalents use
`z.string().email()` (line 26) — all form files that import these schemas
inherit the deprecation warning.

**Secondary risk:** `@hookform/resolvers` installed at `3.10.0` but declared `^5.4.0`.
v3 parses `ZodError.errors[]`; zod v4 uses `ZodError.issues[]`. This can cause silent
resolver failures (no validation errors displayed). Requires `npm install` to resolve to v5.

## 7. Codebase Conventions (from AGENTS.md)
- `"use client"` only for browser APIs / state / effects; prefer Server Components
- `cn()` from `@/lib/utils` for conditional class merging
- Named exports everywhere except App Router pages/layouts (default export)
- `import type { … }` for type-only imports
- No `any`; use `unknown` and narrow
- No semicolons; double quotes; 2-space indent; `trailingComma: "es5"`; LF line endings
- Tailwind utility classes only — no inline `style={{}}` for static values
- `components/ui/` is generator-owned (shadcn) — never hand-edit
- Custom components in `components/<feature>/`

## 8. Feature Request Summary
Full frontend code quality pass:

1. Fix all Qodana "Referenced UMD global variable" warnings — replace `React.X` namespace
   usage with named type imports across 7 files.
2. Fix all Qodana "Deprecated symbol used" warnings — migrate deprecated zod v4 string
   format validators (`.email()`, `.url()`, etc.) to standalone `z.email()` equivalents
   in schema files; audit Tiptap v3 and other deps for additional deprecations in chat-window.
3. Resolve `@hookform/resolvers` version mismatch (declared v5, installed v3) — run
   `npm install` and verify zod v4 resolver compatibility.
4. General quality audit: type safety, component architecture, data-fetching patterns,
   form handling consistency, dead code / mock data cleanup.
