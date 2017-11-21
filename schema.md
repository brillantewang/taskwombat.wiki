# Database Schema
## `users`
|    column name           | data type |    details                 |
| ------------------------ | --------- | -------------------------- |
| `id`                     | integer   | not null, primary key      |
| `email`                  | string    | not null, indexed          |
| `password_digest`        | string    | not null                   |
| `session_token`          | string    | not null, indexed, unique  |
| `created_at`             | datetime  | not null                   |
| `updated_at`             | datetime  | not null                   |
| `is_tasker`              | boolean   | not null                   |
| `num_of_reviews`         | integer   |                            |
| `num_of_completed_tasks` | integer   |                            |
| `percent_positive`       | integer   |                            |
| `tasker_description`     | string    |                            |
| `price_per_hour`         | integer   |                            |

## `tasks`
|    column name       | data type |    details                 |
| -------------------- | --------- | -------------------------- |
| `id`                 | integer   | not null, primary key      |
| `type`               | string    | not null                   |
| `date`               | string    | not null                   |
| `time`               | string    | not null                   |
| `created_at`         | datetime  | not null                   |
| `updated_at`         | datetime  | not null                   |
| `location`           | string    | not null                   |
| `description`        | string    | not null                   |
| `vehicle_needed  `   | boolean   | not null                   |
| `user_id`            | integer   | not null                   |
| `tasker_id`          | integer   | not null                   |
| `complete`           | boolean   | not null                   |