
---
## Authentication 
| Method         | Endpoint                 | Description              | Expected Response Example (JSON)
|----------------|--------------------------|--------------------------|----------------------------------------------------|
| POST           | /api/auth/signup         | Register a new user      | { "user": {"id": 1, "email" : "user@email.com", "first-name": "John", "last-name": "Doe"}}
| POST           | /api/auth/login          | Log in a user            | { "user": { "id": 1, "email": "user@email.com", "first_name": "John", "last_name": "Doe" } }
| POST           | /api/auth/logout          | Logout of current user   | { "message": "Successfully logged out." }
| GET            | /api/auth/me              | Get session user         | { "user": { "id": 1, "email": "user@email.com", "first_name": "John", "last_name": "Doe" } }



## Stores
| Method         | Endpoint            | Description                             | Expected Response Example (JSON)
|----------------|---------------------|-----------------------------------------|-------------------------------------------|
| GET            | /api/stores/me | Get current user's store     | { "store": { "id": 1, "user_id": 1, "name": "Store Dash", "logo_url": "...", "theme_color"#123abc", "description": "Cool shop!"}}
| POST           | /api/stores | Create a store                  | { "store": { "id": 1, "user_id": 1, "name": "Store Dash", "logo_url": "...", "theme_color"#123abc", "description": "Cool shop!"}}
| PUT            | /api/stores/me  | Update current user's store | { "store": { "id": 1, "user_id": 1, "name": "Updated Name", "logo_url": "...", "theme_color"#0099ff", "description": "My new shop!"}}
| DELETE| //api/stores/me  | Soft-delete (archive) store | { "message": "Store archived." }


## Products
| Method         | Endpoint                             | Description                         | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |---------------------------------------------|
| GET            | /api/products     | List all products for current store   | { "products": [ { "id": 1, "title": "Tee", "price": "15", "description": "...", "image_url": "...", "tags"["shirt", "summer"], "store_id": 1}, ...] }
| POST           | /api/products     | Create a new product                  | { "products": [ { "id": 2, "title": "Mug", "price": "10", "description": "...", "image_url": "...", "tags"["mug"], "store_id": 1}}
| GET            | /api/products/:id | Get a single product                  | { "products": { "id": 1, "title": "Tee", ...}}              
| PUT            | /api/products/:id | Update product by id                  | { "products": { "id": 1, "title": "Updated Tee", ...}}
| DELETE         | /api/products/:id | Delete a product by id                | {"message": "Product Deleted."}



## Orders
| Method         | Endpoint                             | Description                         |Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |--------------------------------------------------------|
| GET            | /api/orders     | List all orders for current user's store | { "orders": [ { "id": 1, "buyer_name": "Alice", "buyer_email": "a@email.com", "status": "pending", "created_at": "...", "products": [...]}, ... ] }
| POST           | /api/orders     | Create a new order (public storefront)   | { "orders": { "id": 2, "buyer_name": "Bob", "buyer_email": "bob@email.com", "status": "pending", "created_at": "...", "products": [...]}}
| GET            | /api/orders/:id | Get a single order                       | { "orders": { "id": 1, "buyer_name": "Alice", ...}}
| PUT            | /api/orders/:id | Update order status                      | { "orders": { "id": 1, "status": "fulfilled" }} 
| DELETE         | /api/orders/:id | Delete an order                          |{ "message": "Order Deleted." }


## Reviews
| Method         | Endpoint            | Description                             | Expected Response Example (JSON)
|----------------|---------------------|-----------------------------------------|-------------------------------------------|
| POST   | /api/reviews | Create a review     | { "review": { ... } }
| GET   | /api/reviews/product/:product_id | Get all reviews for a product                  | { "reviews": [ ... ] }
| PUT            | /api/reviews/:id  | Update a review (by author) |{ "review": { ... } }
| DELETE  | /api/reviews/:id  | Delete a review (by author) | { "message": "Review deleted." }



## Public Storefront
| Method         | Endpoint                             | Description                         |Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |--------------------------------------------------------|
| GET            | /api/public/stores/:storeName        | Get public store and products      | { "store": { "id": 1, "name": "Store Dash", ...}, "products": [{"id": 1, "title": "Tee", ...}, ...]}




## Images
| Method         | Endpoint                             | Description                         | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |--------------------------------------------------------|
| POST           | /api/images/upload       | Upload image (logo/product)  | { "url": "/uploads/product1.jpg }


## Public Storefront Filter & Search
| Method         | Endpoint                                | Description                       | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |--------------------------------------------------------|
| GET            | /api/public/stores/:storeName?tag=summer        | Get public store and filter products by tag      | { "store": {...}, "products": [ ... ] }




---
# *Bonus Features*
## Filtering and Searching
| Method         | Endpoint                                | Description                       | Expected Response Example (JSON)
|----------------|-----------------------------------------|-----------------------------------|-------------------------------------|
| GET            | /api/products?tag=...        | Filter products by tag      | { "products": [ ... ] }
| GET            | /api/oders?status=...        | Filter orders by status     | { "orders": [ ... ] }
| GET            | /api/products/search?q=...   | Search products by keyword  | { "products": [ ... ] }
---
## Things to note
- All routes require authentication unless noted (e.g., public storefront, public order POST).
- Nested and resourceful routes clarify resource relationships.
- Filtering/search use query parameters.- Filtering and search query parameters
- All responses use JSON.
- On errors, return a JSON object with an error or message field and an appropriate HTTP status code (e.g., 400, 401, 404).
- Lists return arrays under plural keys, single objects under singular keys.

