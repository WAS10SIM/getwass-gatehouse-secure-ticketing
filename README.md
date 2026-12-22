# Gatehouse — Secure Event Ticketing (Demo Concept)

Fictional concept sample: a premium event-ticketing platform showcasing
fullstack security architecture. **Static showcase only** — the seat map,
cart, checkout validation, rate-limit simulation and audit log run entirely
in the browser. There is no live backend, database, login or payment, no
real events, and no data leaves the visitor's device. All prices are demo
prices; the WhatsApp number in the footer is a labelled placeholder.

## What's demonstrated

- Event catalogue (3 fictional events) with category pricing (Premium /
  Standard / Balcony, demo MAD)
- Seat map (rows A–F × 10) with taken seats, per-order cap of 8
  (anti-scalping), 10-minute hold timer with expiry/release
- Cart with subtotal, demo 5% service fee and total; the hero ticket is a
  shared object that updates live with selected seats and total
- Checkout form validation (name, email, Moroccan phone, terms), honeypot
  anti-bot field, and a visible rate-limit simulation (4 invalid attempts
  in 30s → 15s cooldown, HTTP 429 pattern)
- Security design section: auth/sessions, RBAC matrix
  (guest/buyer/organizer/admin), CSRF, CSP/HSTS and other security
  headers, anti-fraud/anti-bot controls, signed rotating QR tickets,
  append-only audit log (live demo log mirrors the shape), idempotency +
  transactional seat holds, secrets management
- Code tabs: Zod schema validation + transactional checkout, `vercel.json`
  security headers, token-bucket rate limiting, security-focused tests
  (tampered totals, double-sell race, CSRF, credential stuffing, RBAC,
  ticket reuse), and a GitHub Actions → Vercel pipeline

## Production architecture (design, not a running system)

- **Frontend:** static-exported catalogue/event pages (Vercel-ready,
  cacheable) with interactive islands for seat map and checkout.
- **API:** authenticated route handlers for holds, checkout, transfers and
  gate scanning; each runs auth → RBAC → CSRF → rate-limit → schema
  validation, in that order. Prices are always recomputed server-side.
- **Data:** Postgres, unique constraint on `(event_id, seat_id)`,
  transactional holds with TTL, append-only `audit_log`, least-privilege
  roles, encrypted backups.
- **Payments:** hosted fields from a PCI-compliant provider (card data
  never touches this codebase), idempotency keys, signed webhooks.
- **Tickets:** signed (HMAC/Ed25519), short-lived rotating QR tokens,
  verified server-side at the gate, single-use by atomic state flip.
- **Delivery:** GitHub Actions — lint, typecheck, tests (incl. security
  suite), `npm audit`, build; Vercel preview per PR, production on merge
  to `main`. Secrets live in platform env vaults, never in the repo.

## Honest scope

Demo events, venues, prices and contact details are placeholders.
Controls described are the design this concept demonstrates — not claims
about a running production system, and there are no clients, reviews or
usage statistics.
