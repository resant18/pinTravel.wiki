# Database Schema
## users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `follower_id`     | integer   | indexed, unique           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `first_name`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `follower_id` reference to `users`

## categories
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `name`

## boards
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `name`         | string    | not null, indexed     |
| `category_id`  | integer   | not null, indexed     |
| `cover_id`     | integer   | null                  |
| `secret`       | boolean   | not null              |
| `user_id`      | integer   | not null, indexed     |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |
* index on `name`
* index on `category_id`
* index on `user_id`
* `category_id` reference to `categories`
* `cover_id` reference to `pins`
* `user_id` reference to `users`

## pins
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `details`    | string    | not null              |
| `link`       | string    | not null              |
| `user_id`    | integer   | not null, indexed     |
| `board_id`   | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `user_id`
* index on `board_id`
* `user_id` reference to `users`
* `board_id` reference to `boards`

## boards_pins
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `board_id`   | integer   | not null, indexed     |
| `pin_id`     | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `board_id`
* index on `pin_id`
* `board_id` reference to `boards`
* `pin_id` reference to `pins`

## comments
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `body`       | string    | not null              |
| `pin_id`     | integer   | not null, indexed     |
| `user_id`    | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `pin_id`
* index on `user_id`
* `pin_id` reference to `pins`
* `user_id` reference to `users`

## user_follows
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `user_id`      | integer   | not null, indexed     |
| `follower_id`  | integer   | not null, indexed     |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |
* index on `user_id`
* index on `follower_id`
* uniquesness scope for `user_id` and the `follower_id`
* `user_id` reference to `users`
* `follower_id` reference to `users`