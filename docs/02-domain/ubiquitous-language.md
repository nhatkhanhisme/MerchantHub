# Ubiquitous Language

This glossary ensures that developers, product managers, and business stakeholders use the exact same terminology to describe MerchantHub's features.

- **Tenant / Workspace:** The isolated environment assigned to a single merchant business. All business data (products, orders, chats) belongs to exactly one Workspace.
- **Owner / Admin / Staff:** The three hierarchical roles within a Workspace.
- **Product Variant (SKU):** A specific version of a product (e.g., "T-Shirt - Red - Size M"). Inventory is tracked at the Variant level, not the Product level.
- **Snapshot:** A static copy of product data (name, price) saved into an `OrderItem` at the exact moment of purchase.
- **Optimistic Locking:** A concurrency control strategy using a `version` number. It ensures that if two customers try to buy the last item at the exact same millisecond, only the first transaction succeeds.
- **Short Code:** The unique alphanumeric string (e.g., `xyz123`) generated for a URL redirection campaign.
- **AI Credit:** A virtual currency consumed by Workspaces when utilizing LLM-powered features.
- **Session ID:** An anonymous identifier used to track storefront visitors in the Real-time Chat Context before they provide an email or make a purchase.
