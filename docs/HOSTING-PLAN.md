# One Stack for Every Site — Hosting Plan

_Started Dec 4, 2026. Living document: check boxes off as we go._

## Goal

Run every site on the same few services, so there is one way to build, deploy and pay for everything.

| Service | Job for every site |
|---|---|
| **GitHub** | All code, one repo per site |
| **Cloudflare** | Hosting (Pages), server code (Workers), file storage (R2), DNS |
| **Supabase** | Database, logins, image storage |
| **Stripe** | Payments (a service, not a host — stays no matter what) |
| **Resend** (or similar) | Order / notification emails (replaces Gmail SMTP, which Workers can't use) |

**Goes away when done:** Render, Vercel, MongoDB Atlas, Backblaze B2, Cloudinary.

Domain registrars do not have to change (ownyourchurch is at Porkbun — fine). Only hosting moves.

---

## The sites

| Site | Repo | Today | Move effort |
|---|---|---|---|
| Own Your Church | `own-your-church` | Cloudflare + Supabase | ✅ Already there — the model to copy |
| The Bluff | `thebluffchurch2010/thebluffwebsite` | Cloudflare + Supabase | ✅ Already there |
| Grace & Grit | `Graceandgrithomeco` | Supabase (gallery) + ? host | Small |
| Bunyards Coin & Stamps | `bunyards-coin-stamps` | Render + MongoDB + B2 + Cloudinary | Medium |
| BullionDealerPro | `bullion-dealer-pro` | Render + MongoDB + Stripe + JWT | Largest — do last |
| ~~Bunyards-Coins~~ | `Bunyards-Coins` | Empty repo | Delete it |

---

## Phase 0 — Decisions & accounts (do first)

- [ ] **Supabase plan.** Free plan allows ~2 active projects; OYC + The Bluff likely use those. Pick one:
  - **A (free):** one shared Supabase project for Bunyards + BullionDealerPro + Grace & Grit, each site's tables in its own schema (`bunyards.*`, `bdp.*`, `gg.*`).
  - **B (~$25/mo Pro):** one project per site.
  - Recommendation: **A** to start; upgrade later if one site outgrows it.
- [ ] **Two groups of accounts** (because of the OYC hand-off model):
  - _Cube's businesses_ (Bunyards, BullionDealerPro, Grace & Grit): Cube's Cloudflare + Supabase.
  - _Each church site_: its own Cloudflare + Supabase in the church's name, handed over at the end. Never put a church inside Cube's accounts.
- [ ] Note who owns each domain and where DNS lives today (bunyardscoins.com, bulliondealerpro.com, graceandgrithomeco.com).
- [ ] Copy every Render environment variable into a password manager before anything is shut off.
- [ ] Set up a Resend account (or similar) + verify the sending domains.

---

## Phase 1 — Grace & Grit (small)

- [ ] Confirm where it's hosted today.
- [ ] Create Cloudflare Pages project from `Graceandgrithomeco` repo.
- [ ] Check the Supabase gallery + RLS still work from the new host (allowed URLs / CORS in Supabase).
- [ ] Check the admin tool pages (estimate, contract, invoice, cards), Herd Book, monthly-expenses app.
- [ ] Point graceandgrithomeco.com at Cloudflare Pages. Keep the old host up a week, then remove.

---

## Phase 2 — Bunyards Coin & Stamps (medium)

### Fix first (bugs found Dec 4, exist today on Render)
- [ ] **Trading sheet doesn't save.** `server.js` uses `client.db('bunyards')` but `client` is never defined, so `GET /api/trading/rows` always returns empty and `POST` fails. (TV board no longer depends on it.)
- [ ] **`/product/:id` serves `public/product.html`, which doesn't exist.**

### Data: MongoDB → Supabase Postgres
| Mongo | Supabase table |
|---|---|
| `Product` | `bunyards.products` |
| `Order` | `bunyards.orders` |
| `Transaction` (ledger) | `bunyards.ledger` |
| `trading_rows` | `bunyards.trading_rows` |
| sessions (connect-mongo) | not needed — use Supabase Auth |

- [ ] Write the tables + RLS (public can read products; only admin writes).
- [ ] Export Mongo data → import into Supabase.
- [ ] Move product photos from B2/Cloudinary → R2 (or Supabase Storage) and update image URLs.

### Server routes → Cloudflare Workers (Pages Functions)
| Route(s) | Notes |
|---|---|
| `/api/products`, `/api/products/:id` | Could read Supabase directly from the page instead |
| `/api/admin/*` (products, orders, ledger) | Behind Supabase Auth admin check |
| `/api/admin/login`, `logout`, `check` | Replace with Supabase Auth |
| `/api/trading/rows` | Admin write, public read |
| `/api/checkout` + `/webhook` | Stripe — works in Workers (use `constructEventAsync`) |
| `/api/order-notify` | Email via Resend instead of Gmail/nodemailer |
| `/api/shipping-rates` | Shippo — plain fetch, ports as-is |
| `/api/metals/:sym` | Yahoo spot feed with 60s cache (Cache API or KV) |
| `/api/qr/*`, `/qr-upload` | Phone photo upload; in-memory tokens → KV or Supabase table |

- [ ] Static pages (`public/`) → Cloudflare Pages. TV board `/trading-tv` should work unchanged.
- [ ] New Stripe webhook endpoint + secret for the new URL (test mode first).
- [ ] Full test: browse, buy (test card), order email, admin edit, trading sheet, TV board, QR photo upload.
- [ ] Cutover: point bunyardscoins.com at Cloudflare; keep Render running 1–2 weeks; then shut down.

---

## Phase 3 — BullionDealerPro (largest, last)

- [ ] Inventory: users, JWT auth, Stripe (subscriptions?), gold-api.com feeds, AdSense/Analytics/affiliate pages.
- [ ] Users → Supabase Auth. Plan for existing members (password reset email or magic link on first login).
- [ ] Mongo collections → `bdp.*` tables.
- [ ] Stripe customers/subscriptions: keep the same Stripe account; map Stripe customer IDs to Supabase users; new webhook URL.
- [ ] Static app → Cloudflare Pages; API → Workers.
- [ ] Run side-by-side, then switch the domain. Keep Render until a full billing cycle passes cleanly.

---

## Phase 4 — Shut down & clean up

- [ ] Cancel Render services.
- [ ] Delete MongoDB Atlas clusters (after a final export kept somewhere safe).
- [ ] Remove Backblaze B2 + Cloudinary once all images are moved.
- [ ] Remove anything left on Vercel.
- [ ] Delete empty `Bunyards-Coins` repo.
- [ ] Rotate any keys that lived in Render env vars.

---

## Church sites (OYC model)

Already on the target stack. For each new church: new Cloudflare + Supabase accounts in the church's name, deploy from the shared OYC codebase, hand over. Nothing to migrate.

---

## Status log

- **Dec 4, 2026** — Plan written. New Bunyards TV board committed to `main` (`ed283eb`, `c8ab4ee`); confirm it's live at bunyardscoins.com/trading-tv after Render deploy.
