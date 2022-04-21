# Backend Routes

## HTML
 - `GET /` - `StaticPagesController#root`

## Endpoints

### `users`
  - `POST /api/users` - sign up
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `chirps`
- `GET /api/friend/:friend_id/:user_id` - returns a friend
- `POST /api/friend/:friend_id/:user_id` - adds a friend
- `GET /api/chirps/:id` - returns chirp
- `POST /api/chirps` - creates a chirp
- `PATCH /api/chirps/:id` - edit a chirp
- `DELETE /api/chirps/:id` - remove a chirp
### `expenses`
- `GET /api/expenses` - returns all expenses and corresponding comments for a user 
- `POST /api/expenses` - creates a new expense for a user and all friends involved in the expense
- `DELETE /api/expenses/:id` - deletes an expense for a user and all friends involved in the expense