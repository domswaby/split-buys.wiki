# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username`, `unique: true`
- index on `email`, `unique: true`
- index on `session_token`, `unique: true`
- `has_many friends through friendships` 
- `has_many expenses through user_expenses`
- `has_many comments`

## `expenses`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null              |
| `amount`       | float     | not null              |
| `split_type`   | string    | not null              |
| `payer_id`     | integer   | not null              |
| `dateIncurred` | datetime  | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

- `has_many expenders through user_expenses source user`
- `has_many comments`

## `user_expenses`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `expense_id` | integer   | not null, foreign key |
| `balance`    | float     | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `expense_id` foreign key references expenses table
- `user_id` foreign key references users table

## `comments`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `author_id`  | integer   | not null, foreign key, indexed |
| `expense_id` | integer   | not null, foreign key, indexed |
| `body`       | string    | not null                       |

- `author_id` references `users`
- `expense_id` references `expenses`
- `belongs_to user`
- `belongs_to expense` 

## `friendships`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `friend_id`  | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `author_id` references `users`
- `friend_id` references `users`
- `belongs_to user`
- `belongs_to friend`
- `index for uniqueness on [:user_id, :friend_id]` to prevent friending more than once







