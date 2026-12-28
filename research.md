# research.md — Frontend Code-Quality Pass

> Forensic map of *what is*. No implementation. Live audit supersedes `context.md` where they disagree (divergences flagged ⚠).

## Current Map (existing system)

```
collaboration-in-local-communities/   (monorepo)
├── AGENTS.md                 # root: git workflow + CI
├── .github/workflows/        # ci/cd/qodana × {frontend,backend}
├── backend/                  # .NET 10 / ASP.NET (out of scope)
└── frontend/                 # Next.js 16 App Router  ← target
    ├── app/(auth|main|admin)/ … page.tsx · layout.tsx
    ├── components/{forms,auth,admin,profile,tasks,shared,messages,ui,layout}
    ├── lib/auth/schemas.ts            ← zod schemas (login/register/forgot/reset)
    ├── lib/api/admin/category-schemas.ts ← 2nd schema file
    ├── proxy.ts  +  lib/auth/frontend-proxy-jws.ts
    └── eslint.config.mjs · .prettierrc · tsconfig.json

DATA FLOW:  Browser ──/api/*──▶ App Router proxy (reads API_URL @runtime)
            ──▶ backend  (compose: http://backend:8080 · local: http://localhost:5073)
            lib/mock-data.ts = fixtures for un-wired screens (NOT prod)

FORM FLOW:  schema (zod) ──zodResolver──▶ react-hook-form ──▶ <Field> (components/forms)
            zodResolver consumers (5):
              components/auth/{login,register,forgot-password,reset-password}-form.tsx
              components/admin/category-form-dialog.tsx
```

## Git Context

- **PR target branch = `development`** (origin/HEAD → development; root AGENTS.md). ⚠ persona template said `develop` — wrong, it is `development`.
- `main` = protected, deployable; PR + green CI only. `development` = integration branch; CI runs on PRs to `main` or `development`.
- **Conventional Commits** for commits + PR titles, scoped: `fix(frontend): …`, `chore(ci): …`.
- Branch naming observed: `<issue#>-kebab-slug` (e.g. `22-login-register-pages-with-zod-react-hook-form-validation`).

### Linter / formatter config (root of `frontend/`)
- **ESLint 9** flat (`eslint.config.mjs`): `eslint-config-next` core-web-vitals + typescript, plus: `no-explicit-any`=error, `consistent-type-imports`=error (`fixStyle: inline-type-imports`), `no-unused-vars`=error (`^_` ignore), `no-non-null-assertion`=warn, `prefer-const`/`no-var`, `no-console`=warn (allow warn/error), `eqeqeq`, `object-shorthand`, `no-implicit-coercion`, `react/jsx-curly-brace-presence`, `react/self-closing-comp`. **Ignores `components/ui/**`** (vendored).
- **Prettier 3** (`.prettierrc`): `semi:false`, `singleQuote:false` (double), `tabWidth:2`, `printWidth:80`, `trailingComma:"es5"`, `endOfLine:"lf"`, plugin `prettier-plugin-tailwindcss` (`tailwindFunctions:["cn","cva"]`).
- **tsconfig**: `strict:true`, `target:ES2017`, `moduleResolution:"bundler"`, `paths:{"@/*":["./*"]}`.
- **Gates** (CI): `npm run lint` (`eslint --max-warnings=0`), `npm run build`, `npm run typecheck` (`tsc --noEmit`), `qodana-frontend.yml`.
- ⚠ **No local `qodana.yaml`** in frontend or root — Qodana config lives in the workflow / uses defaults.

## Local Style Guide (observed)

- **Files**: `PascalCase.tsx` components, `kebab-case.ts` modules; App Router `page.tsx`/`layout.tsx`/`not-found.tsx`.
- **Exports**: default only for App Router pages/layouts; **named** everywhere else.
- **Imports**: `@/` alias; `import type { … }` for types (inline type-imports enforced).
- **React**: function components only — **no class components**. Prefer Server Components; `"use client"` only for state/effects/browser APIs.
- **Types**: no `any` → `unknown` + narrow. `===` only. No floating promises.
- **Logging**: avoid `console.log`; `console.warn`/`console.error` ok.
- **Styling**: Tailwind utilities + `cn()`; no static inline `style={{}}`.
- **Comments**: minimal/none by default; config files use dashed "hash-box" dividers (`// ----`). No naming quirks like `_idx`/`_private` in source (the `^_` pattern is only an eslint *ignore* for intentionally-unused args).

