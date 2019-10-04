# Database Schema
## `users`

| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| email           | string    | not null, indexed, unique |
| last_name       | string    | not null, indexed         |
| first_name      | string    | not null, indexed         |
| pronouns        | string    |                           |
| role            | string    |                           |
| team            | string    |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* indexed on `email, unique: true`
* indexed on `last_name`
* indexed on `first_name`
* indexed on `session_token, unique: true`

## `projects`
| column_name    | data_type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary_key          |
| title          | string    | not null                       |
| description    | string    | not null                       |
| public_project | boolean   | not null, default(true)        |
| workspace_id   | integer   | not null, indexed, foreign_key |
| author_id      | integer   | not null, indexed, foreign_key |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |
* indexed on `workspace_id`
* indexed on `author_id`
* `workspace_id` references `workspaces`
* `author_id` references `users`

## `workspaces`
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| name        | string    | not null              |
| description | text      |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `users_workspaces`
| column_name     | data_type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| workspace_id    | integer   | not null, indexed, foreign_key |
| user_id         | integer   | not null, indexed, foreign_key |
| membership_type | string    | not null                       |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |
* indexed on `workspace_id`
* indexed on `user_id, uniqueness: { scope: :workspace_id, message: "already a member" }`
* `workspace_id` references `workspaces`
* `user_id` references `users`
* `membership_type, inclusion: { in: %w(member limited_access_member), message: "%{value} is not a valid member type"}`

## `projects_workspaces`
| column_name  | data_type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| project_id   | integer   | not null, indexed, foreign_key |
| workspace_id | integer   | not null, indexed, foreign_key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* indexed on `project_id`
* indexed on `workspace_id, uniqueness: { scope: :project_id, message: "already belongs to a workspace" }`
* `project_id` references `projects`
* `workspace_id` references `workspace`

## `sections`
| column_name     | data_type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary_key          |
| project_id      | integer   | not null, indexed, foreign_key |
| prev_section_id | integer   | foreign_key                    |
| next_section_id | integer   | foreign_key                    |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |
* indexed on `project_id`
* `project_id` references `projects`
* `prev_section_id` and `next_section_id` references `sections`


## `tasks`
| column_name  | data_type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary_key          |
| name         | string    | not null                       |
| description  | text      |                                |
| completed    | boolean   | not null                       |
| start_date   | datetime  |                                |
| end_date     | datetime  |                                |
| due_date     | datetime  |                                |
| assignee_id  | integer   | foreign_key                    |
| author_id    | integer   | not null, indexed, foreign_key |
| section_id   | integer   | not null, indexed, foreign_key |
| prev_task_id | integer   | foreign_key                    |
| next_task_id | integer   | foreign_key                    |
| workspace_id | integer   | not null, indexed, foreign_key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* indexed on `author_id`
* indexed on `project_id`
* indexed on `workspace_id`
* `assignee_id` references `users`
* `author_id` references `users`
* `section_id` references `sections`
* `workspace_id` references `workspaces`
* `prev_task_id` and `next_task_id` references `tasks`