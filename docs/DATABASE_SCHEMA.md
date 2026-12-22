# Database Schema & Entity Relationships

## 1. Design Principles

- **Primary Keys**: UUID (`gen_random_uuid()`) on all tables.
- **Multi-Tenant Isolation**: Every restaurant-owned table includes `restaurant_id UUID NOT NULL REFERENCES restaurants(id)`.
- **Cross-Tenant & Cross-Table Relational Integrity**: Every parent table exposes `UNIQUE (restaurant_id, id)` (and `table_sessions` additionally exposes `UNIQUE (restaurant_id, table_id, id)`). All child tables enforce **composite foreign keys** `(restaurant_id, parent_id) REFERENCES parent(restaurant_id, id)` so records can never reference another restaurant's categories, tables, sessions, orders, or employees. For nullable optional references (`order_items.product_id`, `order_item_options.product_option_id`, `order_item_options.product_option_value_id`), PostgreSQL 15+ column-targeted `ON DELETE SET NULL (<fk_col>)` is used so `restaurant_id` remains `NOT NULL`.
- **Monetary Precision**: All prices, deltas, taxes, service charges, totals, and payments use `NUMERIC(12, 2)`. Floating-point types (`FLOAT`, `REAL`, `DOUBLE PRECISION`) are forbidden.
- **Historical Immutability**: `order_items` and `order_item_options` store `product_name_snapshot`, `unit_price_snapshot`, `option_name_snapshot`, `value_name_snapshot`, and `price_delta_snapshot`. `orders` snapshots `tax_rate_snapshot`, `tax_mode_snapshot`, `service_charge_rate_snapshot`, `subtotal`, `tax_amount`, `service_charge_amount`, and `total_amount`. Financial and historical tables (`orders`, `order_items`, `payments`, `loyalty_transactions`, `audit_logs`) use `ON DELETE RESTRICT` (never `CASCADE`).
- **Timestamps**: `TIMESTAMPTZ NOT NULL DEFAULT now()` for `created_at` and `updated_at`.

---

## 2. Entity Relationship Diagram

```mermaid
erDiagram
    restaurants ||--o| restaurant_settings : has
    restaurants ||--o{ employees : employs
    profiles ||--o{ employees : maps_to
    employees ||--o{ employee_roles : holds
    role_permissions }o--|| employee_roles : grants
    restaurants ||--o{ restaurant_tables : owns
    restaurant_tables ||--o{ table_sessions : hosts
    table_sessions ||--o{ customer_sessions : authorizes
    restaurants ||--o{ restaurant_order_counters : sequences
    table_sessions ||--o{ orders : contains
    table_sessions ||--o{ payments : settles
    payments ||--o{ payments : refunds
    table_sessions ||--o{ waiter_calls : triggers
    table_sessions ||--o{ feedback : receives
    table_sessions ||--o{ review_requests : tracks
    restaurants ||--o{ categories : defines
    categories ||--o{ products : groups
    products ||--o{ product_options : configures
    product_options ||--o{ product_option_values : offers
    orders ||--o{ order_items : includes
    order_items ||--o{ order_item_options : customizes
    restaurants ||--o{ loyalty_accounts : manages
    loyalty_accounts ||--o{ loyalty_transactions : records
    rewards ||--o{ loyalty_transactions : redeemed_in
    orders ||--o{ loyalty_transactions : earns_for
    restaurants ||--o{ notifications : sends
    employees ||--o{ notification_subscriptions : subscribes
    restaurants ||--o{ audit_logs : audits
```

---

## 3. Core Entities & Constraints

