# Development Roadmap

This project follows a strict phased delivery plan. Each phase must build cleanly and pass its verification checks before advancing.

---

## Phase 0 — Project Audit & Architecture (Current)
- [x] Inspect workspace & toolchain (`Node v24.14.0`, `npm 11.9.0`, `Git 2.53.0`)
- [x] Define architecture, folder structure, DB schema, security model, and roadmap
- [x] Second engineering review: customer session security, multi-role action-level RBAC, composite multi-tenant FKs, MAD/localization/tax rules, order/payment integrity (voids & refunds), complete RLS matrix, Upstash rate limiting
- [ ] User review & approval of Phase 0 remaining architectural decisions

## Phase 1 — Foundation
- Initialize Git repository, Next.js (App Router, TypeScript strict), Tailwind CSS, ESLint, Prettier, shadcn/ui, Lucide icons.
- Configure Supabase clients (browser, server, server-only admin) and `.env.example` (including Upstash Redis env vars).
- Author initial SQL migrations for:
  - Core schema with composite multi-tenant FKs (`UNIQUE (restaurant_id, id)`)
  - `employee_roles` & `role_permissions` (action-level RBAC)
  - `customer_sessions` & `restaurant_order_counters`
  - Complete RLS policies for all 27 tables and `auth_has_permission` helper
- Implement staff/admin authentication (`/login`), multi-role employee resolution, action-level RBAC guards (`requirePermission`), locale/currency formatting helpers (`MAD` default), Upstash Redis rate limiter (with dev fallback), structured logging, error handling, and Vitest setup.
- **Exit Criteria**: App builds, auth & action-level RBAC guards work, migrations apply cleanly, foundation tests pass.

## Phase 2 — Core Backend
- Implement repositories, Zod schemas, services, and atomic PostgreSQL RPCs for:
  - Restaurant & localization/tax settings management (`MAD`, `fr-MA`, `Africa/Casablanca`, `INCLUSIVE`/`EXCLUSIVE` tax)
  - Tables, QR token generation/rotation/revocation, `table_sessions`, and `customer_sessions` (`HttpOnly` cookie issuance, validation, revocation)
  - Categories, products, product options/values
  - Idempotent order creation with `restaurant_order_counters`, price & tax snapshots, and order state machine (`transition_order_status` with post-payment cancellation recalculation)
  - Idempotent atomic payment recording (`record_table_payment`), payment voiding (`void_table_payment`), refunds (`record_table_refund`), and session closure (`close_table_session` revoking `customer_sessions`)
  - Waiter calls, authenticated staff Realtime, and customer SSE/polling order stream
- Add realistic development `seed.sql` (Moroccan restaurant defaults in `MAD`) and integration tests for order/payment/concurrency/multi-tenant FK invariants.
- **Exit Criteria**: All core backend flows and concurrency/idempotency/void/refund/RBAC tests pass.

## Phase 3 — Customer Interface (`/menu/[qr_token]`)
- Mobile-first menu browsing (locale-formatted `MAD` prices), product customization modal, cart drawer, order submission, `HttpOnly` session recovery across refreshes, live order status tracker (SSE + polling fallback), waiter call, and bill request.
- Accessible, theme-token-driven components easy to restyle later.

## Phase 4 — Kitchen Interface (`/kitchen`)
- Real-time order queue (authenticated Realtime + resync), daily sequential order numbers, elapsed prep timer, one-click status progression (`NEW` → `ACCEPTED` → `PREPARING` → `READY`), cancellation with reason, and reconnection resync.

## Phase 5 — Staff Interface (`/staff`)
- Action-gated unified staff dashboard supporting single-role and multi-role employees:
  - Waiter panel (`waiter_calls:view`, `orders:deliver`): live waiter calls, ready-to-deliver orders, active table overview.
  - Cashier panel (`payments:view_bill`, `payments:record`, `payments:void`, `payments:refund`, `sessions:close`): active table sessions, itemized bill calculation with tax/service breakdown, multi-method/split payment recording, void/refund handling, overpayment guard, and session closing.

## Phase 6 — Admin Interface (`/admin`)
- Restaurant info & localization/tax settings, menu/category/option CRUD, availability toggles, table & QR code management (downloadable/printable QR, rotation/revocation), employee & multi-role assignment management, immutable audit log viewer, and operational/sales statistics.

## Phase 7 — Loyalty & Feedback
- Phone OTP verification for loyalty accounts, stamp earning on confirmed paid orders (once per order), reward configuration & server-side redemption, private session feedback, and neutral Google Review invitation.

## Phase 8 — Testing & Deployment
- Comprehensive unit, integration, E2E (Playwright), security/RLS, action-level RBAC, customer session isolation, and responsive tests.
- Production deployment guide for Vercel + hosted Supabase + Upstash Redis.
