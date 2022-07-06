# Backend Routes

## HTML
+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user infomation
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `POST /api/reviews` - create a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review


