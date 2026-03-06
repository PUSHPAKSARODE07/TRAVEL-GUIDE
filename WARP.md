# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Commands and workflows

### Setup
- Install root dependencies (Next.js app + shared tooling):
  - `npm install`
- Install backend dependencies (Express auth server in `server/`):
  - `npm install --prefix server`

### Local development
- Run frontend + backend together (recommended for local auth server):
  - `npm run dev`
  - Runs `next dev` and `npm --prefix server run dev` via `concurrently`.
- Frontend only (Next.js dev server on port 3000):
  - `npm run dev:web`
- Backend only (Express auth server on port configured by `PORT`, default 4000):
  - `npm run dev:server`

### Build & production
- Build the Next.js app for production:
  - `npm run build`
- Start the built Next.js app:
  - `npm run start`
- Build the auth server (TypeScript -> JS):
  - `npm run build --prefix server`
- Start the built auth server:
  - `npm start --prefix server`

### Linting
- Lint the frontend / shared TypeScript & React codebase:
  - `npm run lint`

### Testing
- There are currently **no project-level test scripts** defined in the root or `server/` `package.json`, and no app-owned `*.test.*` / `*.spec.*` files outside `node_modules`. If tests are added later, prefer wiring them through `npm test` (root and/or `server/`) and update this section.

### Environment configuration

#### Frontend (`.env.local` in repo root)
Next.js automatically loads `.env.local` from the project root.

- Local auth server (default dev):
  - `NEXT_PUBLIC_API_URL=http://localhost:4000`
