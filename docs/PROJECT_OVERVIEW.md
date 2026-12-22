# Project Overview

## 1. Vision & Scope

This project is a production-grade, QR-code-based restaurant management platform built as a **multi-tenant-ready modular monolith**. While the initial deployment serves a **single restaurant** (configured by default for Morocco: `MAD` currency, `Africa/Casablanca` timezone, `fr-MA` locale formatting, and configurable tax-inclusive/exclusive pricing), every table, service layer, foreign key constraint, and authorization policy is scoped by `restaurant_id` so the platform can expand into a multi-restaurant SaaS without re-architecting the core.

Customers scan a QR code at their table to browse the digital menu, customize items, submit multiple orders within one table session, call a waiter, track order progress in real time, request the bill, optionally participate in a phone-verified loyalty program, and leave private feedback alongside a neutral Google Review invitation.

Internal staff (Kitchen, Waiter, Cashier, Admin) can hold **one or multiple roles** within a restaurant and operate through role- and action-restricted dashboards backed by a single shared database and backend.

---

## 2. Core Interfaces

All four interfaces live inside **one Next.js App Router application** sharing one codebase, one PostgreSQL database, and one authentication/authorization layer:

| Interface | Route | Audience | Access Model |
| :--- | :--- | :--- | :--- |
| **Customer** | `/menu/[qr_token]` | Diners at a table | Public menu via unguessable `qr_token`; order/session access gated by a separate `HttpOnly` `customer_session_token` |
| **Kitchen** | `/kitchen` | Kitchen staff | Authenticated (`orders:view_kitchen` — `KITCHEN`, `ADMIN`) |
| **Staff** | `/staff` | Waiters & Cashiers | Authenticated (`WAITER`, `CASHIER`, `ADMIN`) with action-level RBAC (multi-role staff see all permitted panels) |
| **Admin** | `/admin` | Restaurant owner / manager | Authenticated (`ADMIN`) |

---

## 3. Core Business Capabilities

### 3.1 Customer Experience & End-to-End Ordering Workflow
1. **Scan & Browse**: Scan table-specific QR code (`/menu/[qr_token]`) without installing an app or creating an account; browse active categories, products, descriptions, images, prices (formatted in the restaurant's configured currency/locale, defaulting to `MAD`), and configurable product options.
2. **First Order & Session Creation**: Submitting the first order (or waiter call) opens an active `table_session` (`OPEN`) and issues an `HttpOnly` `customer_session_token` cookie bound to that `table_session_id`.
3. **Refresh Recovery & Additional Orders**: Refreshing or reopening the browser sends the `HttpOnly` cookie so the customer retains full access to all submitted orders and can place additional orders into the same active `table_session`.
4. **Live Tracking & Service Calls**: Track submitted orders in real time (`NEW` → `ACCEPTED` → `PREPARING` → `READY` → `DELIVERED`) via an isolated server-authenticated SSE/polling stream, and call a waiter (`WAITER`) or request the bill (`BILL`).
5. **Bill Settlement & Session Closure**: The cashier settles the complete session; upon closing, all `customer_sessions` for that table session are revoked so the next party scanning the QR code starts a clean session.
6. **Loyalty & Feedback (Phase 7)**: Access an optional loyalty program via phone OTP verification, and submit private feedback tied to the table session plus a neutral Google Review link presented equally to all customers.

### 3.2 Kitchen Operations
- Receive new table orders in real time with sound/visual alerts and reconnection fallback.
- View sequential daily order numbers, item quantities, selected options, special instructions, and preparation elapsed time.
- Transition orders through `NEW` → `ACCEPTED` → `PREPARING` → `READY` (or `CANCELLED` with reason).
- Atomic status transitions prevent duplicate processing by multiple kitchen screens.

### 3.3 Waiter Operations
- Receive real-time waiter calls (`WAITER`, `BILL`) and `READY` order alerts.
- View live table statuses, active sessions, and pending requests.
- Mark `READY` orders as `DELIVERED` and acknowledge/resolve waiter calls.

### 3.4 Cashier Operations
- View active table sessions and all associated non-cancelled orders/items.
- View server-calculated bill totals (subtotal, tax breakdown for inclusive/exclusive modes, service charge, and total due).
- Record partial or full payments (`CASH`, `CARD`, `OTHER`) with idempotency protection and overpayment prevention.
- Void erroneous payments or record `REFUND` transactions (e.g., if an order is cancelled after payment) without ever deleting financial history.
- Close a table session only after the outstanding balance is fully settled (`PAID`, or `0.00` balance with no unrefunded overpayment).

### 3.5 Administrator Operations
- Manage restaurant profile and localization/financial settings (currency defaulting to `MAD`, language, locale, timezone defaulting to `Africa/Casablanca`, tax rate & inclusive/exclusive mode, service charge, loyalty rules, Google Review URL).
- Manage categories, products, pricing, availability toggles, and product options/values.
- Manage tables and generate, regenerate, or revoke table QR tokens.
- Manage employees and assign **one or multiple roles** (`ADMIN`, `KITCHEN`, `WAITER`, `CASHIER`).
- Configure loyalty rewards, view private feedback, inspect immutable audit logs, and view sales/operational statistics.

---

## 4. Non-Goals for Initial Foundation

- **AI Features**: Feedback categorization/summarization, menu recommendations, and natural-language analytics are deferred to a future server-side module. Core operations must have zero dependency on AI.
- **Final Visual Design System**: UI primitives will be clean, accessible, and theme-token-driven so visual branding can be applied later without touching business logic or database schemas.
- **Microservices**: Avoided intentionally in favor of a cleanly layered modular monolith.
