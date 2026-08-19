# Use Cases and Actors

## 1. System Actors

- **Platform Admin:** The superuser who maintains the overall MerchantHub platform.
- **Workspace Owner:** The merchant who registers an account, creates a workspace, and pays for the subscription.
- **Workspace Staff:** Employees of the merchant who handle day-to-day operations (customer support, inventory management).
- **Customer:** The end-user who browses the merchant's storefront, purchases items, and interacts with the chat widget.

## 2. Primary Use Cases

### For the Workspace Owner:

- **UC-O1:** Register a new workspace and select a subscription plan.
- **UC-O2:** Invite Staff members to the workspace and assign specific RBAC permissions.
- **UC-O3:** Generate trackable short links for upcoming marketing campaigns.
- **UC-O4:** Utilize AI credits to generate automated email outreach templates.

### For the Workspace Staff:

- **UC-S1:** Add new products and configure SKUs, prices, and initial stock levels.
- **UC-S2:** View the dashboard of incoming orders and update fulfillment statuses to `SHIPPED`.
- **UC-S3:** Log into the chat dashboard to answer real-time inquiries from storefront visitors.

### For the Customer:

- **UC-C1:** Browse the product catalog with fast load times (served via cache).
- **UC-C2:** Add items to the cart and complete the checkout process successfully (triggering inventory deduction).
- **UC-C3:** Open the live chat widget on the storefront to ask questions about a product in real-time.
- **UC-C4:** Click on a promotional short link on social media and be quickly redirected to the correct product page.