- Supabase auth (preferred when you have a real DB):
  - `NEXT_PUBLIC_SUPABASE_URL=your-project-url`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key`

When Supabase vars are present, the frontend uses Supabase Auth. When they are absent but `NEXT_PUBLIC_API_URL` is set, `/auth/*` calls are proxied to that backend.

#### Backend (`server/.env` or shared via root env file)
The Express auth server reads env vars either from `server/.env` or from the same env file used by the root when started via `npm run dev`.

Key variables (see `README.md` for full examples):
- `PORT` (default 4000)
- `CLIENT_ORIGIN` (e.g. `http://localhost:3000`)
- `JWT_SECRET`
- `USERS_FILE` (path to JSON file backing the user store, e.g. `./data/users.json`)
- Cookie / token lifetime configuration via `TOKEN_EXPIRES_DAYS`, `COOKIE_NAME`, `RESET_TOKEN_EXPIRES_MINUTES` (see `server/src/env.ts` / usages).

#### Deployment notes
For Vercel deployments, ensure at minimum:
- `NEXT_PUBLIC_API_URL` points to the live auth backend (or configure rewrites as described in `README.md`).
- All backend secrets (`JWT_SECRET`, etc.) are set wherever the Express server is deployed.

## Architecture overview

### High-level layout
- **Frontend**: Next.js App Router in `app/`, TypeScript + Tailwind-based festival-night travel UI.
- **Backend**: Express auth server in `server/`, written in TypeScript, compiled to Node ESM.
- **Design system**: Shadcn-style UI primitives in `components/ui/` reused across pages.
- **Auth integration**: A shared React auth context in `components/auth/auth-provider.tsx` that can talk either to the local Express server or to Supabase, depending on env vars.
- **AI layer**: Next.js API routes under `app/api/gemini/*` and related helpers in `lib/gemini` (and `lib/currency`) that encapsulate AI itinerary / chat / budget logic.

### Frontend application structure (Next.js App Router)

- `app/layout.tsx` defines the root HTML shell, global fonts, and wraps the tree with `Providers` from `app/providers.tsx`.
  - `Providers` is a client component that nests global context providers, currently:
    - `AuthProvider` from `components/auth/auth-provider.tsx`.
    - `Toaster` from `components/ui/toaster` for app-wide notifications.
- `app/page.tsx` is the public landing page assembling the main hero, chatbot, and search experience using components like `Navbar`, `HeroSection`, `MoodSelector`, `AIChatbot`, `ParticleBackground`, and `TripSearchBar`.
- Auth-related routes:
  - `app/login/page.tsx` and `app/signup/page.tsx` are **client components** that:
    - Consume `useAuth()` from `AuthProvider` to perform login/signup.
    - Drive form state and call `login`/`signup` methods.
    - Show inline error / success messages and use the `toast` hook for UX.
  - `app/forgot-password/page.tsx` and `app/reset-password/page.tsx` (not listed here line-by-line) follow the same pattern, ultimately calling `lib/auth-api` functions that hit the Express backend.
- Protected routes:
  - `app/journeys/page.tsx` is a client-only, authenticated page.
    - It calls `useAuth()` and redirects anonymous users to `/login` using `useRouter().replace()` once `isLoading` is false.
    - When a user is present, it renders the “My Journeys” shell (currently a placeholder for future saved itineraries).

**Guidance for new features:** any page that needs auth-state awareness should either:
- Be a client component and call `useAuth()` directly, or
- Defer to a client wrapper that uses `useAuth()` and handles redirect / gating, keeping server components clean.

### Auth flow and switching between backends

The auth system is deliberately split so the UI can work with either a local Express server or Supabase Auth:

- `lib/auth-config.ts` exposes `isSupabaseConfigured()`, which checks whether `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are set.
- `AuthProvider` (`components/auth/auth-provider.tsx`):
  - Uses `isSupabaseConfigured()` once to decide between:
    - **Supabase mode**:
      - Uses `createSupabaseBrowserClient()` from `lib/supabase/browser.ts`.
      - On `refresh()`, calls `supabase.auth.getUser()` and maps the Supabase user -> internal `AuthUser` shape via `mapSupabaseUser()`.
      - Subscribes to `supabase.auth.onAuthStateChange` so client state tracks server-side session changes.
      - `login()` / `signup()` call the appropriate Supabase `auth` methods.
      - `logout()` calls `supabase.auth.signOut()`.
    - **Local Express mode**:
      - Uses `lib/auth-api.ts`, which wraps `apiFetch` to hit `/auth/*` endpoints.
      - `login()`/`signup()`/`logout()`/`me()`/`forgotPassword()`/`resetPassword()` correspond to Express routes in `server/src/routes/auth.ts`.
  - Exposes a strongly typed `AuthContext` with `user`, `isLoading`, and `login`/`signup`/`logout`/`refresh` operations, consumed via the `useAuth()` hook.

**API transport details**

- `lib/auth-api.ts` always talks to **relative** paths (e.g. `/auth/login`).
- In development with a local backend (`npm run dev`):
  - The browser hits Next.js on `http://localhost:3000`.
  - `/auth/*` requests are proxied by `app/auth/[...path]/route.ts` (and the equivalent under `app/api/auth/[...path]/route.ts`) to the URL in `NEXT_PUBLIC_API_URL` (typically `http://localhost:4000`).
  - Hop-by-hop headers are filtered and cookies from the backend are passed through, enabling HTTP-only JWT cookies.
- In Supabase mode, the `/auth/*` proxy is unused; all auth goes through Supabase JS client and `lib/supabase/*`.

When updating auth, be aware that behavior is coordinated across:
- `components/auth/auth-provider.tsx`
- `lib/auth-api.ts`
- `lib/auth-config.ts`
- `lib/supabase/browser.ts` and `lib/supabase/server.ts`
- `app/auth/[...path]/route.ts` and `app/api/auth/[...path]/route.ts`
- The Express server under `server/src`

### Backend auth server (Express, TypeScript)

The backend lives under `server/` and is a minimal auth microservice with a JSON-file-backed user store.

Key pieces:

- **Entry & routing** (not fully listed here):
  - `server/src/index.ts` (entrypoint) wires up Express, middleware, and mounts `authRouter` under `/auth`.
  - `server/src/routes/auth.ts` defines the HTTP contract and request validation:
    - `POST /auth/signup` / `POST /auth/login` / `POST /auth/logout` / `GET /auth/me`.
    - `POST /auth/forgot-password` and `POST /auth/reset-password` for password reset flows.
    - Uses `zod` schemas to validate request bodies.
    - On signup/login, it sets an HTTP-only cookie via `setAuthCookie()` using env-driven `COOKIE_NAME`, `TOKEN_EXPIRES_DAYS`, and `NODE_ENV`.
    - `errorToHttp()` converts service / validation errors into `{ status, message }` suitable for an Express error handler.

- **Auth middleware**:
  - `server/src/middleware/auth.ts` exports:
    - `authRequired(req, res, next)` which:
      - Extracts a token via `extractToken()` (prefers cookie, falls back to `Authorization: Bearer` header).
      - Verifies the JWT using `JWT_SECRET` from env.
      - On success, injects `req.userId` and calls `next()`; on failure, forwards a 401 error.
    - `extractToken(req, cookieName)` encapsulates cookie vs header extraction logic.

- **Service layer**:
  - `server/src/services/auth-service.ts` contains the core auth logic:
    - `signup()` hashes the password with `bcryptjs`, creates a user via the repository, and signs a JWT.
    - `login()` validates credentials, normalizes email casing, and returns a user + JWT or throws an `AuthError`.
    - `getMe()` loads the user by ID and throws an `AuthError` if not found.
    - `forgotPassword()` generates a random token, hashes it, stores it with an expiry, and returns a reset URL pointing back to the frontend (`${CLIENT_ORIGIN}/reset-password?token=...`) for local dev.
    - `resetPassword()` validates the token by hash and expiry, then updates the password and clears reset fields.
    - Internal helpers `signToken()` and `hashToken()` centralize JWT issuing and token hashing.

- **Persistence layer**:
  - `server/src/repositories/user-repository.ts` implements a small JSON-file-backed store:
    - Reads/writes from `USERS_FILE` (configured via env).
    - Ensures the containing directory exists.
    - Uses atomic writes (tmp file + rename) to reduce corruption risk.
    - Exposes helpers:
      - `createUser()` for signup.
      - `findUserByEmail()` / `findUserById()`.
      - `setPasswordResetToken()`.
      - `findUserByResetTokenHash()`.
      - `updateUserPasswordAndClearReset()`.

When extending backend capabilities (e.g., adding profiles or saved journeys), keep the pattern:
- Route definitions in `routes/` -> input validation.
- Business logic in `services/`.
- Persistence concerns in `repositories/`.
- Cross-cutting concerns (auth, env loading) in `middleware/` and `env` modules.

### AI / Gemini and accommodations APIs

Although many implementation details live in `lib/gemini` and related helpers, the public HTTP surface is defined by App Router API routes in `app/api/`:

- `app/api/gemini/chat/route.ts`:
  - `POST` endpoint accepting a `messages` history array of `{ role: 'user' | 'assistant'; content: string }`.
  - Delegates to `generateChatReply()` in `lib/gemini` and returns `{ reply }`.
- `app/api/gemini/itinerary/route.ts`:
  - `POST` endpoint taking `destination`, `durationDays`, `needs[]`, and optional `notes`.
  - Validates basic presence/shape and calls `generateItinerary()`.
- `app/api/gemini/budget/route.ts`:
  - `POST` endpoint taking `destination`, optional `start` / `end` dates, and a `currency` choice.
  - Uses `inferLocalCurrency()` from `lib/currency` and `generateBudgetEstimate()` from `lib/gemini`.
- `app/api/accommodations/route.ts`:
  - `POST` endpoint accepting `{ optionType, destination, currency }`.
  - For `optionType === 'hotel'`, it reuses `generateBestPriceFinderSuggestions()` and normalizes results to a common hotel option shape, including derived booking URLs via `platformToUrl()`.
  - For other `optionType` values, it calls `generateAccommodationOptions()`.

New AI-backed behavior should follow this structure:
- Define request/response shape and basic validation in an `app/api/.../route.ts` file.
- Delegate to a single-purpose helper in `lib/gemini` (or a similar lib module) that holds the prompt / model-specific logic.

### Implementation log and future changes

- `README.md` contains an **Implementation log** documenting major changes (e.g. the introduction of the Express auth server and auth-aware frontend routes on 2025-12-18).
- When making substantial changes (new auth flows, saved journeys, personalization, etc.), prefer to:
  - Extend the Implementation log in `README.md` with a short summary of what changed.
  - Update this `WARP.md` file only when commands, architecture boundaries, or cross-cutting behaviors change in ways that materially affect how future Warp agents should operate in this repo.
