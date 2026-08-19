# Indexing and Optimization Strategy

To ensure high performance in a shared multi-tenant database, specific database optimizations must be applied.

## 1. Multi-Tenant Composite Indexes

Because every query will be filtered by `workspace_id`, standalone indexes on business columns are insufficient. We must create **composite indexes** where `workspace_id` is the leading column.

```sql
-- Catalog optimizations
CREATE INDEX idx_products_workspace ON products(workspace_id, status);
CREATE INDEX idx_variants_workspace ON product_variants(workspace_id, sku);

-- Fast order retrieval and sorting
CREATE INDEX idx_orders_workspace ON orders(workspace_id, created_at DESC);

-- Marketing URL resolution (High Read Throughput)
CREATE INDEX idx_short_links_code ON short_links(short_code);
-- Fast order retrieval and sorting
CREATE INDEX idx_orders_workspace ON orders(workspace_id, created_at DESC);

-- Marketing URL resolution (High Read Throughput)
CREATE INDEX idx_short_links_code ON short_links(short_code); 2. Concurrency Control (Optimistic Locking)

The inventory_stocks and credit_wallets tables experience high concurrent writes. We use Optimistic Locking via a version column rather than table-level locks.

    Mechanism: Every UPDATE query includes WHERE id = ? AND version = ?. If rows affected equals 0, a ConcurrentModificationException is thrown, and the application layer safely retries or aborts the transaction.

3. JSONB for Flexible Schemas

The features column in subscription_plans and the shipping_address in orders utilize PostgreSQL's JSONB data type. This allows for schema flexibility (e.g., adding a new address field) without requiring DDL migrations, while still supporting fast GIN indexing if needed.
```
