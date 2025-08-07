## Frontend Routes

### Authentication

| Path     | Component   | Description                              |
|----------|-------------|------------------------------------------|
| /login   | `LoginPage`  | Login form for existing user           |
| /signup  | `SignupPage` | Signup form for new users          |
| /        | `LandingPage` | Marketing/landing page (logged out) |

---

### Dashboard

| Path                       | Component         | Description                           |
|----------------------------|------------------|---------------------------------------|
| /dashboard           | `DashboardHome`        |     Overview, quick stats, and navigation |
| /dashboard/store     | `StoreSettins`         | Store customization form (name, logo, etc.) |
| /dahsboard/products  | `ProductList`          | List of all products for this store        |
| /dahsboard/products/new | `ProductForm`       | Form to create a new product         |
| /dashboard/products/:productId/edit           | `ProductForm`    | Edit existing product     |
| /dashboard/orders    | `OrderList`            | List of all store orders    |
| /dashboard/orders/:orderId | `OrderDetails`   | View order details and status     |
| /dashboard/reviews | ReviewList | List and manage reviews for user’s products

---

### Public Storefront

| Path                                 | Component       | Description                          |
|--------------------------------------|----------------|--------------------------------------|
| /store/:storeName       | `PublicStore`    |Public storefront page with products  |
| /store/:storeName?tag=tshirt| `PublicStore`    |Shows only products tagged “tshirt” |
| /store/:storeName/product/:productId | `PublicProduct`|Public product detail view (optional)             |
| /store/:storeName/order              | `PublicOrderForm` | Public order submission form (optional)                |

---

### Product Reviews

| Path                                 | Component       | Description                          |
|--------------------------------------|----------------|--------------------------------------|
| /dashboard/products/:productId/reviews       | `ReviewList`   | List/manage reviews for user’s products  |
| /dashboard/products/:productId/reviews/new   |`ReviewForm` | Create a review for a product |
| /dashboard/reviews/:reviewId/edit | `ReviewForm`|Edit a review (by author)             |

