# Security & Authorization Model

## 1. Threat Model & Core Principles

1. **Zero Trust on Client Input**: Prices, totals, tax rates, discounts, payment status, employee roles, and `restaurant_id` are never trusted from the browser. All mutations validate payloads with Zod and derive authoritative values server-side.
2. **Strict Tenant Isolation**: Every table is protected by PostgreSQL Row Level Security (RLS) scoped to `restaurant_id` via the authenticated employee's active `employees` record, backed by composite foreign keys at the schema level.
3. **Separation of QR Identifier and Session Credential**: A physical table `qr_token` is a static table identifier, not a session secret. Customer access to active orders and table actions requires a separate, revocable `customer_session_token`.
4. **Least Privilege for Public QR Access**: Customers never receive direct database write or operational-table read permissions via the Supabase `anon` key. All public QR operations execute through hardened Next.js Route Handlers / Server Actions using strict server-side validation and rate limits.
5. **Secret Hygiene**: `SUPABASE_SERVICE_ROLE_KEY`, Upstash Redis tokens, future AI keys, and signing secrets exist strictly in server-only environment variables and are never exposed to `NEXT_PUBLIC_*` bundles.

---

## 2. Customer Session Security

### 2.1 Why `qr_token` Alone Is Insufficient
The `qr_token` is printed on a physical table card and may be photographed or bookmarked by a previous diner. Treating `qr_token` alone as an authorization credential would allow anyone outside the restaurant to view a current diner's orders, submit unauthorized orders, or request the bill.

### 2.2 Credential Lifecycle (`customer_session_token`)
- **Generation**: Generated server-side via `crypto.randomBytes(32).toString('base64url')` (256-bit CSPRNG). Only its SHA-256 hash (`token_hash`) is persisted in `customer_sessions`.
- **Storage**: Set on the customer's browser as an `HttpOnly`, `Secure` (in production), `SameSite=Lax`, `Path=/` cookie (e.g., `table_session_token`), with `Max-Age` matching the session TTL (default: 6 hours). It is never accessible to client-side JavaScript (`document.cookie`).
- **Validation**: Every customer read/write endpoint (`/api/public/orders`, `/api/public/waiter-calls`, `/api/public/feedback`, etc.) verifies:
  1. `qr_token` resolves to an active `restaurant_tables` row (`is_active = true`, `qr_revoked_at IS NULL`, `restaurants.is_active = true`).
  2. `customer_session_token` cookie hashes to a `customer_sessions` row where `revoked_at IS NULL`, `expires_at > now()`, `table_id` and `qr_token_version` match the resolved table, and the linked `table_sessions.status <> 'CLOSED'`.
- **Expiration & Revocation**:
  - Automatic expiration after `expires_at` (sliding or fixed TTL, default 6 hours).
  - **Immediate revocation** (`revoked_at = now()`) for all `customer_sessions` linked to a `table_session` when `close_table_session` transitions the session to `CLOSED`.
  - **Immediate invalidation** when an Admin rotates or revokes a table's `qr_token` (`qr_token_version` mismatch or `qr_revoked_at IS NOT NULL`).
- **Data Isolation**: Customers can only read menu data for that restaurant and orders/status/waiter-calls belonging to their authorized `table_session_id`. They cannot access `payments`, `employees`, `audit_logs`, `notifications`, `feedback` of other sessions, or any administrative/cashier data.
- **Recovery After Refresh or Accidental Closure**: Because `customer_session_token` is persisted in an `HttpOnly` cookie with `Max-Age` (rather than a volatile tab-only session), refreshing the page or reopening `/menu/[qr_token]` after closing the browser automatically sends the cookie, re-hydrating the exact `table_session_id` and all submitted orders. *(See Remaining Architectural Decisions for multi-device joining at the same table.)*

---

## 3. QR Token Security

- **Generation**: `crypto.randomBytes(32).toString('base64url')` (256-bit unguessable entropy). Sequential table IDs or table numbers are never used as tokens.
- **Revocation & Rotation**: Admins can regenerate a table's `qr_token` at any time (incrementing `qr_token_version`), immediately invalidating printed/old QR codes and existing `customer_sessions` on that table without losing historical session or order data.

---

## 4. Multi-Role & Action-Level RBAC

Employees can hold **multiple roles** within the same restaurant via `employee_roles`. Permissions are enforced at the **action level** (not merely by route) in both TypeScript service guards (`requirePermission(ctx, permission)`) and PostgreSQL RLS/RPCs (`auth_has_permission(restaurant_id, permission)`).

