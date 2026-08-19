# Core Business Rules

This document outlines the strict logic that the backend services must enforce to ensure data integrity and correct business operations.

## 1. Inventory & Overselling Prevention

- **Rule 1.1:** Stock levels cannot drop below zero.
- **Rule 1.2:** When a customer begins checkout, the requested quantity is temporarily moved to `quantity_reserved`.
- **Rule 1.3:** Upon successful payment, `quantity_reserved` is permanently deducted. If the payment fails or times out, the `quantity_reserved` is returned to `quantity_available`.
- **Rule 1.4:** Any update to `inventory_stocks` must increment the `version` column. If a transaction detects a version mismatch during an update, it must abort and throw a `ConcurrentModificationException`.

## 2. Order Immutability

- **Rule 2.1:** Once an order is successfully created, the `total_amount` and `unit_price` of its items cannot be changed.
- **Rule 2.2:** If a `Product` or `ProductVariant` is deleted from the catalog by the merchant, the historical `OrderItems` must remain intact for financial auditing (utilizing the Snapshot data).

## 3. Subscription Constraints

- **Rule 3.1:** A Workspace on the `FREE` plan cannot invite more than 2 `Staff` members.
- **Rule 3.2:** Core e-commerce API endpoints must check the `Subscription` status. If a subscription is `CANCELED` or `PAST_DUE`, the workspace enters a "Read-Only" mode where new orders are rejected.

## 4. AI Credit Consumption

- **Rule 4.1:** Credits are deducted strictly _before_ dispatching the request to the external AI provider (e.g., OpenAI).
- **Rule 4.2:** If the external AI provider fails or times out, the deducted credits must be refunded to the `CreditWallet` via a compensating transaction.
