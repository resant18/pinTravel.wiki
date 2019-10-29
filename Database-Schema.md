Welcome to the pinCollage wiki!
# pinCollage Database Schema
## users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## boards

## pins
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `details`    | string    | not null, indexed     |
| `link`       | string    | not null              |
| `user_id`    | integer   | not null, indexed     |
| `board_id`   | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* `user_id` references `users`
* `board_id` references `board`
* index on `details`
* index on `user_id`
* index on `board_id`
index on author_id
## comments
## boards_pins

