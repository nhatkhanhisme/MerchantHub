### 4. `docs/04-database/migrations.md`

```markdown
# Database Migrations

MerchantHub relies on a strictly versioned database migration tool (e.g., Flyway or Liquibase) to manage schema changes over time.

## Migration Rules

1. **Immutability:** Once a migration script is committed and applied to the database, it **must never be altered**. Any schema modifications (adding columns, fixing types) must be done in a new, sequentially numbered migration file.
2. **Order of Execution:** Migration files are executed in alphabetical/numerical order. They must follow the dependency chain of the Bounded Contexts.
3. **Idempotency:** Whenever possible, write scripts that can be safely re-run without failing (e.g., using `CREATE TABLE IF NOT EXISTS` or `CREATE INDEX IF NOT EXISTS`).

## File Naming Convention

Files must follow the pattern: `V{VersionNumber}__{Description}.sql`

**Example Sequence:**

- `V1__init_identity_and_tenancy.sql`
- `V2__init_catalog_and_inventory.sql`
- `V3__init_orders_and_snapshots.sql`
- `V4__init_marketing_short_links.sql`
- `V5__init_billing_and_ai.sql`
- `V6__init_realtime_chat.sql`
- `V7__add_indexes_for_tenant_performance.sql`
```
