# Database Schema
## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* indexed on `username, unique: true`
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`

## `projects`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| description | string    | not null                       |
| team_id     | string    | not null, indexed, foreign_key |
| author_id   | string    | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* indexed on `team_id`
* indexed on `author_id`
* `team_id` references `teams`
* `author_id` references `users`

## `teams`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | text      |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `tasks`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| description | text      |                                |
| completed   | boolean   | not null                       |
| start_date  | datetime  |                                |
| end_date    | datetime  |                                |
| author_id   | integer   | not null, indexed, foreign_key |
| project_id  | integer   | not null, indexed, foreign_key |
| team_id     | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* indexed on `author_id`
* indexed on `project_id`
* indexed on `team_id`
* `author_id` references `users`
* `project_id` references `projects`
* `team_id` references `teams`