### 3.1 Tenancy, Identity, Localization & Staff
- **`restaurants`**: `id`, `name`, `slug` (`UNIQUE`), `phone`, `email`, `address`, `timezone` (`TEXT NOT NULL DEFAULT 'Africa/Casablanca'`), `is_active` (`BOOLEAN NOT NULL DEFAULT true`), `created_at`, `updated_at`.
- **`restaurant_settings`**: `restaurant_id` (PK, FK → `restaurants(id)`), `currency_code` (`TEXT NOT NULL DEFAULT 'MAD'`), `default_language` (`TEXT NOT NULL DEFAULT 'fr'`), `default_locale` (`TEXT NOT NULL DEFAULT 'fr-MA'`), `tax_rate` (`NUMERIC(5,4) NOT NULL DEFAULT 0.0000 CHECK (tax_rate >= 0 AND tax_rate <= 1)`), `tax_mode` (`TEXT NOT NULL DEFAULT 'INCLUSIVE' CHECK (tax_mode IN ('INCLUSIVE', 'EXCLUSIVE'))`), `service_charge_rate` (`NUMERIC(5,4) NOT NULL DEFAULT 0.0000 CHECK (service_charge_rate >= 0 AND service_charge_rate <= 1)`), `loyalty_enabled` (`BOOLEAN NOT NULL DEFAULT false`), `stamps_per_order` (`INT NOT NULL DEFAULT 1`), `min_order_amount_for_stamp` (`NUMERIC(12,2) NOT NULL DEFAULT 0.00`), `google_review_url` (`TEXT`), `ai_features_enabled` (`BOOLEAN NOT NULL DEFAULT false`), `updated_at`.
- **`profiles`**: `id` (PK, FK → `auth.users(id)`), `full_name`, `phone`, `avatar_url`, `created_at`, `updated_at`.
- **`employees`**: `id`, `restaurant_id` (FK → `restaurants(id)`), `profile_id` (FK → `profiles(id)`), `is_active` (`BOOLEAN NOT NULL DEFAULT true`), `created_at`, `updated_at`.
  - Unique constraints: `UNIQUE (restaurant_id, profile_id)`, `UNIQUE (restaurant_id, id)`.
- **`employee_roles`**: `id`, `restaurant_id`, `employee_id`, `role` (`TEXT NOT NULL CHECK (role IN ('ADMIN', 'KITCHEN', 'WAITER', 'CASHIER'))`), `assigned_by_employee_id`, `created_at`.
  - Unique constraint: `UNIQUE (employee_id, role)`.
  - Composite FKs:
    - `(restaurant_id, employee_id) REFERENCES employees(restaurant_id, id) ON DELETE CASCADE`
    - `(restaurant_id, assigned_by_employee_id) REFERENCES employees(restaurant_id, id)`
- **`role_permissions`**: Global reference mapping table `role` (`'ADMIN' | 'KITCHEN' | 'WAITER' | 'CASHIER'`) + `permission` (`TEXT NOT NULL`), `PRIMARY KEY (role, permission)`. Seeded by migrations with canonical action-level permissions (e.g., `orders:view_kitchen`, `orders:accept`, `orders:deliver`, `payments:record`, `payments:void`, `payments:refund`, `sessions:close`, `menu:manage`, etc.).

### 3.2 Tables, QR Tokens, Table Sessions & Customer Sessions
- **`restaurant_tables`**: `id`, `restaurant_id`, `table_number` (`TEXT NOT NULL`), `label`, `capacity` (`INT`), `qr_token` (`TEXT NOT NULL`), `qr_token_version` (`INT NOT NULL DEFAULT 1`), `qr_revoked_at` (`TIMESTAMPTZ`), `is_active` (`BOOLEAN NOT NULL DEFAULT true`), `created_at`, `updated_at`.
  - Unique constraints: `UNIQUE (restaurant_id, id)`, `UNIQUE (restaurant_id, table_number)`, `UNIQUE (qr_token)`.
- **`table_sessions`**: `id`, `restaurant_id`, `table_id`, `status` (`TEXT NOT NULL CHECK (status IN ('OPEN', 'BILL_REQUESTED', 'CLOSED'))`), `payment_status` (`TEXT NOT NULL CHECK (payment_status IN ('UNPAID', 'PARTIALLY_PAID', 'PAID', 'OVERPAID'))`), `opened_at` (`TIMESTAMPTZ NOT NULL DEFAULT now()`), `closed_at`, `closed_by_employee_id`, `created_at`, `updated_at`.
  - Unique constraints: `UNIQUE (restaurant_id, id)`, `UNIQUE (restaurant_id, table_id, id)`.
  - Composite FKs:
    - `(restaurant_id, table_id) REFERENCES restaurant_tables(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, closed_by_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`
  - **Critical invariant**: Only one active session per table at a time:
    `CREATE UNIQUE INDEX uq_active_session_per_table ON table_sessions (table_id) WHERE status <> 'CLOSED';`
