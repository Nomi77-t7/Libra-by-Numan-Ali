# LIBRA — Architecture

Each part is marked **Built** (works in this repo today) or **Planned** (not built).

## 1. Overview — Built

LIBRA is a Next.js 14 front end with an **in-browser API**. The screens call `/api/...` paths exactly as they would call a real server, but the calls are answered by a router inside the browser (`lib/store.ts`), and data is saved in `localStorage` under the key `libra-store-v2`.

```
Screens (app/*)
   │  route guard: session + role
   ▼
api() helper  (components/app/kit.tsx)
   ▼
Request router  (lib/store.ts → request())
   │  checks role → validates body → applies business rules
   ▼
Store  (localStorage)  +  append-only audit log
```

Because the paths and rules already match a REST design, a real backend can replace the router without changing the screens.

## 2. Authentication — Built (demo level)

- `POST /api/auth/login` checks email and password and stores the signed-in user id as the session.
- `POST /api/auth/logout` clears it.
- Pages are wrapped in a `Guard` component: guests are sent to `/login?next=…`, and a user with the wrong role is sent to their own home.
- **Student QR card:** `GET /api/card` returns a token of the form `LIBRA1.<userId>.<timestamp>.<cardVersion>.<checksum>`, valid for 60 seconds. `POST /api/verify` rejects a bad checksum, an expired code, or an old card version (after a card is reissued).

**Limit:** passwords and the checksum live in browser storage. This is for demonstration only.

## 3. API endpoints — Built (in-browser)

| Method | Path | Who | Purpose |
|---|---|---|---|
| POST | `/api/auth/login` | Public | Sign in |
| POST | `/api/auth/logout` | Signed in | Sign out |
| GET | `/api/card` | Student | 60-second QR token |
| POST | `/api/verify` | Staff | Verify a card or look up a student |
| POST | `/api/loans` | Staff | Issue a copy |
| POST | `/api/loans/return` | Staff | Return a copy, compute fine |
| POST | `/api/loans/:id` | Staff | Mark fine paid / copy lost |
| POST | `/api/books` | Staff | Add a book |
| PATCH | `/api/books/:id` | Staff | Edit a book |
| DELETE | `/api/books/:id` | Admin | Delete a book with no loan history |
| POST | `/api/books/:id/copies` | Staff | Add copies |
| PATCH | `/api/copies/:id` | Staff | Reshelve / lost / found |
| DELETE | `/api/copies/:id` | Staff | Delete a copy with no loan history |
| POST | `/api/users` | Staff | Create account (staff accounts: admin only) |
| PATCH | `/api/users/:id` | Staff | Limit, suspend, reset password, reissue card |
| POST | `/api/reservations` | Signed in | Reserve or join waiting list |
| PATCH | `/api/reservations/:id` | Owner / staff | Cancel |
| GET | `/api/stats` | Staff | Dashboard data |

Errors use HTTP-style codes: 401 not signed in or bad card, 403 not allowed, 404 not found, 409 rule conflict, 422 invalid input.

## 4. Security boundaries

- **Role check first:** every endpoint verifies the role before doing anything. The route guard in the browser only improves the experience; the endpoint check is the real boundary.
- **Validation:** the router validates every field (length, type, range, format) and rejects bad input with a 422.
- **Audit log:** sign-ins, issues, returns, stock changes, fines and account changes are logged with actor and time. Entries are only added, never edited.
- **Secrets:** the repo contains no API keys, tokens or `.env` files, and `.gitignore` blocks them.
- **Known limit:** because everything runs in the browser, a technical user could edit their own `localStorage`. Real enforcement needs the planned backend.

## 5. Database access rules — Planned

Today the "database" is one JSON object in `localStorage` with these collections: `users`, `books`, `copies`, `loans`, `reservations`, `audit`. The planned PostgreSQL schema uses the same tables:

| Table | Access rule |
|---|---|
| `users` | Student reads own row; staff read students; only admin creates staff |
| `books`, `copies` | Everyone reads books; staff write; only admin deletes books |
| `loans` | Student reads own; staff read and write |
| `reservations` | Student reads and cancels own; staff all |
| `audit_logs` | Staff read; written by the server only; no update or delete |

These would be enforced with row-level security so the rules hold even if the client is bypassed.

## 6. Tech stack (free tier)

**Built:** Next.js 14 · React 18 · TypeScript · Tailwind CSS · GSAP · Lenis · qrcode.react · jsQR. Hosted on GitHub plus Netlify or Vercel free tier.

**Planned:** Supabase free tier (Postgres, Auth, row-level security) and API route handlers on Vercel.

## 7. Business rules

14-day loans · PKR 20 per late day · PKR 1,500 lost-book fee · 3-day reservation hold · 60-second QR · default limit 3 books. Eligibility fails if the student is suspended, at their limit, has an overdue book, or has unpaid fines.
