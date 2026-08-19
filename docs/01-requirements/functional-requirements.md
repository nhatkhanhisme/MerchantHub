# Functional Requirements

This document outlines the core business capabilities that MerchantHub must deliver, organized by Bounded Contexts.

## 1. Identity & Multi-Tenancy

- **Workspace Isolation:** The system must strictly separate data between different workspaces (tenants). A user in Workspace A cannot access data in Workspace B unless explicitly invited.
- **Authentication:** The system must support JWT-based authentication (with Access and Refresh token rotation) and optional OAuth2 login (e.g., Google).
- **Role-Based Access Control (RBAC):** The system must enforce role permissions (Owner, Admin, Staff). For example, only Owners and Admins can view billing details; Staff can only process orders and answer chats.

## 2. Catalog & Inventory

- **Product Management:** Merchants must be able to create, read, update, and delete (CRUD) products and variants (SKUs).
- **Inventory Control:** The system must track available and reserved stock.
- **Concurrency Handling:** The system must prevent overselling during high-traffic periods (e.g., flash sales) using optimistic or pessimistic locking mechanisms on inventory records.

## 3. Order Processing

- **Checkout Flow:** The system must capture order details, including customer information, shipping addresses, and payment status.
- **Data Snapshots:** When an order is placed, the system must save a historical snapshot of the product name, SKU, and price. Future changes to the catalog must not alter historical order records.
- **Fulfillment:** Merchants must be able to update order statuses (e.g., from `PENDING` to `SHIPPED`).

## 4. Marketing & Analytics

- **URL Shortening:** Merchants must be able to generate short, trackable URLs for marketing campaigns.
- **Click Tracking:** The system must log every click on a short link, capturing the IP address, timestamp, and User-Agent, without blocking the redirect flow.

## 5. Real-Time Chat

- **Live Messaging:** The system must facilitate real-time, two-way text communication between storefront customers and workspace staff.
- **Session Management:** The system must track and display the online/offline status of staff members and active customer sessions.

## 6. Billing & AI Services

- **Subscription Tiers:** The system must enforce feature limits based on the workspace's active subscription plan (e.g., Free, Pro).
- **AI Credit Wallets:** The system must maintain a ledger of AI credits for each workspace. Generating AI outreach scripts must deduct credits transactionally.