- **`customer_sessions`**: `id`, `restaurant_id`, `table_id`, `table_session_id`, `token_hash` (`TEXT NOT NULL UNIQUE`), `qr_token_version` (`INT NOT NULL`), `expires_at` (`TIMESTAMPTZ NOT NULL`), `revoked_at` (`TIMESTAMPTZ`), `last_seen_at` (`TIMESTAMPTZ NOT NULL DEFAULT now()`), `created_at`.
  - Composite FK: `(restaurant_id, table_id, table_session_id) REFERENCES table_sessions(restaurant_id, table_id, id) ON DELETE CASCADE`.
  - Holds SHA-256 hashes of `HttpOnly` customer session cookies, separate from the public `qr_token`. Automatically revoked when the parent `table_session` closes or the table's `qr_token` is rotated/revoked.

### 3.3 Menu Catalog
- **`categories`**: `id`, `restaurant_id`, `name`, `description`, `sort_order`, `is_active`, `created_at`, `updated_at`.
  - Unique constraint: `UNIQUE (restaurant_id, id)`.
- **`products`**: `id`, `restaurant_id`, `category_id`, `name`, `description`, `price` (`NUMERIC(12,2) NOT NULL CHECK (price >= 0)`), `image_url`, `is_available`, `is_active`, `sort_order`, `created_at`, `updated_at`.
  - Unique constraint: `UNIQUE (restaurant_id, id)`.
  - Composite FK: `(restaurant_id, category_id) REFERENCES categories(restaurant_id, id) ON DELETE RESTRICT`.
- **`product_options`**: `id`, `restaurant_id`, `product_id`, `name`, `selection_type` (`'SINGLE' | 'MULTIPLE'`), `is_required`, `min_select`, `max_select`, `sort_order`.
  - Unique constraint: `UNIQUE (restaurant_id, id)`.
  - Composite FK: `(restaurant_id, product_id) REFERENCES products(restaurant_id, id) ON DELETE CASCADE`.
- **`product_option_values`**: `id`, `restaurant_id`, `option_id`, `name`, `price_delta` (`NUMERIC(12,2) NOT NULL DEFAULT 0.00`), `is_available`, `sort_order`.
  - Unique constraint: `UNIQUE (restaurant_id, id)`.
  - Composite FK: `(restaurant_id, option_id) REFERENCES product_options(restaurant_id, id) ON DELETE CASCADE`.

### 3.4 Orders & Lifecycle
- **`restaurant_order_counters`**: `restaurant_id` (FK → `restaurants(id)`), `order_date` (`DATE NOT NULL`), `last_number` (`INT NOT NULL DEFAULT 0`), `PRIMARY KEY (restaurant_id, order_date)`.
  - Atomically incremented inside `create_table_order` using `order_date` computed in `restaurants.timezone` to guarantee sequential, collision-free daily order numbers per restaurant.
- **`orders`**: `id`, `restaurant_id`, `table_session_id`, `table_id`, `order_date` (`DATE NOT NULL`), `order_number` (`INT NOT NULL`), `status` (`'NEW' | 'ACCEPTED' | 'PREPARING' | 'READY' | 'DELIVERED' | 'CANCELLED'`), `subtotal` (`NUMERIC(12,2) NOT NULL`), `tax_amount` (`NUMERIC(12,2) NOT NULL DEFAULT 0.00`), `service_charge_amount` (`NUMERIC(12,2) NOT NULL DEFAULT 0.00`), `total_amount` (`NUMERIC(12,2) NOT NULL`), `tax_rate_snapshot` (`NUMERIC(5,4) NOT NULL`), `tax_mode_snapshot` (`TEXT NOT NULL CHECK (tax_mode_snapshot IN ('INCLUSIVE', 'EXCLUSIVE'))`), `service_charge_rate_snapshot` (`NUMERIC(5,4) NOT NULL`), `special_instructions`, `idempotency_key` (`TEXT NOT NULL`), `accepted_at`, `preparing_at`, `ready_at`, `delivered_at`, `cancelled_at`, `cancellation_reason`, `handled_by_employee_id`, `created_at`, `updated_at`.
  - Unique constraints: `UNIQUE (restaurant_id, id)`, `UNIQUE (table_session_id, idempotency_key)`, `UNIQUE (restaurant_id, order_date, order_number)`.
  - Composite FKs:
    - `(restaurant_id, table_id, table_session_id) REFERENCES table_sessions(restaurant_id, table_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, handled_by_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`
