Entity-Relationship Diagram Description
Entities and Relationships
USERS

Attributes: user_id (PK), username, password, email, phone, created_at, updated_at
Relationships:
One-to-Many with USER_ADDRESS
One-to-Many with ORDERS
One-to-Many with REVIEWS
One-to-Many with WISHLISTS
One-to-Many with CARTS
One-to-Many with NOTIFICATIONS
USER_ADDRESS

Attributes: address_id (PK), user_id (FK), address_line1, address_line2, city, state, zipcode, country, created_at, updated_at
Relationships:
Many-to-One with USERS
One-to-Many with ORDERS (as shipping_address and billing_address)
CATEGORIES

Attributes: category_id (PK), category_name, parent_category_id (FK), created_at, updated_at
Relationships:
One-to-Many with PRODUCTS
PRODUCTS

Attributes: product_id (PK), category_id (FK), name, description, price, stock_quantity, created_at, updated_at
Relationships:
Many-to-One with CATEGORIES
One-to-Many with PRODUCT_IMAGES
One-to-Many with ORDER_ITEMS
One-to-Many with REVIEWS
One-to-Many with WISHLIST_ITEMS
One-to-Many with CART_ITEMS
One-to-One with INVENTORY
PRODUCT_IMAGES

Attributes: image_id (PK), product_id (FK), image_url, created_at, updated_at
Relationships:
Many-to-One with PRODUCTS
ORDERS

Attributes: order_id (PK), user_id (FK), order_date, shipping_address_id (FK), billing_address_id (FK), status, total_amount, created_at, updated_at
Relationships:
Many-to-One with USERS
Many-to-One with USER_ADDRESS (as shipping_address and billing_address)
One-to-Many with ORDER_ITEMS
One-to-Many with PAYMENTS
One-to-One with SHIPMENTS
ORDER_ITEMS

Attributes: order_item_id (PK), order_id (FK), product_id (FK), quantity, price, created_at, updated_at
Relationships:
Many-to-One with ORDERS
Many-to-One with PRODUCTS
PAYMENTS

Attributes: payment_id (PK), order_id (FK), payment_method, payment_date, amount, status, created_at, updated_at
Relationships:
Many-to-One with ORDERS
REVIEWS

Attributes: review_id (PK), user_id (FK), product_id (FK), rating, comment, created_at, updated_at
Relationships:
Many-to-One with USERS
Many-to-One with PRODUCTS
INVENTORY

Attributes: inventory_id (PK), product_id (FK), stock_quantity, reorder_level, created_at, updated_at
Relationships:
One-to-One with PRODUCTS
SHIPMENTS

Attributes: shipment_id (PK), order_id (FK), shipment_date, tracking_number, carrier, status, created_at, updated_at
Relationships:
One-to-One with ORDERS
WISHLISTS

Attributes: wishlist_id (PK), user_id (FK), created_at, updated_at
Relationships:
Many-to-One with USERS
One-to-Many with WISHLIST_ITEMS
WISHLIST_ITEMS

Attributes: wishlist_item_id (PK), wishlist_id (FK), product_id (FK), created_at, updated_at
Relationships:
Many-to-One with WISHLISTS
Many-to-One with PRODUCTS
CARTS

Attributes: cart_id (PK), user_id (FK), created_at, updated_at
Relationships:
Many-to-One with USERS
One-to-Many with CART_ITEMS
CART_ITEMS

Attributes: cart_item_id (PK), cart_id (FK), product_id (FK), quantity, created_at, updated_at
Relationships:
Many-to-One with CARTS
Many-to-One with PRODUCTS
NOTIFICATIONS

Attributes: notification_id (PK), user_id (FK), message, status, created_at, updated_at
Relationships:
Many-to-One with USERS
Data Flow in the E-commerce System
User Registration and Authentication:

Users register on the platform providing their details which are stored in the USERS table.
Upon login, user credentials are verified against the stored data.
Profile and Address Management:

Users can update their profile and add multiple addresses, which are stored in the USER_ADDRESS table and linked to the USERS table.
Product Browsing and Categories:

Users browse products which are organized into categories stored in the CATEGORIES table.
Products and their details are stored in the PRODUCTS table, and each product can have multiple images stored in the PRODUCT_IMAGES table.
Adding to Cart and Wishlist:

Users can add products to their cart (CARTS and CART_ITEMS tables) and to their wishlist (WISHLISTS and WISHLIST_ITEMS tables).
Order Placement and Payment:

When a user places an order, an entry is created in the ORDERS table.
The order items are stored in the ORDER_ITEMS table, linked to the specific order and products.
Payment details are recorded in the PAYMENTS table linked to the specific order.
Shipping and Inventory Management:

Shipment details for an order are stored in the SHIPMENTS table.
Inventory levels for products are managed in the INVENTORY table.
Review and Ratings:

Users can leave reviews and ratings for products they have purchased, which are stored in the REVIEWS table.
Notifications:

Users receive notifications related to their activities (orders, shipments, etc.), stored in the NOTIFICATIONS table.
This structure ensures that all aspects of the e-commerce process, from user interaction to order fulfillment, are systematically managed and recorded, providing a comprehensive view of operations. 

[Database Design Mermaid Chart](https://www.imghippo.com/i/mLv5A1718356672.jpg)