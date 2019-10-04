# Backend Routes
## HTML
* `GET /` StaticPagesController#root
## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user
* `EDIT /api/users/:id` - edits a user's profile
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout
### `workspaces`
* `GET /api/workspaces` - returns all workspace for current user
* `GET /api/workspaces/:id` - returns a workspace
* `POST /api/workspaces` - creates a workspace
* `PATCH /api/workspaces/:id` - edits a workspace
* `DELETE /api/workspaces/:id` - deletes a workspace
* `GET /api/workspaces/:workspace_id/users` - returns all user with the matching workspace `:workspace_id`
* `POST /api/workspaces/:workspace_id/users/:id` - adds a user to the matching workspace `:workspace_id`
* `DELETE /api/workspaces/:workspace_id/users/:id` - deletes a user from the matching workspace `:workspace_id`
### `projects`
* `GET /api/projects/:id` - returns a project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edits a project
* `DELETE /api/projects/:id` - deletes a project
* `GET /api/workspaces/:workspace_id/projects` - returns a project with matching workspace `:id`
* `POST /api/workspaces/:workspace_id/projects` - creaets a project with matching workspace `:id`
### `sections`
* `GET /api/sections/:id` - returns a section 
* `POST /api/sections` - creates a section 
* `PATCH /api/sections/:id` - edits a section
* `GET /api/projects/:project_id/sections` - returns all sections with the matching project `:id`
* `POST /api/projects/:project_id/sections` - creates a section with the matching project `:id
### `tasks`
* `GET /api/tasks/:id` - returns a task
* `PATCH /api/tasks/:id` - edits a task
* `DELETE /api/tasks/:id` - deletes a task
* `GET /api/projects/:project_id/section` - returns a task with the matching project `:id`
* `POST /api/projects/:project_id/section` - creates a task with the matching project `:id`