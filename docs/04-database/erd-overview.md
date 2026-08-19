# Entity-Relationship Diagram (ERD) Overview

This diagram provides a high-level view of the database entities and their relationships across all Bounded Contexts.

> **Note:** Every table (except global tables like `users` and `subscription_plans`) includes a `workspace_id` to enforce Multi-Tenancy isolation.

```mermaid
erDiagram
    %% Identity & Tenancy
    USERS ||--o{ WORKSPACE_MEMBERS : "is member of"
    WORKSPACES ||--o{ WORKSPACE_MEMBERS : "contains"
    WORKSPACES ||--|| SUBSCRIPTIONS : "subscribes to"
    SUBSCRIPTION_PLANS ||--o{ SUBSCRIPTIONS : "defines"

    %% Catalog & Inventory
    WORKSPACES ||--o{ PRODUCTS : "owns"
    PRODUCTS ||--o{ PRODUCT_VARIANTS : "has"
    PRODUCT_VARIANTS ||--|| INVENTORY_STOCKS : "tracked by"

    %% Order & Transactions
    WORKSPACES ||--o{ ORDERS : "manages"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    PRODUCT_VARIANTS ||--o{ ORDER_ITEMS : "ordered in"

    %% Marketing
    WORKSPACES ||--o{ SHORT_LINKS : "creates"
    SHORT_LINKS ||--o{ LINK_ANALYTICS : "generates"

    %% AI Credits
    WORKSPACES ||--|| CREDIT_WALLETS : "holds"
    CREDIT_WALLETS ||--o{ CREDIT_TRANSACTIONS : "logs"

    %% Chat
    WORKSPACES ||--o{ CONVERSATIONS : "receives"
    CONVERSATIONS ||--o{ MESSAGES : "contains"
```
