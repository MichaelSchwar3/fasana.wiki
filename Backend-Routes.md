# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed comments/runs/friends and for the User Search feature
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - user's show page

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns relevant projects (filtered by `data`/`params`)
+ `GET /api/projects/:id` - returns project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edit a project
+ `DELETE /api/projects/:id` - remove a project

### `tasks`
+ `GET /api/:project_id/tasks` - returns all tasks for project
+ `GET /api/:project_id/tasks/:id` - returns task
+ `POST /api/:project_id/tasks` - creates a task
+ `PATCH /api/:project_id/tasks/:id` - edit a task
+ `DELETE /api/:project_id/tasks/:id` - remove a task

### `sections`
+ `GET /api/:project_id/sections` - returns all sections for project
+ `GET /api/:project_id/sections/:id` - returns section
+ `POST /api/:project_id/sections` - creates a section
+ `PATCH /api/:project_id/sections/:id` - edit a section
+ `DELETE /api/:project_id/sections/:id` - remove a section