| Action Permission | `KITCHEN` | `WAITER` | `CASHIER` | `ADMIN` |
| :--- | :---: | :---: | :---: | :---: |
| `orders:view_kitchen` | Yes | - | - | Yes |
| `orders:accept` / `prepare` / `ready` | Yes | - | - | Yes |
| `orders:deliver` | - | Yes | - | Yes |
| `orders:cancel` | Yes | - | Yes | Yes |
| `waiter_calls:view` / `acknowledge` / `resolve` | - | Yes | - | Yes |
| `tables:view_active` | - | Yes | Yes | Yes |
| `payments:view_bill` | - | - | Yes | Yes |
| `payments:record` | - | - | Yes | Yes |
| `payments:void` | - | - | Yes | Yes |
| `payments:refund` | - | - | Yes | Yes |
| `sessions:close` | - | - | Yes | Yes |
| `menu:manage` | - | - | - | Yes |
| `tables:manage` (incl. QR rotation) | - | - | - | Yes |
| `employees:manage` (incl. roles) | - | - | - | Yes |
| `settings:manage` | - | - | - | Yes |
| `loyalty:manage` / `loyalty:adjust` | - | - | - | Yes |
| `feedback:view` / `analytics:view` / `audit:view` | - | - | - | Yes |

*Interface Preservation*:
- `/kitchen`: Accessible to employees with `orders:view_kitchen`.
- `/staff`: Accessible to employees with any Waiter or Cashier permission; UI panels and Server Actions render and enforce only the actions permitted to that employee (a dual `WAITER` + `CASHIER` employee sees both panels).
- `/admin`: Accessible to employees with `ADMIN` management permissions.

---

## 5. Complete RLS Policy Matrix

All 27 tables have `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;`. The `anon` role has **no direct table policies**; public QR access is mediated strictly by server-side routes.

| Table | `SELECT` (Authenticated) | `INSERT` | `UPDATE` | `DELETE` |
| :--- | :--- | :--- | :--- | :--- |
| `restaurants` | Active employees of `id` | Service role only | `settings:manage` | Denied |
| `restaurant_settings` | Active employees of `restaurant_id` | Service role only | `settings:manage` | Denied |
| `profiles` | Self (`id = auth.uid()`) or `employees:manage` in same restaurant | Self (`id = auth.uid()`) / Service role | Self (`id = auth.uid()`) | Denied |
| `employees` | Self or `employees:manage` in `restaurant_id` | `employees:manage` / Service role | `employees:manage` | Denied (deactivate via `is_active`) |
| `employee_roles` | Self or `employees:manage` in `restaurant_id` | `employees:manage` | Denied | `employees:manage` |
| `role_permissions` | Any authenticated user (reference) | Denied (migration-seeded) | Denied | Denied |
| `restaurant_tables` | Active employees of `restaurant_id` | `tables:manage` | `tables:manage` | `tables:manage` (if no sessions) |
| `table_sessions` | `tables:view_active` or `payments:view_bill` or `orders:view_kitchen` in `restaurant_id` | Service role / RPC (`create_table_order`) | RPC (`close_table_session` / `record_table_payment`) | Denied |
| `customer_sessions` | `employees:manage` in `restaurant_id` (audit/support) | Service role only | Service role / RPC (`close_table_session`) | Denied |
| `restaurant_order_counters` | `orders:view_kitchen` in `restaurant_id` | RPC (`create_table_order`) | RPC (`create_table_order`) | Denied |
| `categories` | Active employees of `restaurant_id` | `menu:manage` | `menu:manage` | `menu:manage` |
| `products` | Active employees of `restaurant_id` | `menu:manage` | `menu:manage` | `menu:manage` |
| `product_options` | Active employees of `restaurant_id` | `menu:manage` | `menu:manage` | `menu:manage` |
| `product_option_values` | Active employees of `restaurant_id` | `menu:manage` | `menu:manage` | `menu:manage` |
| `orders` | `orders:view_kitchen`, `tables:view_active`, or `payments:view_bill` in `restaurant_id` | Service role / RPC (`create_table_order`) | RPC (`transition_order_status`) | Denied |
| `order_items` | Same as `orders` in `restaurant_id` | Service role / RPC (`create_table_order`) | Denied | Denied |
| `order_item_options` | Same as `orders` in `restaurant_id` | Service role / RPC (`create_table_order`) | Denied | Denied |
| `payments` | `payments:view_bill` or `analytics:view` in `restaurant_id` | RPC (`record_table_payment`, `record_table_refund`) | RPC (`void_table_payment` sets `VOIDED`) | **Denied (immutable)** |
| `waiter_calls` | `waiter_calls:view` in `restaurant_id` | Service role / RPC | `waiter_calls:acknowledge` / `resolve` | Denied |
| `loyalty_accounts` | `loyalty:manage` in `restaurant_id` or `auth_user_id = auth.uid()` | Service role | Service role / RPC | Denied |
| `rewards` | Active employees of `restaurant_id` | `loyalty:manage` | `loyalty:manage` | `loyalty:manage` |
| `loyalty_transactions` | `loyalty:manage` in `restaurant_id` or owning `auth_user_id = auth.uid()` | Service role / RPC | Denied | **Denied (immutable)** |
| `feedback` | `feedback:view` in `restaurant_id` | Service role | `ai_category`/`ai_summary` (Service role) | Denied |
| `review_requests` | `analytics:view` in `restaurant_id` | Service role | Service role | Denied |
| `notifications` | `recipient_employee_id` = current employee | Service role / RPC | `recipient_employee_id` = current employee (`is_read`) | Denied |
| `notification_subscriptions` | `employee_id` = current employee | `employee_id` = current employee | `employee_id` = current employee | `employee_id` = current employee |
| `audit_logs` | `audit:view` in `restaurant_id` | Service role / RPC only | **Denied (immutable)** | **Denied (immutable)** |

