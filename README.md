# Project Name
# online-e-commerce-and-order-management-system
## Introduction
The online E-Commerce and order management System is a web base application where customer can search product and item to there shopping cards make payment and track there orders
## Steckholders
1. Customer
2. admin
3. product
4. supplier
5. owner
## User Stories
| ID | User Story |
|--|--|
| US-1 | As a customer, i want to search and filter products. so that I can easily find products I need. |
| US-02 | As a Customer, I want to add remove items from my shopping cart, so that i can manage my order before checkout.|
| US-03 | As a customer, I want to make secure online payments, so that I can complete my purchase safely. |
| US-04 | As a customer, I want to track my orders, so that I can know the current delivery status. |
| US-05 | As a store admin, I want to add, edit, and delete product listings, so that I can manage the product catalog. |
| US-06 | As a store Admin, I want to receive low-stock alerts, so that I can restock products on time. |
| US-07 | As a customer, I want to give product ratings and reviews, so that I can share my shopping experience with others. |
| US-08 | As a customer, I want to request returns and refunds within 7 days of delivery, so that I can get a refund for defective products. |
## Acceptance Criteria(Given-When-Then)

### US-01: Search and Filter Products
**Given:**A customer is on the homepage.
**When:**The Customer enters a product name in the search box.
**Then:**The System displays matching proucts.

### Us-02:Shopping Cart Management
**Given:**A customer is viewing an available product.
**When:**The Customer clicks the add to cart button.
**Then:**The proucts is added to shopping cart and the cart count is updated.

### Us-03:Secure Online Payment
**Given:**A customer has added producty to cart.
**When:**The Customer selects a payment method and completes the payment
**Then:**The system confirms the order and generates an Order ID.

### Us-04:Order Tracking
**Given:**A customer has successfully placed an order.
**When:**The Customer opens the My orders page.
**Then:**The System displays the current order status and expected delivery date.

### Us-05:Manage product listings
**Given:**A Store admin is logged into the admin dashboard
**When:**The admin adds a new product with valid details.
**Then:**The proucts is saved and displayed in product catalog.

### Us-06:Low-Stock Alerts
**Given:**A product A product has a minimum stock limit of 5 units.
**When:**The product stock becomes less than 5 units.
**Then:**The System sends a low-stock notification to store admin.

### Us-07:Product Ratings and Reviews
**Given:**A customer has purchased and received a product.
**When:**The Customer submits a rating and review.
**Then:**The system saves and displays the review.

### Us-08:Return and Refund
**Given:**A customer has received a product within the last 7 days.
**When:**The Customer submits a valid return request.
**Then:**The system registers the return request and displays its status.
|--|--|
## Definition of Ready(DoR)

-Description is clear.
-Acceptance criteria are defined.
-Story is estimated.
-Dependencies are identified.
-Story is prioritized.

## definition of Done(DoD)

-Coding is completed.
-Code is reviewed.
-Unit testing is Completed.
-Quality testing is passed.
