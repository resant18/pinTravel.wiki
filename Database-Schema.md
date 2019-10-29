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
| `follower_id`     | integer   | indexed, unique           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `follower_id` reference to `user`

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
* `category_id` reference to `category`
* `cover_id` reference to `pin`
* `user_id` reference to `user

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
* index on `details`
* index on `user_id`
* index on `board_id`
* index on author_id
* `user_id` references `users`
* `board_id` references `board`

## comments
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `body`       | string    | not null              |
| `pin_id`     | integer   | not null, indexed     |
| `user_id`    | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## category
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `name`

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
* `board_id` reference to `board`
* `pin_id` reference to `pin`

## user_profiles

## follows
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `details`    | string    | not null, indexed     |
| `link`       | string    | not null              |
