# LIBRA — Smart University Library

A web app for running a university library: students carry a digital QR library card, librarians scan it at the desk to issue and return books, and the system applies borrowing limits, fines, reservations and an audit log automatically.

> **Status:** front-end build. Every screen and rule works end to end, but data is stored in the browser (`localStorage`). There is no server or database yet. See [ARCHITECTURE.md](./ARCHITECTURE.md).

## The problem

University libraries often run on paper registers and manual checks. That causes:

- no reliable way to confirm a person is a real, active student
- lost track of who has which book, and when it is due
- fines worked out by hand and disputed later
- no record of who changed stock or issued a book

LIBRA replaces this with one flow: **verify the student → check eligibility → issue → return → fine → audit.**

## Scope

**In this build**
- Public catalogue with search and filters, and book detail pages
- Student digital card: a QR code that refreshes every 60 seconds
- Librarian desk: scan or look up a student, issue and return copies
- Inventory: add and edit books, add copies, reshelve, mark lost or found
- Student accounts: create, suspend, change borrow limit, reset password, reissue card
- Reservations with a waiting list
- Fines and lost-book handling
- Live dashboard and append-only audit log
- Animated landing page with a scroll journey

**Not in this build**
- A real backend, database or shared data between devices
- Real authentication and password hashing
- Email or SMS notifications
- Payments (fines are marked paid by a librarian)

## User roles

| Role | Can do |
|---|---|
| **Guest** | Browse the catalogue and book pages |
| **Student** | Own card, own loans and fines, reserve and cancel own reservations |
| **Librarian** | Everything staff-side: verify, issue, return, fines, inventory, student accounts, reservations, audit log |
| **Admin** | Everything a librarian can, plus delete books and create staff accounts |

## Workflows

1. **Borrow:** student opens *My Card* → librarian opens *Verify* and scans the QR → system shows eligible or not (with reasons) → librarian opens *Issue/Return* and issues a copy.
2. **Return:** librarian enters the copy code → system computes any fine → copy goes to *Returned* → librarian reshelves it. If someone is waiting, the copy is held for them.
3. **Reserve:** student opens a book with no free copy → joins the waiting list → when a copy is returned it is held for 3 days.
4. **Lost book:** librarian reports the loan lost from *Fines* → the late fee plus the replacement fee is charged.

## Business rules

| Rule | Value |
|---|---|
| Loan period | 14 days |
| Late fine | PKR 20 per day |
| Lost book fee | PKR 1,500 (plus late fine) |
| Reservation hold | 3 days |
| QR card validity | 60 seconds |
| Default borrow limit | 3 books |

A student is **not eligible** to borrow if they are suspended, at their borrow limit, have an overdue book, or have unpaid fines. A book with loan history cannot be deleted (mark copies lost instead). Every issue, return, stock change and account change is written to the audit log.

## Run it locally

Requires **Node.js 18.17 or newer**.

```bash
npm install
npm run dev        # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

No environment variables are needed.

## Demo accounts

Open `/login` and tap one of the **Admin / Librarian / Student** buttons to fill the credentials. The **Reset demo data** button restores the starting data.

## Deploy

- **Netlify:** import the GitHub repo, build command `npm run build`. Netlify detects Next.js automatically.
- **Vercel:** import the repo and deploy with the defaults.

## Project layout

```
app/            pages (one folder per route)
components/     shared UI, scroll journey, shelf, app screens
lib/data.ts     catalogue seed data
lib/store.ts    in-browser store and API router (rules live here)
public/journey  landing page images
```

## Tech

Next.js 14 (App Router) · React 18 · TypeScript · Tailwind CSS · GSAP · Lenis · qrcode.react · jsQR