- **`order_items`**: `id`, `restaurant_id`, `order_id`, `product_id`, `product_name_snapshot` (`TEXT NOT NULL`), `unit_price_snapshot` (`NUMERIC(12,2) NOT NULL`), `quantity` (`INT NOT NULL CHECK (quantity > 0)`), `line_total` (`NUMERIC(12,2) NOT NULL`), `notes`.
  - Unique constraint: `UNIQUE (restaurant_id, id)`.
  - Composite FKs:
    - `(restaurant_id, order_id) REFERENCES orders(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, product_id) REFERENCES products(restaurant_id, id) ON DELETE SET NULL (product_id)`
- **`order_item_options`**: `id`, `restaurant_id`, `order_item_id`, `product_option_id`, `product_option_value_id`, `option_name_snapshot` (`TEXT NOT NULL`), `value_name_snapshot` (`TEXT NOT NULL`), `price_delta_snapshot` (`NUMERIC(12,2) NOT NULL`).
  - Composite FKs:
    - `(restaurant_id, order_item_id) REFERENCES order_items(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, product_option_id) REFERENCES product_options(restaurant_id, id) ON DELETE SET NULL (product_option_id)`
    - `(restaurant_id, product_option_value_id) REFERENCES product_option_values(restaurant_id, id) ON DELETE SET NULL (product_option_value_id)`

### 3.5 Payments & Waiter Calls
- **`payments`**: `id`, `restaurant_id`, `table_session_id`, `transaction_type` (`TEXT NOT NULL DEFAULT 'PAYMENT' CHECK (transaction_type IN ('PAYMENT', 'REFUND'))`), `amount` (`NUMERIC(12,2) NOT NULL CHECK (amount > 0)`), `payment_method` (`'CASH' | 'CARD' | 'OTHER'`), `status` (`'COMPLETED' | 'VOIDED'`), `parent_payment_id`, `idempotency_key` (`TEXT NOT NULL`), `recorded_by_employee_id` (`NOT NULL`), `voided_by_employee_id`, `voided_at`, `void_reason`, `reference`, `notes`, `paid_at` (`TIMESTAMPTZ NOT NULL DEFAULT now()`), `created_at`.
  - Unique constraints: `UNIQUE (restaurant_id, id)`, `UNIQUE (table_session_id, idempotency_key)`.
  - Composite FKs:
    - `(restaurant_id, table_session_id) REFERENCES table_sessions(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, recorded_by_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, voided_by_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, parent_payment_id) REFERENCES payments(restaurant_id, id) ON DELETE RESTRICT`
- **`waiter_calls`**: `id`, `restaurant_id`, `table_session_id`, `table_id`, `call_type` (`'WAITER' | 'BILL' | 'OTHER'`), `status` (`'PENDING' | 'ACKNOWLEDGED' | 'RESOLVED'`), `notes`, `acknowledged_by_employee_id`, `resolved_by_employee_id`, `created_at`, `acknowledged_at`, `resolved_at`.
  - Composite FKs:
    - `(restaurant_id, table_id, table_session_id) REFERENCES table_sessions(restaurant_id, table_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, acknowledged_by_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, resolved_by_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`

### 3.6 Loyalty, Feedback & Reviews (Phase 7)
- **`loyalty_accounts`**: `id`, `restaurant_id`, `phone_e164` (`TEXT NOT NULL`), `auth_user_id` (FK → `auth.users(id)`), `stamps_balance` (`INT NOT NULL DEFAULT 0 CHECK (stamps_balance >= 0)`), `lifetime_stamps` (`INT NOT NULL DEFAULT 0`), `is_verified` (`BOOLEAN NOT NULL DEFAULT false`), `verified_at`, `created_at`, `updated_at`.
  - Unique constraints: `UNIQUE (restaurant_id, id)`, `UNIQUE (restaurant_id, phone_e164)`.
