# Bounded Contexts

To maintain a clean Modular Monolith architecture, MerchantHub is divided into distinct Bounded Contexts. Each context encapsulates a specific area of business responsibility and operates with its own domain models.

## 1. Identity & Tenancy Context

- **Responsibility:** Manages user authentication, workspace (tenant) provisioning, and role-based access control.
- **Key Entities:** `User`, `Workspace`, `WorkspaceMember`.
- **Dependencies:** None. This is the foundational context. All other contexts rely on the `workspace_id` provided by this module.

## 2. Catalog & Inventory Context

- **Responsibility:** Manages the product offering and tracks physical stock levels. Separates the concept of "what a product is" from "how many we have".
- **Key Entities:** `Product`, `ProductVariant`, `InventoryStock`.
- **Dependencies:** Depends on Identity for `workspace_id`.

## 3. Order & Transaction Context

- **Responsibility:** Handles the lifecycle of customer purchases, from capturing the checkout details to fulfillment tracking.
- **Key Entities:** `Order`, `OrderItem`.
- **Dependencies:** Depends on Catalog to validate SKU existence during checkout, but stores _snapshots_ of the data to maintain historical accuracy even if the original product is deleted.

## 4. Marketing Context

- **Responsibility:** Drives customer acquisition through trackable short URLs.
- **Key Entities:** `ShortLink`, `LinkAnalytics`.
- **Dependencies:** Standalone execution, heavily optimized for read-throughput and asynchronous write logging.

## 5. Billing & AI Services Context

- **Responsibility:** Monetizes the SaaS platform through subscriptions and tracks the consumption of AI features via a credit system.
- **Key Entities:** `Subscription`, `SubscriptionPlan`, `CreditWallet`, `CreditTransaction`.
- **Dependencies:** Monitors events across the system to deduct credits (e.g., when the AI Chatbot responds or a marketing script is generated).

## 6. Real-time Chat Context

- **Responsibility:** Facilitates live communication between the storefront and the merchant's staff.
- **Key Entities:** `Conversation`, `Message`.
- **Dependencies:** Interacts with Identity for staff routing.
