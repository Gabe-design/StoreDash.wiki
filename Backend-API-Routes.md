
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



## Products
| Method         | Endpoint                             | Description                         | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |---------------------------------------------|
| GET            | /api/products     | List all products for current store   | { "products": [ { "id": 1, "title": "Tee", "price": "15", "description": "...", "image_url": "...", "tags"["shirt", "summer"], "store_id": 1}, ...] }
| POST           | /api/products     | Create a new product                  | { "products": [ { "id": 2, "title": "Mug", "price": "10", "description": "...", "image_url": "...", "tags"["mug"], "store_id": 1}}
| GET            | /api/products/:id | Get a single product                  | { "products": { "id": 1, "title": "Tee", ...}}              
| PUT            | /api/products/:id | Update product by id                  | { "products": { "id": 1, "title": "Updated Tee", ...}}

| DELETE         | /api/products/:id | Delete a product by id                | {"message": "Product Deleted."}



## Tasks
| Method         | Endpoint                             | Description                         |Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |--------------------------------------------------------|
| GET            | /api/tasks                           | List all tasks for current user     | { "tasks": [ { "id": 1, "content": "Buy milk", "is_complete": false, "note_id": 2 }, ... ] }
| POST           | /api/notes/:noteId/tasks             | Create a new task for note          | { "task": { "id": 3, "content": "Call Bob", "is_complete": false, "note_id": 2 } }
| PUT            | /api/tasks/:id                       | Update a task (content/status)      | { "task": { "id": 3, "content": "Call Alice", "is_complete": true } }
| DELETE         | /api/tasks/:id                       | Delete a task                       |{ "message": "Task deleted." }




## Tags
| Method         | Endpoint                             | Description                         |Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |------------------------------------------|
| GET            | /api/tags                            | List all tags for current user      | { "tags": [ { "id": 1, "name": "urgent" }, ... ] }
| POST           | /api/tags                            | Create a new tag                    | { "tag": { "id": 2, "name": "work" } }
| PUT            | /api/tags/:id                        | Update tag name                     | { "tag": { "id": 2, "name": "personal" } }
| DELETE         | /api/tags/:id                        | Delete a tag                        | { "message": "Tag deleted." }




## Tagging notes
| Method         | Endpoint                             | Description                         | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |-------------------------------------------|
| POST           | /api/notes/:noteId/tags/:tagId       | Add tag to note                     | { "message": "Tag added to note." }
| DELETE         | /api/notes/:noteId/tags/:tagId       | Remove tag from note                | { "message": "Tag removed from note." }







---
# *Bonus Features*
## Filtering and Searching
| Method         | Endpoint                                | Description                       | Expected Response Example (JSON)
|----------------|-----------------------------------------|-----------------------------------|-------------------------------------|
| GET            | /api/notes?tag=...&notenook=...         | Filter notes by tag/notebook      | { "notes": [ ... ] }
| GET            | /api/notes/search?q=...                 | Search note by keyword            | { "notes": [ ... ] }
---
## Things to note
- All routes require authentication and are scoped for the current user
- Nested routes (notes within notebooks) clarify resource relationships
- Tagging is managed via dedicated endpoints and for adding/removing tags from notes
- Filtering and search query parameters
- All responses use JSON.
- On errors, return a JSON object with an error or message field and an appropriate HTTP status code (e.g., 400, 401, 404)
- For lists, return arrays under a plural key (e.g., "notes": [...]).
- For single resources, return an object under a singular key (e.g., "note": {...}).