- **`rewards`**: `id`, `restaurant_id`, `name`, `description`, `stamps_required` (`INT NOT NULL CHECK (stamps_required > 0)`), `is_active`, `created_at`, `updated_at`.
  - Unique constraint: `UNIQUE (restaurant_id, id)`.
- **`loyalty_transactions`**: `id`, `restaurant_id`, `loyalty_account_id`, `order_id`, `reward_id`, `transaction_type` (`'EARN' | 'REDEEM' | 'ADJUSTMENT'`), `stamps_delta` (`INT NOT NULL`), `created_by_employee_id`, `notes`, `created_at`.
  - Composite FKs:
    - `(restaurant_id, loyalty_account_id) REFERENCES loyalty_accounts(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, order_id) REFERENCES orders(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, reward_id) REFERENCES rewards(restaurant_id, id) ON DELETE RESTRICT`
    - `(restaurant_id, created_by_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`
  - **Critical invariant**: Each eligible order earns stamps at most once:
    `CREATE UNIQUE INDEX uq_loyalty_earn_per_order ON loyalty_transactions (order_id) WHERE transaction_type = 'EARN' AND order_id IS NOT NULL;`
- **`feedback`**: `id`, `restaurant_id`, `table_session_id`, `rating` (`INT CHECK (rating BETWEEN 1 AND 5)`), `comment`, `ai_category`, `ai_summary`, `created_at`.
  - Composite FK: `(restaurant_id, table_session_id) REFERENCES table_sessions(restaurant_id, id) ON DELETE RESTRICT`.
- **`review_requests`**: `id`, `restaurant_id`, `table_session_id`, `channel` (`'GOOGLE'`), `presented_at`, `clicked_at`.
  - Composite FK: `(restaurant_id, table_session_id) REFERENCES table_sessions(restaurant_id, id) ON DELETE RESTRICT`.

### 3.7 Notifications & Audit Trail
- **`notifications`**: `id`, `restaurant_id`, `recipient_employee_id`, `target_role`, `type`, `title`, `body`, `payload` (`JSONB`), `is_read`, `read_at`, `created_at`.
  - Composite FK: `(restaurant_id, recipient_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE CASCADE`.
- **`notification_subscriptions`**: `id`, `restaurant_id`, `employee_id`, `endpoint`, `p256dh`, `auth`, `is_active`, `created_at`.
  - Composite FK: `(restaurant_id, employee_id) REFERENCES employees(restaurant_id, id) ON DELETE CASCADE`.
- **`audit_logs`**: `id`, `restaurant_id`, `actor_profile_id`, `actor_employee_id`, `action`, `entity_type`, `entity_id`, `old_data` (`JSONB`), `new_data` (`JSONB`), `ip_address`, `created_at`.
  - Composite FK: `(restaurant_id, actor_employee_id) REFERENCES employees(restaurant_id, id) ON DELETE RESTRICT`.

---

## 4. Key Indexes

- `idx_employee_roles_employee ON employee_roles (employee_id)` — Fast permission resolution on auth.
- `idx_customer_sessions_session_active ON customer_sessions (table_session_id) WHERE revoked_at IS NULL` — Fast revocation on session close.
- `idx_orders_restaurant_status_created ON orders (restaurant_id, status, created_at)` — Kitchen queue & active orders.
- `idx_orders_session ON orders (table_session_id)` — Bill calculation & customer order tracking.
- `idx_payments_session ON payments (table_session_id)` — Balance & settlement checks.
- `idx_waiter_calls_restaurant_status ON waiter_calls (restaurant_id, status, created_at)` — Waiter alert queue.
- `idx_products_restaurant_category_active ON products (restaurant_id, category_id, is_active, sort_order)` — Menu rendering.
- `idx_audit_logs_restaurant_created ON audit_logs (restaurant_id, created_at DESC)` — Admin audit inspection.
