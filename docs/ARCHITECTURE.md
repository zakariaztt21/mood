# System Architecture

## 1. Architectural Style: Modular Monolith

The platform is built as a **Modular Monolith** using Next.js (App Router) and Supabase (PostgreSQL, Auth, Realtime, Storage). Business domains are isolated into feature modules with strict boundaries between:

1. **Presentation Layer** (`src/app/**`, `src/components/**`): React Server/Client Components, accessible shadcn/ui primitives, and UI state. Zero direct SQL or business-rule decisions.
2. **Application / Service Layer** (`src/features/<domain>/services/**`): Use-case orchestration, state-machine enforcement, action-level permission checks (`requirePermission`), and transaction coordination.
3. **Data Access / Repository Layer** (`src/features/<domain>/repositories/**`): Typed Supabase queries and PostgreSQL RPC invocations.
4. **Validation & Domain Types** (`src/features/<domain>/schemas/**`, `src/types/**`): Zod schemas and TypeScript strict types shared across client/server boundaries.

---

## 2. Technology Stack

| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| Framework | Next.js (App Router) + TypeScript (`strict: true`) | Unified SSR, API routes, Server Actions, and React UI in one deployable unit |
| Styling & UI | Tailwind CSS + shadcn/ui + Lucide icons | Theme-token-configurable, accessible primitives easy to restyle later |
| Database | PostgreSQL (via Supabase) | Strong relational integrity, composite FKs, `NUMERIC` precision, partial unique indexes, atomic RPCs |
| Auth | Supabase Auth | Email/password for staff/admin; phone OTP for optional customer loyalty |
| Realtime | Supabase Realtime (staff) + SSE/polling (customer) | Live kitchen/waiter updates with RLS; isolated SSE stream for customer sessions |
| Rate Limiting | Upstash Redis (`@upstash/ratelimit`) | Serverless-compatible sliding-window rate limiting across edge/lambda instances |
| Storage | Supabase Storage | Menu item images and restaurant branding assets |
| Validation | Zod | Runtime schema validation at every API and Server Action boundary |
| Testing | Vitest + Playwright (Phase 8) | Unit/integration tests for services & DB rules; E2E for critical flows |

---

## 3. Recommended Folder Structure

```text
├── docs/                           # Architecture, schema, security, roadmap
├── supabase/
│   ├── migrations/                 # Version-controlled SQL migrations
│   └── seed.sql                    # Realistic development seed data (MAD, fr-MA defaults)
├── src/
│   ├── app/                        # Next.js App Router (routes & API endpoints)
│   │   ├── (public)/
│   │   │   └── menu/[qr_token]/    # Customer mobile-first interface
│   │   ├── (auth)/
│   │   │   └── login/              # Staff/Admin login
│   │   ├── (dashboard)/
│   │   │   ├── kitchen/            # Kitchen interface
│   │   │   ├── staff/              # Waiter & Cashier interface (action-gated)
│   │   │   └── admin/              # Admin interface
│   │   └── api/                    # Public QR, session, order, SSE, health endpoints
│   ├── components/
│   │   ├── ui/                     # Reusable shadcn/ui primitives
│   │   └── shared/                 # Layout shells, status badges, error boundaries
│   ├── features/
│   │   ├── auth/                   # Session resolution, multi-role & action-level RBAC guards
│   │   ├── restaurants/            # Restaurant, localization, tax & settings management
│   │   ├── tables/                 # Tables, QR tokens, table_sessions, customer_sessions
│   │   ├── menu/                   # Categories, products, options
│   │   ├── orders/                 # Order creation, state machine, kitchen/waiter ops
│   │   ├── payments/               # Atomic payments, voids, refunds, bill calculation, session closing
│   │   ├── waiter-calls/           # Waiter/bill call lifecycle
│   │   ├── loyalty/                # OTP accounts, stamps, rewards (Phase 7)
│   │   ├── feedback/               # Private feedback & neutral Google Review (Phase 7)
│   │   └── analytics/              # Admin operational & sales reporting
│   ├── lib/
│   │   ├── supabase/               # Browser, server, and server-only admin clients
│   │   ├── formatting/             # Locale-aware currency (MAD default) & date formatters
│   │   ├── validation/             # Shared Zod helpers
│   │   ├── rate-limit/             # Upstash Redis rate limiter (dev in-memory fallback)
│   │   ├── logging/                # Structured logger
│   │   └── errors/                 # Typed domain & HTTP error classes
│   └── types/                      # Generated DB types & shared domain contracts
└── tests/                          # Unit, integration, and E2E tests
```

---

## 4. Key Architectural Decisions

### 4.1 Server-Side Authoritative Calculations & Tax Handling
- The browser **never** supplies authoritative prices, order totals, tax rates, payment statuses, or loyalty stamp counts.
- `restaurant_settings` defines `currency_code` (default `'MAD'`), `default_language` (`'fr'`), `default_locale` (`'fr-MA'`), `tax_rate`, `tax_mode` (`'INCLUSIVE' | 'EXCLUSIVE'`), and `service_charge_rate`, while `restaurants.timezone` defaults to `'Africa/Casablanca'`.
- **Tax-Inclusive (`INCLUSIVE`)**: Menu prices already include tax. Given `gross_subtotal` (sum of line totals):
  - `net_subtotal = ROUND(gross_subtotal / (1 + tax_rate), 2)`
  - `tax_amount = gross_subtotal - net_subtotal`
  - `service_charge_amount = ROUND(gross_subtotal * service_charge_rate, 2)`
  - `total_amount = gross_subtotal + service_charge_amount`
