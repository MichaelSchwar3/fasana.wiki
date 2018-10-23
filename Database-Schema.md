# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `fname`           | string    | not null                  |             
| `lname`           | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `privacy`            | string    | not null                       |
| `team_id`            | string    | not null, foreign key          |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `team_id` references `teams`


## `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `project_id`      | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | indexed, foreign key           |
| `prev_id`         | integer   | indexed, foreign key           |
| `next_id`         | integer   | indexed, foreign key           |
| `section`         | boolean   | not null                       |
| `deadline`        | date      |                                |
| `description`     | string    |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `project_id` references `projects`  
+ `user_id` references `users`
+ `section_id` references `sections`
+ `prev_id` references `tasks`
+ `next_id` references `tasks`
+ `section` default value set to `false`
+ Optional values - `user_id`, `section_id`, `next_id`, `prev_id`, `deadline`, `description`

// Need to keep `prev_id` and `next_id` in order to keep track of list if task is deleted in the middle

## `teams`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, foreign key          |
| `leader_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `leader_id` references `users`

## `team_memberships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | string    | not null, foreign key          |
| `team_id`         | string    | not null, foreign key          |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `team_id` references `teams`