---

## 6. Service-Role Operations & Server-Side Authorization

### 6.1 Explicit Inventory of Service-Role Operations
The server-only Supabase admin client (`src/lib/supabase/admin.ts`) bypasses RLS and is strictly restricted to:
1. **Public QR Menu & Session Bootstrap** (`GET /api/public/menu/[qr_token]`, `POST /api/public/sessions`): Validates `qr_token`, reads active menu/settings, creates or validates `customer_sessions`.
2. **Public Order Submission & Tracking** (`POST /api/public/orders`, `GET /api/public/orders`, `GET /api/public/orders/stream`): Validates `qr_token` + `customer_session_token`, invokes `create_table_order` RPC, streams/fetches orders for that `table_session_id` only.
3. **Public Waiter Calls & Bill Requests** (`POST /api/public/waiter-calls`): Validates `qr_token` + `customer_session_token`, inserts `waiter_calls`, updates `table_sessions.status` to `BILL_REQUESTED` when `call_type = 'BILL'`.
4. **Public Feedback & Review Tracking** (`POST /api/public/feedback`, `POST /api/public/review-requests`): Validates `qr_token` + `customer_session_token`.
5. **Public Loyalty OTP & Status** (`POST /api/public/loyalty/otp`, `GET /api/public/loyalty/status`): Verifies OTP and reads/creates `loyalty_accounts`.
6. **Immutable Audit Logging**: Appends `audit_logs` entries from server-side services.
7. **Employee Provisioning**: Uses Supabase Auth Admin API when an `ADMIN` invites or creates a staff account.

### 6.2 Enforcing Authorization When RLS Is Bypassed
- `src/lib/supabase/admin.ts` is marked `import 'server-only'` and is never imported in Client Components.
- Every public handler must pass a `resolveCustomerContext(request, qrToken)` guard (validating table + `customer_session_token` hash + active `table_session_id`) and Zod payload validation before touching the service-role client.
- Every staff/admin Server Action or API route resolves the caller via the **user-scoped** Supabase server client (`auth.uid()`), loads their active `employees` + `employee_roles`, and calls `requirePermission(ctx, actionPermission)` before performing any privileged or service-role operation (such as audit logging or employee auth provisioning).

---

## 7. Realtime Authorization

- **Kitchen & Staff (`/kitchen`, `/staff`)**: Subscribe via authenticated Supabase Realtime (`Postgres Changes`) on `orders`, `waiter_calls`, and `table_sessions` filtered by `restaurant_id`. Supabase Realtime evaluates PostgreSQL RLS policies for the authenticated staff JWT, ensuring Kitchen sees orders, Waiters see calls/deliverables, and Cashiers see bills—strictly within their own `restaurant_id`.
- **Customer (`/menu/[qr_token]`)**: Customers do **not** subscribe to `Postgres Changes` on `orders` (which would require opening `orders` RLS to `anon`). Instead, customers receive live order updates via a **server-authenticated SSE stream (`GET /api/public/orders/stream`) with polling fallback (`GET /api/public/orders`)**, both gated by `qr_token` + `HttpOnly` `customer_session_token` and scoped strictly to `table_session_id`.

---

## 8. Rate Limiting & Audit Logging

- **Production Rate Limiting**: Serverless deployments (Vercel) do not share in-memory state across instances. Public endpoints (`/api/public/orders`, `/api/public/waiter-calls`, `/api/public/feedback`, `/api/public/loyalty/otp`, `/api/public/sessions`) use **Upstash Redis (`@upstash/ratelimit` sliding window)** keyed by `client_ip + qr_token` (and `phone_e164` for OTP). Local development may use an in-memory adapter behind the same `RateLimiter` interface when Redis env vars are absent.
- **Audit Logs**: Sensitive actions (employee role changes, QR regeneration/revocation, menu price changes, order cancellations, payment recordings/voids/refunds, session closures, reward redemptions) write immutable entries to `audit_logs`.
