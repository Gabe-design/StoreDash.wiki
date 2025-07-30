# Backend API Routes

---
## Authentication 
| Method         | Endpoint                 | Description              | Expected Response Example (JSON)
|----------------|--------------------------|--------------------------|----------------------------------------------------|
| POST           | /api/auth/signup         | Register a new user      | { "user": {"id": 1, "email" : "user@email.com", "first-name": "John", "last-name": "Doe"}}
| POST           | /api/auth/login          | Log in a user            | { "user": { "id": 1, "email": "user@email.com", "first_name": "John", "last_name": "Doe" } }
| POST           | /api/auth/logout          | Logout of current user   | { "message": "Successfully logged out." }
| GET            | /api/auth/me              | Get session user         | { "user": { "id": 1, "email": "user@email.com", "first_name": "John", "last_name": "Doe" } }



## Notebooks
| Method         | Endpoint            | Description                             | Expected Response Example (JSON)
|----------------|---------------------|-----------------------------------------|-------------------------------------------|
| GET            | /api/notebooks      | List all notebooks for current user     | { "notebooks": [ { "id": 1, "user_id": 7, "name": "Work", "created_at": "...", "updated_at": "..." }, ... ] }
| POST           | /api/notebooks      | Create a new notebook                   | { "notebook": { "id": 2, "name": "Personal", "created_at": "...", "updated_at": "..." } }
| GET            | /api/notebooks/:id  | Get one notebook with notes             | { "notebook": { "id": 1, "user_id": 7 "name": "Work", "notes": [ ... ] } }
| PUT            | /api/notebooks/:id  | Update notebook name                    | { "notebook": { "id": 1, "name": "Updated Name", "updated_at": "..." } }
| DELETE         | /api/notebooks/:id  | Delete a notebook                       | { "message": "Notebook deleted." }



## Notes
| Method         | Endpoint                             | Description                         | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |---------------------------------------------|
| GET            | /api/notebooks/:notebookId/notes     | List all notes for current user     | { "notes": [ { "id": 1, "title": "Meeting", "content": "...", "created_at": "...", "updated_at": "..." }, ... ] }
| POST           | /api/notebooks/:notebookId/notes     | Create a new note within notebook   | { "note": { "id": 2, "title": "New Note", "content": "...", "created_at": "...", "updated_at": "..." } }
| GET            | /api/notes/:id                       | Get a single note with (tasks/tags) | { "note": { "id": 1, "title": "Meeting", "content": "...", "tasks": [ ... ], "tags": [ ... ] } }
| PUT            | /api/notes/:id                       | Update note (title/name)            | { "note": { "id": 1, "title": "Updated", "content": "...", "updated_at": "..." } }
| DELETE         | /api/notes/:id                       | Delete a note                       | { "message": "Note deleted." }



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
