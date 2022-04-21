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
- `has_many friends` 
- `has_many expenses`
- `has_many comments`

## `expenses`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null              |
| `amount`       | float     | not null              |
| `date_incurred`| datetime  | not null              |
| `due_date`     | datetime  |                       |

- `has_many debtors`
- `has_many comments`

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
- index on `[:chirp_id, :user_id], unique: true`