- **Tax-Exclusive (`EXCLUSIVE`)**: Menu prices exclude tax. Given `net_subtotal`:
  - `tax_amount = ROUND(net_subtotal * tax_rate, 2)`
  - `service_charge_amount = ROUND(net_subtotal * service_charge_rate, 2)`
  - `total_amount = net_subtotal + tax_amount + service_charge_amount`
- Each order snapshots `tax_rate_snapshot`, `tax_mode_snapshot`, `service_charge_rate_snapshot`, `subtotal`, `tax_amount`, `service_charge_amount`, and `total_amount` so historical bills remain immutable if restaurant settings change later.

### 4.2 Atomic Database RPCs & Concurrency Control
Critical state transitions execute inside PostgreSQL `SECURITY DEFINER` RPCs using consistent lock ordering (`table_sessions` → `orders` → `payments`) with `SELECT ... FOR UPDATE`:
- `create_table_order(...)`: Validates active table & QR token, validates or opens the active `table_session` (lazy session creation on first order/call), acquires `FOR UPDATE` on `table_sessions`, atomically increments `restaurant_order_counters` for `order_date` in `restaurants.timezone`, enforces `idempotency_key`, snapshots menu prices and tax/service settings, inserts order + items, and recalculates `table_sessions.payment_status`.
- `transition_order_status(...)`: Locks `orders` (and `table_sessions` if cancelling), enforces the valid order state machine, prevents concurrent duplicate kitchen acceptance, and on `CANCELLED`, recalculates `table_sessions.payment_status` (marking `OVERPAID` if `total_paid > total_due`).
- `record_table_payment(...)`: Locks `table_sessions`, sums non-cancelled orders (`total_due`) and net completed payments (`SUM(PAYMENT) - SUM(REFUND)`), rejects overpayment, enforces `idempotency_key`, inserts `PAYMENT`, and updates `payment_status` (`UNPAID` → `PARTIALLY_PAID` → `PAID`).
- `void_table_payment(...)`: Locks `table_sessions` and `payments`, marks a `COMPLETED` payment as `VOIDED` with `voided_by_employee_id` and `void_reason` (never deleting rows), and recalculates `payment_status`.
- `record_table_refund(...)`: Locks `table_sessions`, verifies `total_paid > total_due` (e.g., when an order was cancelled after payment), records a `REFUND` row in `payments` up to the overpaid delta, and updates `payment_status` back to `PAID`.
- `close_table_session(...)`: Locks `table_sessions`, verifies `payment_status = 'PAID'` (or `total_due = 0 AND net_paid = 0`), sets `status = 'CLOSED'`, and revokes all active `customer_sessions` for that `table_session_id`.

### 4.3 Customer Ordering & Session Lifecycle
1. **Scan**: Customer scans `/menu/[qr_token]`. Server validates `qr_token` and checks for an existing `customer_session_token` `HttpOnly` cookie.
2. **Session Bootstrap**: If the customer already has a valid `customer_session_token` for an active `table_session`, all submitted orders for that session are immediately loaded. Otherwise, the menu loads without creating an empty `table_session`; the `table_session` (`status = 'OPEN'`) and `customer_sessions` cookie are created atomically on the first order or waiter call.
3. **Multiple Orders & Refresh Recovery**: Subsequent orders reuse the same `table_session_id` (enforced by `uq_active_session_per_table`). Refreshing or reopening `/menu/[qr_token]` sends the `HttpOnly` cookie, recovering full access to all session orders.
4. **Bill Request & Settlement**: Tapping "Request Bill" creates a `waiter_calls` (`BILL`) entry and sets `table_sessions.status = 'BILL_REQUESTED'`. The cashier views the complete session bill, records one or more payments (including split payments), and closes the session.
5. **Closure & Next Party**: Closing sets `table_sessions.status = 'CLOSED'` and revokes all `customer_sessions` for that session. The next diner scanning the QR code starts a brand-new `OPEN` session cleanly.

### 4.4 Realtime & Reconnection Fallback
- **Staff/Kitchen**: Subscribe to authenticated Supabase Realtime (`Postgres Changes`) filtered by `restaurant_id` (enforced by RLS). On reconnect or visibility change, trigger an immediate state resync query.
- **Customer**: Subscribe to a server-authenticated SSE stream (`GET /api/public/orders/stream`) with polling fallback (`GET /api/public/orders`), gated by `qr_token` + `HttpOnly` `customer_session_token`.

### 4.5 Future AI Module Boundary
- AI features (feedback categorization, owner summaries, menu recommendations) will live under `src/features/ai/` behind an explicit interface, invoked strictly server-side, and gated by `restaurant_settings.ai_features_enabled`. No core ordering, kitchen, waiter, or cashier path may depend on AI availability.
