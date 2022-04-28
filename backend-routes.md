# Backend Routes

## HTML
 - `GET /` - `StaticPagesController#root`

## Endpoints

### `users`
  - `POST /api/users` - sign up a user
  - `GET /api/users` - get all users
  - `GET /api/user/:id` - get a user
### `session`
- `POST /api/session` - log in a user
- `DELETE /api/session` - log out a user
### `friendships`
- `POST /api/friendships` - add a friend for a user
- `DELETE /api/friendships` - delete a friend for a user
### `expenses`
- `GET /api/expenses` - get all expenses for a user 
- `GET /api/expenses/:id` - get an expense for a user
- `POST /api/expenses` - create a new expense for a user
- `PATCH /api/expenses/:id` - update an expense for a user
- `DELETE /api/expenses/:id` - delete an expense for a user
### `user_expenses`
- `POST /api/user_expenses` - add a user to an expense
- `DELETE /api/user_expenses:id` - delete a user from an expense
### `comments`
- `POST /api/comments` - create a comment on an expense
- `DELETE /api/comments/:comment_id` - delete a comment from an expense