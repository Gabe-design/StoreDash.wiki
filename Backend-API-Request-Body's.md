---
## Authentication 
| Method         | Endpoint                 | Request Body Example
|----------------|--------------------------|----------------------------------------------------|
| POST           | /api/auth/signup         | { "email": "user@email.com", "username": "JohnDoe", "password": "secret" }
| POST           | /api/auth/login          | { "email": "user@email.com", "password": "secret" }
| POST           | /api/auth/logout         | _No request body_
| GET            | /api/auth/me             | _No request body_



## Stores
| Method         | Endpoint            | Request Body Example
|----------------|---------------------|-------------------------------------------|
| GET            | /api/stores/me| _No request body_
| POST           | /api/stores| { "name": "Store Dash", "logo_url": "/uploads/logo.png", "theme_color": "#123abc", "description": "Cool shop!" }
| PUT            | /api/stores/me  | { "name": "Updated Name", "logo_url": "/uploads/logo2.png", "theme_color": "#0099ff", "description": "My new shop!" }
| DELETE | /api/stores/me  | _No request body; store is soft deleted_



## Products
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|---------------------------------------------|
| GET            | /api/products    | _No request body_
| POST           | /api/products    | { "title": "Mug", "price": "10", "description": "A great mug.", "image_url": "/uploads/mug.jpg", "tags": ["mug", "gift"], "in_stock": true }
| GET            | /api/products/:id                       | _No request body_
| PUT            | /api/products/:id                       |  { "title": "Updated Mug", "price": "12", "description": "Updated description.", "image_url": "/uploads/mug2.jpg", "tags": ["mug"], "in_stock": false }
| DELETE         | /api/products/:id                       | _No request body_



## Orders
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|--------------------------------------------------------|
| GET            | /api/orders                          | _No request body_
| POST           | /api/orders             | { "buyer_name": "Alice", "buyer_email": "a@email.com", "products": [1,2] }
| GET            | /api/orders/:id                         | _No request body_
| PUT            | /api/orders/:id                       | { "status": "fulfilled" }
| DELETE         | /api/orders/:id                       | _No request body_

## Reviews
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|--------------------------------------------------------|
| POST   | /api/reviews  | { "product_id": 2, "rating": 5, "comment": "Great mug!" }
| Get   | /api/reviews/product/:productId            | _No request body_
| PUT            | /api/reviews/:id                       | { "rating": 4, "comment": "Updated review text." }
| DELETE         | /api/reviews/:id                       | _No request body_


## Public Storefront
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|-------------------------------------------|
| GET | /api/public/stores/:storeName       | _No request body_


## Images
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|-------------------------------------------|
| Post| /api/images/upload       | (multipart/form-data, field: image, the selected image file)

## Public Storefront Filter & Search
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|-------------------------------------------|
| GET | /api/public/stores/:storeName?tag=tshirt      | _No request body(uses query params)_

---

# *Bonus Features*
## Filtering and Searching
| Method         | Endpoint                                | Expected Response Example (JSON)
|----------------|-----------------------------------------|-------------------------------------|
| GET            | /api/products?tag=...      | _No request body(uses query params)_
| GET            | /api/orders?status=...                 | _No request body(uses query params)_
| GET            | /api/products/search?q=...                 | _No request body(uses query params)_
---