## Data Strategy

- ⚠ **Persona "Shared → Local" protocol = NOT APPLICABLE.** This is a web app, not a data-science script. No network share, no local-copy step.
- Real data source: **backend HTTP API** via server-only `API_URL` env, reached through relative `/api/*` + App Router proxy (`proxy.ts`). Compose → `http://backend:8080`; local non-Docker → `http://localhost:5073`.
- `lib/mock-data.ts` + `lib/types.ts` = fixtures for screens not yet wired; stand-in only, exclude from prod paths.

## Dependency Constraints (hard limits)

- **node ≥ 24** (`engines`).
- **next ^16.2.4** — "this is NOT the Next.js you know"; read `node_modules/next/dist/docs/` before coding. Turbopack dev.
- react 19.2 · typescript 5.9 (strict) · tailwind v4 (breaking vs v3).
- **`components/ui/**` generator-owned (shadcn) — never hand-edit** (eslint-ignored).
- **Hard deploy dep: frontend must run on Vercel** — `lib/auth/frontend-proxy-jws.ts` trusts only `x-vercel-forwarded-for` for IP attestation; off-Vercel ⇒ backend rejects all proxied calls.
- ⚠ **Installed-vs-declared drift (lockfile not in sync with package.json):**
  | pkg | declared | installed |
  |---|---|---|
  | zod | `^4.4.3` | **3.25.76** |
  | @hookform/resolvers | `^5.4.0` | **3.10.0** |
  - resolvers v3 reads `ZodError.errors[]`; zod v4 exposes `.issues[]` → silent validation failure if zod upgrades to 4 without resolvers→5. `npm install` will resolve both; behaviour must be re-verified after.

## Qodana Targets — LIVE STATE (⚠ differs from context.md)

### Issue A — "Referenced UMD global variable" (React.* with no `React` default/namespace import)
**Actual offenders today = 6 files:**
- `components/forms/checkbox-field.tsx`, `components/forms/location-field.tsx`, `components/forms/text-field.tsx`, `components/forms/textarea-field.tsx` (all `React.ReactNode`/`React.ComponentProps`)
- `components/shared/rich-text-editor.tsx:140` (`React.ReactNode`; imports only `{ useEffect, useRef }`)
- `components/tasks/task-status-badge.tsx:10` (`React.ComponentProps<typeof Badge>["variant"]`)

⚠ **Already fixed (context.md listed them, now `React.usage=0`, use `import type { ReactNode }`):** `app/layout.tsx`, `app/(auth)/layout.tsx`, `app/(main)/layout.tsx`, `app/(admin)/layout.tsx`, `components/profile/profile-header.tsx`, `components/profile/reputation-card.tsx`.
Note: files using runtime `React.useState/useEffect/...` (auth-context, profile-edit-form, avatar-upload, chat-window, etc.) already carry a `React` namespace import → NOT UMD offenders.

### Issue B — "Deprecated symbol used" (zod v4)
- `lib/auth/schemas.ts:26` → `.email(...)` (chained on `z.string()`); `:45,:55,:66,:76` → `z.ZodIssueCode.custom`.
- `lib/api/admin/category-schemas.ts` → **no deprecated calls found**.
- ⚠ Deprecation only *fires* under zod v4; installed zod is **3.25.76**, so warnings depend on which zod the analyzer resolves. Tie to the dependency-drift item above.
- ⚠ context.md "audit tiptap in **chat-window**" — chat-window has **no tiptap**; Tiptap (`StarterKit` + `Placeholder`) lives in `components/shared/rich-text-editor.tsx`.

## Verification Snippet

```bash
# from frontend/ — re-confirm the live state this map is built on
for f in $(grep -rlE 'React\.' --include=*.tsx --include=*.ts components app lib hooks); do \
  grep -qE 'import \* as React|^import React' "$f" || echo "UMD: $f"; done; \
grep -nE '\.email\(|ZodIssueCode' lib/auth/schemas.ts; \
node -p "['zod','@hookform/resolvers'].map(p=>p+': '+require(p+'/package.json').version)"
```
