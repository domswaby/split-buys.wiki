# Backend Routes

## HTML
 - `GET /` - `StaticPagesController#root`

## Endpoints

### `users`
  - `POST /api/users` - sign up
  - `GET /api/user/:id` - get a particular user
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `friendships`
- `POST /api/friendships` - add a friend
- `DELETE /api/friendships` - delete a friend
### `expenses`
- `GET /api/expenses` - returns all expenses and corresponding comments for a user 
- `POST /api/expenses` - creates a new expense for a user and all friends involved in the expense
- `PATCH /api/expenses/:id` - updates expense for a user and all friend involved in the expense
- `DELETE /api/expenses/:id` - deletes an expense for a user and all friends involved in the expense
### `friends`
- `GET /api/friends/:id` - show all expenses involving a particular friend
### `comments`
- `POST /api/comments` - create a comment on an expense
- `DELETE /api/comments/:comment_id` - delete a comment from an expense